.. redirect-from::

    Tutorials/Content-Filtering-Subscription

创建内容过滤订阅
================

**目标：** 创建内容过滤订阅。

**教程级别：** 高级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 1
   :local:

概述
----

ROS 2 应用通常通过话题在发布者和订阅者之间传输数据。通常，订阅者会接收发布者在该话题上发布的所有数据。但有时，订阅者只对发布者发送的数据子集感兴趣。内容过滤订阅允许应用程序只接收自己关注的数据。

本演示介绍如何创建内容过滤订阅，以及它的工作方式。

RMW 支持情况
------------

内容过滤订阅需要 RMW 实现提供支持。

.. list-table:: 内容过滤订阅支持状态
   :widths: 25 25

   * - RMW 实现
     - 支持状态
   * - rmw_fastrtps
     - 支持
   * - rmw_connextdds
     - 支持
   * - rmw_cyclonedds
     - 不支持
   * - rmw_zenoh_cpp
     - 不支持

目前，支持内容过滤订阅的 RMW 实现均基于 `DDS <https://www.omg.org/omg-dds-portal/>`__。因此，支持的过滤表达式和参数也取决于 DDS。详细信息请参阅 `DDS 规范 <https://www.omg.org/spec/DDS/1.4/PDF>`__ 的 ``Annex B - Syntax for Queries and Filters``。

安装演示程序
------------

有关安装 ROS 2 的详细信息，请参阅 :doc:`安装说明 <../../Installation>`。

如果通过软件包安装 ROS 2，请确保已安装 ``ros-{DISTRO}-demo-nodes-cpp``。如果下载了归档包或从源码构建 ROS 2，该演示程序已经包含在安装内容中。

温度过滤演示
------------

本演示展示如何使用内容过滤订阅，只接收超出可接受温度范围的温度值，从而检测紧急情况。内容过滤订阅会过滤掉不感兴趣的温度数据，因此不会触发订阅回调。

发布者节点
^^^^^^^^^^

发布者节点 ``ContentFilteringPublisher`` 的源码位于：

https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/demo_nodes_cpp/src/topics/content_filtering_publisher.cpp

.. code-block:: cpp

    #include <chrono>
    #include <cstdio>
    #include <memory>
    #include <utility>

    #include "rclcpp/rclcpp.hpp"
    #include "rclcpp_components/register_node_macro.hpp"

    #include "std_msgs/msg/float32.hpp"

    #include "demo_nodes_cpp/visibility_control.h"

    using namespace std::chrono_literals;

    namespace demo_nodes_cpp
    {
    // 模拟温度数据从 -100.0 开始，到 150.0 结束，步长为 10.0。
    constexpr std::array<float, 3> TEMPERATURE_SETTING {-100.0f, 150.0f, 10.0f};

    // ContentFilteringPublisher 继承通用的 rclcpp::Node 基类。
    // 下方的 main 函数会实例化该类，并将其作为 ROS 节点运行。
    class ContentFilteringPublisher : public rclcpp::Node
    {
    public:
      DEMO_NODES_CPP_PUBLIC
      explicit ContentFilteringPublisher(const rclcpp::NodeOptions & options)
      : Node("content_filtering_publisher", options)
      {
        // 创建用于发送消息的函数。
        setvbuf(stdout, NULL, _IONBF, BUFSIZ);
        auto publish_message =
          [this]() -> void
          {
            msg_ = std::make_unique<std_msgs::msg::Float32>();
            msg_->data = temperature_;
            temperature_ += TEMPERATURE_SETTING[2];
            if (temperature_ > TEMPERATURE_SETTING[1]) {
              temperature_ = TEMPERATURE_SETTING[0];
            }
            RCLCPP_INFO(this->get_logger(), "Publishing: '%f'", msg_->data);
            // 将消息放入队列，交由中间件处理。
            // 此调用不会阻塞。
            pub_->publish(std::move(msg_));
          };
        // 使用自定义 QoS 配置创建发布者。
        // 建议使用统一初始化方式，以便用户需要时可以轻松改为
        // rclcpp::KeepAll{}。（rclcpp::KeepLast(7) -> rclcpp::KeepAll() 无法编译。）
        rclcpp::QoS qos(rclcpp::KeepLast{7});
        pub_ = this->create_publisher<std_msgs::msg::Float32>("temperature", qos);

        // 使用定时器定期发布消息。
        timer_ = this->create_wall_timer(1s, publish_message);
      }

    private:
      float temperature_ = TEMPERATURE_SETTING[0];
      std::unique_ptr<std_msgs::msg::Float32> msg_;
      rclcpp::Publisher<std_msgs::msg::Float32>::SharedPtr pub_;
      rclcpp::TimerBase::SharedPtr timer_;
    };

    }  // namespace demo_nodes_cpp

