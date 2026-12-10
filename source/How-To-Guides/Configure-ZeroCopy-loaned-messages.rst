.. redirect-from::

  How-To-Guides/Disabling-ZeroCopy-loaned-messages

配置零拷贝借用消息
===================================

.. contents:: Contents
   :depth: 2
   :local:

概述
--------

ROS 2 的借用消息和零拷贝数据共享机制旨在通过尽量减少数据复制来提升性能。
使用借用消息时，RMW 中间件可以分配和管理消息内存，使发布者和订阅者能够直接共享数据缓冲区。
这样可以减少内存分配和数据复制带来的开销，从而降低延迟并提高吞吐量。
零拷贝数据共享尤其适用于需要高效传输大量数据的高性能应用。

有关借用消息工作原理的更多信息，请参阅 `Loaned Messages 设计文章 <https://design.ros2.org/articles/zero_copy.html>`__。

RMW 支持情况
-----------

借用消息需要 RMW 实现提供支持。

.. list-table::  Loaned Messages Support Status
   :widths: 25 25 25

   * - RMW Implementation
     - Support Status
     - Documentation
   * - rmw_fastrtps
     - supported
     - `Enable Zero Copy Data Sharing <https://github.com/ros2/rmw_fastrtps?tab=readme-ov-file#enable-zero-copy-data-sharing>`__
   * - rmw_connextdds
     - not supported
     - N.A
   * - rmw_cyclonedds
     - not supported
     - N.A

安装演示程序
-------------------

有关 ROS 2 安装详情，请参阅 :doc:`安装说明 <../../Installation>`。

如果通过软件包安装 ROS 2，请确保已安装 ``ros-{DISTRO}-demo-nodes-cpp``。
如果下载了归档包，或从源码构建了 ROS 2，该演示程序已经包含在安装内容中。

使用借用消息
---------------------

如果底层 RMW 实现支持借用消息，发布者默认会使用借用消息。
如果 RMW 实现不支持借用消息，则会使用发布者提供的分配器实例分配消息。
`talker_loaned_message 示例 <https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/demo_nodes_cpp/src/topics/talker_loaned_message.cpp>`__ 展示了如何创建 ROS 2 发布者，通过借用消息高效发布数据，而无需复制消息数据。

.. code-block:: c++

    #include <chrono>
    #include <cstdio>
    #include <memory>
    #include <utility>

    #include "rclcpp/rclcpp.hpp"
    #include "rclcpp_components/register_node_macro.hpp"

    #include "std_msgs/msg/float64.hpp"
    #include "std_msgs/msg/string.hpp"

    #include "demo_nodes_cpp/visibility_control.h"

    using namespace std::chrono_literals;

    namespace demo_nodes_cpp
    {
    // 创建 Talker 类，并使其继承通用的 rclcpp::Node 基类。
    // 下方的 main 函数会实例化该类，并将其作为 ROS 节点运行。
    class LoanedMessageTalker : public rclcpp::Node
    {
    public:
      DEMO_NODES_CPP_PUBLIC
      explicit LoanedMessageTalker(const rclcpp::NodeOptions & options)
      : Node("loaned_message_talker", options)
      {
        // 创建用于发送消息的函数。
        setvbuf(stdout, NULL, _IONBF, BUFSIZ);

        // 本演示区分两种基本消息类型：POD 和非 POD。
        // POD（Plain Old Data，普通旧数据）类型表示该类型的所有数据都封装在结构体中，
        // 不需要堆内存分配或动态调整大小。
        // 非 POD 类型则相反，其数据大小会在运行时发生变化。
        // 所有容器（包括 String）都属于非 POD 类型。
        // 大多数中间件无法借用非 POD 数据类型。
        // 因此，本演示创建了两个发布者，分别使用 POD 和非 POD 消息
        // 发布数据。
        // 由此可以看出，rclcpp 的消息借用 API 能够透明地处理
        // POD 和非 POD 类型。
        auto publish_message =
          [this]() -> void
          {
            // 在这里借用一条消息，而不是在栈上分配内存。
            // 对于支持消息借用的中间件，这意味着中间件
            // 完全拥有该消息的内存。
            // 对于具备共享内存能力的中间件，这可以实现消息零拷贝传输。

            // 如果中间件不支持该功能，则会使用发布者提供的分配器实例
            // 为借用消息分配内存。
            auto pod_loaned_msg = pod_pub_->borrow_loaned_message();
            auto pod_msg_data = static_cast<double>(count_);
            pod_loaned_msg.get().data = pod_msg_data;
            RCLCPP_INFO(this->get_logger(), "Publishing: '%f'", pod_msg_data);
            // 由于该消息分配的内存可能由中间件拥有，
            // 调用 publish 会将所有权明确转移回中间件。
            // 因此，调用 publish 后，借用消息实例将不再有效。
            pod_pub_->publish(std::move(pod_loaned_msg));

            // 与上面的情况类似，这里也向中间件请求借用一条消息。
            // 由于中间件很可能无法借用非 POD 数据类型的消息，
            // 因此会在 ``LoanedMessage`` 实例的作用域内从堆上
            // 为该消息分配内存。
            // 调用 ``publish()`` 后，消息会以正确方式完成分配。
            auto non_pod_loaned_msg = non_pod_pub_->borrow_loaned_message();
            auto non_pod_msg_data = "Hello World: " + std::to_string(count_);
            non_pod_loaned_msg.get().data = non_pod_msg_data;
            RCLCPP_INFO(this->get_logger(), "Publishing: '%s'", non_pod_msg_data.c_str());
            non_pod_pub_->publish(std::move(non_pod_loaned_msg));
            count_++;
          };

        // 使用自定义服务质量（QoS）配置创建发布者。
        rclcpp::QoS qos(rclcpp::KeepLast(7));
        pod_pub_ = this->create_publisher<std_msgs::msg::Float64>("chatter_pod", qos);
        non_pod_pub_ = this->create_publisher<std_msgs::msg::String>("chatter", qos);

        // 使用定时器定期发布消息。
        timer_ = this->create_wall_timer(1s, publish_message);
      }

    private:
      size_t count_ = 1;
      rclcpp::Publisher<std_msgs::msg::Float64>::SharedPtr pod_pub_;
      rclcpp::Publisher<std_msgs::msg::String>::SharedPtr non_pod_pub_;
      rclcpp::TimerBase::SharedPtr timer_;
    };

    }  // namespace demo_nodes_cpp

本示例尝试通过调用 ``borrow_loaned_message()`` 从 RMW 实现中借用两种类型的消息。
一种是普通旧数据（POD）消息类型 ``std_msgs::msg::Float64``，另一种是非 POD 消息类型 ``std_msgs::msg::String``。
对于 `rmw_fastrtps <https://github.com/ros2/rmw_fastrtps>`__，借用消息要求消息类型必须为 POD 类型，如下所示。

先加载环境设置文件，然后运行 ``ros2 run demo_nodes_cpp talker_loaned_message`` 可执行程序即可启动演示：

.. code-block:: console

    $ ros2 run demo_nodes_cpp talker_loaned_message
    [INFO] [1741063656.446278828] [loaned_message_talker]: Publishing: '1.000000'
    [INFO] [1741063656.446705580] [rclcpp]: Currently used middleware cannot loan messages. Local allocator will be used.
    [INFO] [1741063656.446754794] [loaned_message_talker]: Publishing: 'Hello World: 1'
    [INFO] [1741063657.446232119] [loaned_message_talker]: Publishing: '2.000000'
    [INFO] [1741063657.446401820] [loaned_message_talker]: Publishing: 'Hello World: 2'
    [INFO] [1741063658.446217220] [loaned_message_talker]: Publishing: '3.000000'
    [INFO] [1741063658.446383011] [loaned_message_talker]: Publishing: 'Hello World: 3'
    [...]

如果 RMW 实现不支持借用消息，所有消息都会使用发布者提供的分配器实例进行分配。
可以执行 ``RMW_IMPLEMENTATION=rmw_cyclonedds_cpp ros2 run demo_nodes_cpp talker_loaned_message`` 进行验证。