.. include:: ../../_internal/Rclcpp-Convenience-Header-Note.rst

内容过滤器定义在订阅端，发布者无需进行任何特殊配置即可支持内容过滤。``ContentFilteringPublisher`` 节点每秒发布一次模拟温度数据，温度从 -100.0 开始，以 10.0 为步长递增，到达 150.0 后重新从 -100.0 开始。

先加载 ROS 2 环境设置文件，然后运行演示程序：

.. code-block:: console

    $ ros2 run demo_nodes_cpp content_filtering_publisher
    [INFO] [1651094594.822753479] [content_filtering_publisher]: Publishing: '-100.000000'
    [INFO] [1651094595.822723857] [content_filtering_publisher]: Publishing: '-90.000000'
    [INFO] [1651094596.822752996] [content_filtering_publisher]: Publishing: '-80.000000'
    [INFO] [1651094597.822752475] [content_filtering_publisher]: Publishing: '-70.000000'
    [INFO] [1651094598.822721485] [content_filtering_publisher]: Publishing: '-60.000000'
    [INFO] [1651094599.822696188] [content_filtering_publisher]: Publishing: '-50.000000'
    [INFO] [1651094600.822699217] [content_filtering_publisher]: Publishing: '-40.000000'
    [INFO] [1651094601.822744113] [content_filtering_publisher]: Publishing: '-30.000000'
    [INFO] [1651094602.822694805] [content_filtering_publisher]: Publishing: '-20.000000'
    [INFO] [1651094603.822735805] [content_filtering_publisher]: Publishing: '-10.000000'
    [INFO] [1651094604.822722094] [content_filtering_publisher]: Publishing: '0.000000'
    [INFO] [1651094605.822699960] [content_filtering_publisher]: Publishing: '10.000000'
    [INFO] [1651094606.822748946] [content_filtering_publisher]: Publishing: '20.000000'
    [INFO] [1651094607.822694017] [content_filtering_publisher]: Publishing: '30.000000'
    [INFO] [1651094608.822708798] [content_filtering_publisher]: Publishing: '40.000000'
    [INFO] [1651094609.822692417] [content_filtering_publisher]: Publishing: '50.000000'
    [INFO] [1651094610.822696426] [content_filtering_publisher]: Publishing: '60.000000'
    [INFO] [1651094611.822751913] [content_filtering_publisher]: Publishing: '70.000000'
    [INFO] [1651094612.822692231] [content_filtering_publisher]: Publishing: '80.000000'
    [INFO] [1651094613.822745549] [content_filtering_publisher]: Publishing: '90.000000'
    [INFO] [1651094614.822701982] [content_filtering_publisher]: Publishing: '100.000000'
    [INFO] [1651094615.822691465] [content_filtering_publisher]: Publishing: '110.000000'
    [INFO] [1651094616.822649070] [content_filtering_publisher]: Publishing: '120.000000'
    [INFO] [1651094617.822693616] [content_filtering_publisher]: Publishing: '130.000000'
    [INFO] [1651094618.822691832] [content_filtering_publisher]: Publishing: '140.000000'
    [INFO] [1651094619.822688452] [content_filtering_publisher]: Publishing: '150.000000'
    [INFO] [1651094620.822645327] [content_filtering_publisher]: Publishing: '-100.000000'
    [INFO] [1651094621.822689219] [content_filtering_publisher]: Publishing: '-90.000000'
    [INFO] [1651094622.822694292] [content_filtering_publisher]: Publishing: '-80.000000'
    [...]

订阅者节点
^^^^^^^^^^

订阅者节点 ``ContentFilteringSubscriber`` 的源码位于：

https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/demo_nodes_cpp/src/topics/content_filtering_subscriber.cpp