.. code-block:: console

    $ RMW_IMPLEMENTATION=rmw_cyclonedds_cpp ros2 run demo_nodes_cpp talker_loaned_message
    [INFO] [1741064109.676860153] [rclcpp]: Currently used middleware cannot loan messages. Local allocator will be used.
    [INFO] [1741064109.677043250] [loaned_message_talker]: Publishing: '1.000000'
    [INFO] [1741064109.677185724] [rclcpp]: Currently used middleware cannot loan messages. Local allocator will be used.
    [INFO] [1741064109.677224058] [loaned_message_talker]: Publishing: 'Hello World: 1'
    [INFO] [1741064110.676842111] [loaned_message_talker]: Publishing: '2.000000'
    [INFO] [1741064110.677008774] [loaned_message_talker]: Publishing: 'Hello World: 2'
    [INFO] [1741064111.676779850] [loaned_message_talker]: Publishing: '3.000000'
    [INFO] [1741064111.676937613] [loaned_message_talker]: Publishing: 'Hello World: 3'
    [...]

可以看到，两条消息都成功发布，但由于 RMW 实现不支持借用消息，因此消息使用发布者提供的本地分配器实例进行分配。

如何禁用借用消息
------------------------------

发布者
~~~~~~~~~~

默认情况下，如果底层中间件支持借用消息，*借用消息* 会尝试从中间件借用内存。
可以使用 ``ROS_DISABLE_LOANED_MESSAGES`` 环境变量禁用*借用消息*，并回退到普通发布者行为，无需修改代码或中间件配置。
可以使用以下命令设置该环境变量：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

        $ export ROS_DISABLE_LOANED_MESSAGES=1

      To maintain this setting between shell sessions, you can add the command to your shell startup script:

      .. code-block:: console

        $ echo "export ROS_DISABLE_LOANED_MESSAGES=1" >> ~/.bashrc

   .. group-tab:: macOS

      .. code-block:: console

        $ export ROS_DISABLE_LOANED_MESSAGES=1

      To maintain this setting between shell sessions, you can add the command to your shell startup script:

      .. code-block:: console

        $ echo "export ROS_DISABLE_LOANED_MESSAGES=1" >> ~/.bash_profile

   .. group-tab:: Windows

      .. code-block:: console

        $ set ROS_DISABLE_LOANED_MESSAGES=1

      If you want to make this permanent between shell sessions, also run:

      .. code-block:: console

        $ setx ROS_DISABLE_LOANED_MESSAGES 1


订阅者
~~~~~~~~~~~~~

目前，在订阅端使用*借用消息*并不安全。更多详情请参阅 `rmw issue <https://github.com/ros2/rmw_cyclonedds/issues/469>`_ 和 `rclcpp issue <https://github.com/ros2/rclcpp/issues/2401>`_。
因此，即使底层中间件支持借用消息，订阅端默认也会禁用该功能（参见 `默认启用禁用借用消息的变更 <https://github.com/ros2/rcl/pull/1110>`_）。
如果希望在订阅端启用*借用消息*，需要显式将环境变量 ``ROS_DISABLE_LOANED_MESSAGES`` 设置为 ``0``。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

        $ export ROS_DISABLE_LOANED_MESSAGES=0

      To maintain this setting between shell sessions, you can add the command to your shell startup script:

      .. code-block:: console

        $ echo "export ROS_DISABLE_LOANED_MESSAGES=0" >> ~/.bashrc

   .. group-tab:: macOS

      .. code-block:: console

        $ export ROS_DISABLE_LOANED_MESSAGES=0

      To maintain this setting between shell sessions, you can add the command to your shell startup script:

      .. code-block:: console

        $ echo "export ROS_DISABLE_LOANED_MESSAGES=0" >> ~/.bash_profile

   .. group-tab:: Windows

      .. code-block:: console

        $ set ROS_DISABLE_LOANED_MESSAGES=0

      If you want to make this permanent between shell sessions, also run:

      .. code-block:: console

        $ setx ROS_DISABLE_LOANED_MESSAGES 0