.. code-block:: cpp

    #include "rclcpp/rclcpp.hpp"
    #include "rclcpp_components/register_node_macro.hpp"
    #include "rcpputils/join.hpp"

    #include "std_msgs/msg/float32.hpp"

    #include "demo_nodes_cpp/visibility_control.h"

    namespace demo_nodes_cpp
    {
    // 紧急温度数据：低于 -30 或高于 100。
    constexpr std::array<float, 2> EMERGENCY_TEMPERATURE {-30.0f, 100.0f};

    // ContentFilteringSubscriber 继承通用的 rclcpp::Node 基类。
    // 下方的 main 函数会实例化该类，并将其作为 ROS 节点运行。
    class ContentFilteringSubscriber : public rclcpp::Node
    {
    public:
      DEMO_NODES_CPP_PUBLIC
      explicit ContentFilteringSubscriber(const rclcpp::NodeOptions & options)
      : Node("content_filtering_subscriber", options)
      {
        setvbuf(stdout, NULL, _IONBF, BUFSIZ);
        // 创建接收消息时调用的回调函数。
        auto callback =
          [this](const std_msgs::msg::Float32 & msg) -> void
          {
            if (msg.data < EMERGENCY_TEMPERATURE[0] || msg.data > EMERGENCY_TEMPERATURE[1]) {
              RCLCPP_INFO(
                this->get_logger(),
                "I receive an emergency temperature data: [%f]", msg.data);
            } else {
              RCLCPP_INFO(this->get_logger(), "I receive a temperature data: [%f]", msg.data);
            }
          };

        // 初始化带内容过滤器的订阅，只接收低于 -30 或高于 100 的紧急温度数据。
        rclcpp::SubscriptionOptions sub_options;
        sub_options.content_filter_options.filter_expression = "data < %0 OR data > %1";
        sub_options.content_filter_options.expression_parameters = {
          std::to_string(EMERGENCY_TEMPERATURE[0]),
          std::to_string(EMERGENCY_TEMPERATURE[1])
        };

        sub_ = create_subscription<std_msgs::msg::Float32>("temperature", 10, callback, sub_options);

        if (!sub_->is_cft_enabled()) {
          RCLCPP_WARN(
            this->get_logger(), "Content filter is not enabled since it's not supported");
        } else {
          RCLCPP_INFO(
            this->get_logger(),
            "subscribed to topic \"%s\" with content filter options \"%s, {%s}\"",
            sub_->get_topic_name(),
            sub_options.content_filter_options.filter_expression.c_str(),
            rcpputils::join(sub_options.content_filter_options.expression_parameters, ", ").c_str());
        }
      }

    private:
      rclcpp::Subscription<std_msgs::msg::Float32>::SharedPtr sub_;
    };

    }  // namespace demo_nodes_cpp

要启用内容过滤，应用程序可以在 ``SubscriptionOptions`` 中设置过滤表达式和表达式参数。应用程序还可以检查订阅是否已启用内容过滤。

在本演示中，``ContentFilteringSubscriber`` 节点创建了一个内容过滤订阅：只有温度值低于 -30.0 或高于 100.0 时，订阅者才会接收到消息。

如前所述，内容过滤订阅是否受支持取决于 RMW 实现。应用程序可以使用 ``is_cft_enabled`` 方法检查订阅是否真正启用了内容过滤。

运行订阅者以测试内容过滤：

.. code-block:: console

    $ ros2 run demo_nodes_cpp content_filtering_subscriber
    [INFO] [1651094590.682660703] [content_filtering_subscriber]: subscribed to topic "/temperature" with content filter options "data < %0 OR data > %1, {-30.000000, 100.000000}"
    [INFO] [1651094594.823805294] [content_filtering_subscriber]: I receive an emergency temperature data: [-100.000000]
    [INFO] [1651094595.823419993] [content_filtering_subscriber]: I receive an emergency temperature data: [-90.000000]
    [INFO] [1651094596.823410859] [content_filtering_subscriber]: I receive an emergency temperature data: [-80.000000]
    [INFO] [1651094597.823350377] [content_filtering_subscriber]: I receive an emergency temperature data: [-70.000000]
    [INFO] [1651094598.823282657] [content_filtering_subscriber]: I receive an emergency temperature data: [-60.000000]
    [INFO] [1651094599.823297857] [content_filtering_subscriber]: I receive an emergency temperature data: [-50.000000]
    [INFO] [1651094600.823355597] [content_filtering_subscriber]: I receive an emergency temperature data: [-40.000000]
    [INFO] [1651094615.823315377] [content_filtering_subscriber]: I receive an emergency temperature data: [110.000000]
    [INFO] [1651094616.823258458] [content_filtering_subscriber]: I receive an emergency temperature data: [120.000000]
    [INFO] [1651094617.823323525] [content_filtering_subscriber]: I receive an emergency temperature data: [130.000000]
    [INFO] [1651094618.823315527] [content_filtering_subscriber]: I receive an emergency temperature data: [140.000000]
    [INFO] [1651094619.823331424] [content_filtering_subscriber]: I receive an emergency temperature data: [150.000000]
    [INFO] [1651094620.823271748] [content_filtering_subscriber]: I receive an emergency temperature data: [-100.000000]
    [INFO] [1651094621.823343550] [content_filtering_subscriber]: I receive an emergency temperature data: [-90.000000]
    [INFO] [1651094622.823286326] [content_filtering_subscriber]: I receive an emergency temperature data: [-80.000000]
    [INFO] [1651094623.823371031] [content_filtering_subscriber]: I receive an emergency temperature data: [-70.000000]
    [INFO] [1651094624.823333112] [content_filtering_subscriber]: I receive an emergency temperature data: [-60.000000]
    [INFO] [1651094625.823266469] [content_filtering_subscriber]: I receive an emergency temperature data: [-50.000000]
    [INFO] [1651094626.823284093] [content_filtering_subscriber]: I receive an emergency temperature data: [-40.000000]

你应该看到一条显示所用内容过滤选项的消息，以及仅当温度低于 -30.0 或高于 100.0 时才输出的接收日志。

如果 RMW 实现不支持内容过滤，订阅仍会创建，但不会启用内容过滤。可以通过执行以下命令进行验证：

.. code-block:: console

    $ RMW_IMPLEMENTATION=rmw_cyclonedds_cpp ros2 run demo_nodes_cpp content_filtering_publisher

然后在另一个终端中运行订阅者：

.. code-block:: console

    $ RMW_IMPLEMENTATION=rmw_cyclonedds_cpp ros2 run demo_nodes_cpp content_filtering_subscriber
    [WARN] [1651096637.893842072] [content_filtering_subscriber]: Content filter is not enabled since it is not supported
    [INFO] [1651096641.246043703] [content_filtering_subscriber]: I receive an emergency temperature data: [-100.000000]
    [INFO] [1651096642.245833527] [content_filtering_subscriber]: I receive an emergency temperature data: [-90.000000]
    [INFO] [1651096643.245743471] [content_filtering_subscriber]: I receive an emergency temperature data: [-80.000000]
    [INFO] [1651096644.245833932] [content_filtering_subscriber]: I receive an emergency temperature data: [-70.000000]
    [INFO] [1651096645.245916679] [content_filtering_subscriber]: I receive an emergency temperature data: [-60.000000]
    [INFO] [1651096646.245861895] [content_filtering_subscriber]: I receive an emergency temperature data: [-50.000000]
    [INFO] [1651096647.245946352] [content_filtering_subscriber]: I receive an emergency temperature data: [-40.000000]
    [INFO] [1651096648.245934569] [content_filtering_subscriber]: I receive a temperature data: [-30.000000]
    [INFO] [1651096649.245877906] [content_filtering_subscriber]: I receive a temperature data: [-20.000000]
    [INFO] [1651096650.245939068] [content_filtering_subscriber]: I receive a temperature data: [-10.000000]
    [INFO] [1651096651.245911450] [content_filtering_subscriber]: I receive a temperature data: [0.000000]
    [INFO] [1651096652.245879830] [content_filtering_subscriber]: I receive a temperature data: [10.000000]
    [INFO] [1651096653.245858329] [content_filtering_subscriber]: I receive a temperature data: [20.000000]
    [INFO] [1651096654.245916370] [content_filtering_subscriber]: I receive a temperature data: [30.000000]
    [INFO] [1651096655.245933741] [content_filtering_subscriber]: I receive a temperature data: [40.000000]
    [INFO] [1651096656.245833975] [content_filtering_subscriber]: I receive a temperature data: [50.000000]
    [INFO] [1651096657.245971483] [content_filtering_subscriber]: I receive a temperature data: [60.000000]
    [INFO] [1651096656.245833975] [content_filtering_subscriber]: I receive a temperature data: [50.000000]

可以看到日志中出现了 ``Content filter is not enabled`` 警告，因为底层 RMW 实现不支持该功能。不过，演示程序仍然成功创建了普通订阅，因此会接收全部温度数据。

相关内容
--------

* `内容过滤示例 <https://github.com/ros2/examples/blob/{REPOS_FILE_BRANCH}/rclcpp/topics/minimal_subscriber/content_filtering.cpp>`__，涵盖内容过滤订阅的所有接口。
* `内容过滤设计 PR <https://github.com/ros2/design/pull/282>`__
