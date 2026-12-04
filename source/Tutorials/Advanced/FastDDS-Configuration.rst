.. redirect-from::

    FastDDS-Configuration
    Tutorials/FastDDS-Configuration/FastDDS-Configuration

释放 Fast DDS 中间件的扩展能力
==============================

**目标：** 学习如何在 ROS 2 中使用 Fast DDS 的扩展配置能力。

**教程级别：** 高级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

ROS 2 与 *Fast DDS* 之间的接口由 ROS 2 中间件实现 `rmw_fastrtps <https://github.com/ros2/rmw_fastrtps>`_ 提供。该实现适用于所有 ROS 2 发行版，既可以通过二进制软件包安装，也可以从源码构建。

ROS 2 RMW 接口只允许配置部分中间件 QoS（参阅 :doc:`ROS 2 QoS 策略 <../../Concepts/Intermediate/About-Quality-of-Service-Settings>`）。不过，``rmw_fastrtps`` 还提供扩展配置能力，使开发者能够充分利用 *Fast DDS* 的更多特性。本教程将通过一系列示例，介绍如何使用 XML 文件启用这些扩展配置。

如需了解在 ROS 2 中使用 *Fast DDS* 的更多信息，请参阅 `Fast DDS 官方文档 <https://fast-dds.docs.eprosima.com/en/latest/fastdds/ros2/ros2.html>`_。

前置条件
--------

本教程假设你已经了解如何 :doc:`创建功能包 <../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>`，以及如何编写 :doc:`简单发布者和订阅者 <../Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber>`、:doc:`简单服务和客户端 <../Beginner-Client-Libraries/Writing-A-Simple-Cpp-Service-And-Client>`。示例使用 C++ 实现，但相同概念也适用于 Python 功能包。

在同一节点中混合同步和异步发布
--------------------------------

第一个示例将创建一个包含两个发布者的节点：其中一个使用同步发布模式，另一个使用异步发布模式。

``rmw_fastrtps`` 默认使用同步发布模式。在同步发布模式下，数据直接在用户线程的上下文中发送。这意味着，如果写操作期间发生阻塞调用，用户线程也会被阻塞，应用程序无法继续执行。不过，由于不需要线程间通知和上下文切换，这种模式通常具有更高的吞吐量和更低的延迟。

异步发布模式则不同：每次发布者调用写操作时，数据会先复制到队列中，随后通知后台线程（异步线程）队列中有新数据，并立即将控制权返回给用户线程，此时数据尚未真正发送。后台线程负责从队列中取出数据，并将其发送给所有匹配的 Reader。

创建包含发布者的节点
^^^^^^^^^^^^^^^^^^^^

首先，在一个新的工作空间中创建名为 ``sync_async_node_example_cpp`` 的功能包：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ mkdir -p ~/ros2_ws/src
         $ cd ~/ros2_ws/src
         $ ros2 pkg create --build-type ament_cmake --license Apache-2.0 --dependencies rclcpp std_msgs -- sync_async_node_example_cpp

   .. group-tab:: macOS

      .. code-block:: console

         $ mkdir -p ~/ros2_ws/src
         $ cd ~/ros2_ws/src
         $ ros2 pkg create --build-type ament_cmake --license Apache-2.0 --dependencies rclcpp std_msgs -- sync_async_node_example_cpp

   .. group-tab:: Windows

      .. code-block:: console

         $ md \\ros2_ws\\src
         $ cd \\ros2_ws\\src
         $ ros2 pkg create --build-type ament_cmake --license Apache-2.0 --dependencies rclcpp std_msgs -- sync_async_node_example_cpp

然后，在功能包中添加文件 ``src/sync_async_writer.cpp``，内容如下。注意，同步发布者会向 ``sync_topic`` 话题发布消息，异步发布者会向 ``async_topic`` 话题发布消息。

.. code-block:: c++

   #include <chrono>
   #include <functional>
   #include <memory>
   #include <string>
   #include "rclcpp/rclcpp.hpp"
   #include "std_msgs/msg/string.hpp"

   using namespace std::chrono_literals;

   class SyncAsyncPublisher : public rclcpp::Node
   {
   public:
     SyncAsyncPublisher()
     : Node("sync_async_publisher"), count_(0)
     {
       // 在 sync_topic 话题上创建同步发布者
       sync_publisher_ = this->create_publisher<std_msgs::msg::String>("sync_topic", 10);

       // 在 async_topic 话题上创建异步发布者
       async_publisher_ = this->create_publisher<std_msgs::msg::String>("async_topic", 10);

       // 定时器每半秒触发一次，发布新数据
       timer_ = this->create_wall_timer(
         500ms, std::bind(&SyncAsyncPublisher::timer_callback, this));
     }

   private:
     void timer_callback()
     {
       // 创建同步消息
       auto sync_message = std_msgs::msg::String();
       sync_message.data = "SYNC: Hello, world! " + std::to_string(count_);

       RCLCPP_INFO(this->get_logger(), "Synchronously publishing: '%s'", sync_message.data.c_str());
       sync_publisher_->publish(sync_message);

       // 创建异步消息
       auto async_message = std_msgs::msg::String();
       async_message.data = "ASYNC: Hello, world! " + std::to_string(count_);

       RCLCPP_INFO(this->get_logger(), "Asynchronously publishing: '%s'", async_message.data.c_str());
       async_publisher_->publish(async_message);

       // 为下一条消息更新计数
       count_++;
     }

     rclcpp::TimerBase::SharedPtr timer_;
     rclcpp::Publisher<std_msgs::msg::String>::SharedPtr async_publisher_;
     rclcpp::Publisher<std_msgs::msg::String>::SharedPtr sync_publisher_;
     size_t count_;
   };

   int main(int argc, char * argv[])
   {
     rclcpp::init(argc, argv);
     rclcpp::spin(std::make_shared<SyncAsyncPublisher>());
     rclcpp::shutdown();
     return 0;
   }

.. include:: ../../_internal/Rclcpp-Convenience-Header-Note.rst

打开 ``CMakeLists.txt``，添加名为 ``SyncAsyncWriter`` 的可执行程序，以便通过 ``ros2 run`` 运行节点：

.. code-block:: cmake

   add_executable(SyncAsyncWriter src/sync_async_writer.cpp)
   ament_target_dependencies(SyncAsyncWriter rclcpp std_msgs)

最后，添加 ``install(TARGETS ...)`` 配置，使 ``ros2 run`` 能够找到可执行程序：

.. code-block:: cmake

   install(TARGETS
     SyncAsyncWriter
     DESTINATION lib/${PROJECT_NAME})

可以删除 ``CMakeLists.txt`` 中不必要的部分和注释，整理后的文件如下：

.. code-block:: cmake

   cmake_minimum_required(VERSION 3.8)
   project(sync_async_node_example_cpp)

   # 默认使用 C++14
   if(NOT CMAKE_CXX_STANDARD)
     set(CMAKE_CXX_STANDARD 14)
   endif()

   if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
     add_compile_options(-Wall -Wextra -Wpedantic)
   endif()

   find_package(ament_cmake REQUIRED)
   find_package(rclcpp REQUIRED)
   find_package(std_msgs REQUIRED)

   add_executable(SyncAsyncWriter src/sync_async_writer.cpp)
   ament_target_dependencies(SyncAsyncWriter rclcpp std_msgs)

   install(TARGETS
     SyncAsyncWriter
     DESTINATION lib/${PROJECT_NAME})

   ament_package()

如果现在直接构建并运行该节点，两个发布者的行为将完全相同，都会使用异步发布模式，因为这是默认发布模式。可以在启动节点时通过 XML 文件修改默认发布模式。

创建包含 profile 配置的 XML 文件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

创建名为 ``SyncAsync.xml`` 的文件，内容如下：

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8" ?>
   <profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
     <!-- 默认发布者 profile -->
     <publisher profile_name="default_publisher" is_default_profile="true">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     </publisher>

     <!-- 默认订阅者 profile -->
     <subscriber profile_name="default_subscriber" is_default_profile="true">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     </subscriber>

     <!-- sync_topic 话题的发布者 profile -->
     <publisher profile_name="/sync_topic">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
       <qos>
         <publishMode>
           <kind>SYNCHRONOUS</kind>
         </publishMode>
       </qos>
     </publisher>

     <!-- async_topic 话题的发布者 profile -->
     <publisher profile_name="/async_topic">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
       <qos>
         <publishMode>
           <kind>ASYNCHRONOUS</kind>
         </publishMode>
       </qos>
     </publisher>
   </profiles>

可以看到，这里定义了多个发布者和订阅者 profile：两个默认 profile 通过 ``is_default_profile="true"`` 标记；另外两个 profile 的名称分别与前面定义的话题 ``sync_topic`` 和 ``async_topic`` 对应。后两个 profile 分别将发布模式设置为 ``SYNCHRONOUS`` 和 ``ASYNCHRONOUS``。

还需要注意，所有 profile 都指定了 ``historyMemoryPolicy``。这是示例正常运行所必需的，原因将在本教程后面解释。

执行发布者节点
^^^^^^^^^^^^^^

需要导出以下环境变量，才能加载 XML 文件：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

   .. group-tab:: macOS

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ SET RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ SET RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ SET FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

最后，确保已经加载工作空间环境，然后运行节点：

.. code-block:: console

   $ source install/setup.bash
   $ ros2 run sync_async_node_example_cpp SyncAsyncWriter
   [INFO] [1612972049.994630332] [sync_async_publisher]: Synchronously publishing: 'SYNC: Hello, world! 0'
   [INFO] [1612972049.995097767] [sync_async_publisher]: Asynchronously publishing: 'ASYNC: Hello, world! 0'
   [INFO] [1612972050.494478706] [sync_async_publisher]: Synchronously publishing: 'SYNC: Hello, world! 1'
   [INFO] [1612972050.494664334] [sync_async_publisher]: Asynchronously publishing: 'ASYNC: Hello, world! 1'
   [INFO] [1612972050.994368474] [sync_async_publisher]: Synchronously publishing: 'SYNC: Hello, world! 2'
   [INFO] [1612972050.994549851] [sync_async_publisher]: Asynchronously publishing: 'ASYNC: Hello, world! 2'

现在，同一个节点中已经同时运行了一个同步发布者和一个异步发布者。

创建包含订阅者的节点
^^^^^^^^^^^^^^^^^^^^

接下来创建一个新节点，其中的订阅者分别监听 ``sync_topic`` 和 ``async_topic`` 话题。

在新的源文件 ``src/sync_async_reader.cpp`` 中写入以下内容：

.. code-block:: c++

   #include <functional>
   #include <memory>
   #include "rclcpp/rclcpp.hpp"
   #include "std_msgs/msg/string.hpp"

   using std::placeholders::_1;

   class SyncAsyncSubscriber : public rclcpp::Node
   {
   public:
     SyncAsyncSubscriber()
     : Node("sync_async_subscriber")
     {
       // 创建监听 sync_topic 的订阅者，并绑定 topic_callback
       sync_subscription_ = this->create_subscription<std_msgs::msg::String>(
         "sync_topic", 10, std::bind(&SyncAsyncSubscriber::topic_callback, this, _1));

       // 创建监听 async_topic 的订阅者，并绑定 topic_callback
       async_subscription_ = this->create_subscription<std_msgs::msg::String>(
         "async_topic", 10, std::bind(&SyncAsyncSubscriber::topic_callback, this, _1));
     }

   private:
     void topic_callback(const std_msgs::msg::String & msg) const
     {
       RCLCPP_INFO(this->get_logger(), "I heard: '%s'", msg.data.c_str());
     }

     rclcpp::Subscription<std_msgs::msg::String>::SharedPtr sync_subscription_;
     rclcpp::Subscription<std_msgs::msg::String>::SharedPtr async_subscription_;
   };

   int main(int argc, char * argv[])
   {
     rclcpp::init(argc, argv);
     rclcpp::spin(std::make_shared<SyncAsyncSubscriber>());
     rclcpp::shutdown();
     return 0;
   }

打开 ``CMakeLists.txt``，在前面的 ``SyncAsyncWriter`` 之后添加名为 ``SyncAsyncReader`` 的可执行程序：

.. code-block:: cmake

   add_executable(SyncAsyncReader src/sync_async_reader.cpp)
   ament_target_dependencies(SyncAsyncReader rclcpp std_msgs)

   install(TARGETS
     SyncAsyncReader
     DESTINATION lib/${PROJECT_NAME})

执行订阅者节点
^^^^^^^^^^^^^^

保持一个终端中的发布者节点运行，打开另一个终端，并导出加载 XML 所需的环境变量：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

   .. group-tab:: macOS

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ SET RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ SET RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ SET FASTRTPS_DEFAULT_PROFILES_FILE=path/to/SyncAsync.xml

最后，确保已经加载工作空间环境并运行节点：

.. code-block:: console

   $ source install/setup.bash
   $ ros2 run sync_async_node_example_cpp SyncAsyncReader
   [INFO] [1612972054.495429090] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 10'
   [INFO] [1612972054.995410057] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 10'
   [INFO] [1612972055.495453494] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 11'
   [INFO] [1612972055.995396561] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 11'
   [INFO] [1612972056.495534818] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 12'
   [INFO] [1612972056.995473953] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 12'

示例分析
^^^^^^^^

XML 配置 profile
~~~~~~~~~~~~~~~~

XML 文件定义了多个发布者和订阅者配置。可以定义一个默认发布者 profile，以及多个针对特定话题的发布者 profile。唯一要求是所有发布者 profile 的名称必须不同，并且只能有一个默认 profile。订阅者也遵循相同规则。

要为特定话题定义配置，只需将 profile 命名为 ROS 2 话题名称（例如示例中的 ``/sync_topic`` 和 ``/async_topic``），``rmw_fastrtps`` 就会将该 profile 应用于该话题的所有发布者和订阅者。

默认配置 profile 通过 ``is_default_profile`` 属性设置为 ``true`` 来标识。当不存在名称与话题名称匹配的 profile 时，就会使用默认 profile 作为回退配置。

环境变量 ``FASTRTPS_DEFAULT_PROFILES_FILE`` 用于告诉 *Fast DDS* 应从哪个路径加载 XML 配置文件。

RMW_FASTRTPS_USE_QOS_FROM_XML
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在所有可配置属性中，``rmw_fastrtps`` 对 ``publishMode`` 和 ``historyMemoryPolicy`` 的处理方式有所不同。默认情况下，``rmw_fastrtps`` 实现内部将这两个值分别设置为 ``ASYNCHRONOUS`` 和 ``PREALLOCATED_WITH_REALLOC``，并忽略 XML 文件中设置的值。要使用 XML 文件中的值，必须将环境变量 ``RMW_FASTRTPS_USE_QOS_FROM_XML`` 设置为 ``1``。

不过，这会带来**另一个需要注意的问题**：如果设置了 ``RMW_FASTRTPS_USE_QOS_FROM_XML``，但 XML 文件没有定义 ``publishMode`` 或 ``historyMemoryPolicy``，那么这些属性将使用 *Fast DDS* 的默认值，而不是 ``rmw_fastrtps`` 的默认值。

这一点尤其需要注意 ``historyMemoryPolicy``。因为 *Fast DDS* 的默认值是 ``PREALLOCATED``，而该值无法用于 ROS 2 话题数据类型。因此，示例中显式设置了一个有效值 ``DYNAMIC``。

rmw_qos_profile_t 的优先级
~~~~~~~~~~~~~~~~~~~~~~~~~~

除非设置为 ``*_SYSTEM_DEFAULT``，否则 ROS 2 的 QoS（包含在 `rmw_qos_profile_t <http://docs.ros2.org/latest/api/rmw/structrmw__qos__profile__t.html>`_ 中）始终优先生效。

如果某项 QoS 设置为 ``*_SYSTEM_DEFAULT``，则会应用 XML 中的值；如果 XML 中也没有对应配置，则使用 *Fast DDS* 默认值。这意味着，只要 ``rmw_qos_profile_t`` 中某项 QoS 被设置为 ``*_SYSTEM_DEFAULT`` 以外的值，XML 中对应的配置就会被忽略。

通过 XML 使用其他 Fast DDS 功能
--------------------------------

虽然已经创建了一个包含两个不同配置发布者的节点，但还不容易观察到它们的行为差异。掌握 XML profile 的基础知识后，可以用它们配置一些能够直观体现差异的功能。

本节将设置其中一个发布者允许匹配的订阅者最大数量，并为另一个发布者设置分区。注意，这只是 ``rmw_fastrtps`` 能通过 XML 文件调整的众多配置属性中的简单示例。完整列表请参阅 `Fast DDS XML profile 文档 <https://fast-dds.docs.eprosima.com/en/latest/fastdds/xml_configuration/xml_configuration.html#xml-profiles>`_。

限制匹配的订阅者数量
^^^^^^^^^^^^^^^^^^^^

为 ``/async_topic`` 发布者 profile 添加最大匹配订阅者数量。配置如下：

.. code-block:: xml

   <!-- async_topic 话题的发布者 profile -->
   <publisher profile_name="/async_topic">
     <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     <qos>
       <publishMode>
         <kind>ASYNCHRONOUS</kind>
       </publishMode>
     </qos>
     <matchedSubscribersAllocation>
       <initial>0</initial>
       <maximum>1</maximum>
       <increment>1</increment>
     </matchedSubscribersAllocation>
   </publisher>

这样就将匹配的订阅者数量限制为 1。

现在打开三个终端，不要忘记在每个终端中加载工作空间环境并设置所需环境变量。第一个终端运行发布者节点，另外两个终端分别运行订阅者节点。

你会看到，只有第一个订阅者节点能够同时接收两个话题的消息。第二个订阅者无法在 ``/async_topic`` 上完成匹配，因为发布者已经达到最大匹配订阅者数量，不再允许新的匹配。因此，第三个终端中只能收到 ``/sync_topic`` 的消息：

.. code-block:: console

   [INFO] [1613127657.088860890] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 18'
   [INFO] [1613127657.588896594] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 19'
   [INFO] [1613127658.088849401] [sync_async_subscriber]: I heard: 'SYNC: Hello, world! 20'

在话题中使用分区
^^^^^^^^^^^^^^^^

分区功能可以控制同一话题内哪些发布者和订阅者能够交换信息。

分区在 Domain ID 所提供的物理隔离基础上，引入了逻辑实体隔离层级。发布者要与订阅者通信，双方至少需要属于一个共同分区。分区在 Domain 和 Topic 之外，为发布者和订阅者提供了另一层隔离机制。

与 Domain 和 Topic 不同，一个端点可以同时属于多个分区。如果需要跨不同 Domain 或 Topic 共享某些数据，就必须为每个 Domain 或 Topic 创建不同的发布者，并分别维护其历史变更记录。而使用分区时，单个发布者可以通过一次话题数据变更，将同一数据样本共享到多个分区，从而减少网络负载。

现在将 ``/sync_topic`` 发布者修改为使用 ``part1`` 分区，并创建一个新的 ``/sync_topic`` 订阅者，使其使用 ``part2`` 分区。对应 profile 如下：

.. code-block:: xml

   <!-- sync_topic 话题的发布者 profile -->
   <publisher profile_name="/sync_topic">
     <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     <qos>
       <publishMode>
         <kind>SYNCHRONOUS</kind>
       </publishMode>
       <partition>
         <names>
           <name>part1</name>
         </names>
       </partition>
     </qos>
   </publisher>

   <!-- sync_topic 话题的订阅者 profile -->
   <subscriber profile_name="/sync_topic">
     <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     <qos>
       <partition>
         <names>
           <name>part2</name>
         </names>
       </partition>
     </qos>
   </subscriber>

打开两个终端，分别加载工作空间环境并设置所需环境变量。第一个终端运行发布者节点，另一个终端运行订阅者节点。

此时应该只能看到 ``/async_topic`` 的消息到达订阅者。由于 ``/sync_topic`` 的订阅者与对应发布者处于不同分区，因此无法接收该话题的数据。

.. code-block:: console

   [INFO] [1612972054.995410057] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 10'
   [INFO] [1612972055.995396561] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 11'
   [INFO] [1612972056.995473953] [sync_async_subscriber]: I heard: 'ASYNC: Hello, world! 12'

配置服务和客户端
----------------

服务和客户端各自包含一个发布者和一个订阅者，它们通过两个不同的话题通信。例如，对于名为 ``ping`` 的服务：

* 服务订阅者监听 ``/rq/ping`` 上的请求。
* 服务发布者在 ``/rr/ping`` 上发送响应。
* 客户端发布者在 ``/rq/ping`` 上发送请求。
* 客户端订阅者监听 ``/rr/ping`` 上的响应。

虽然可以使用这些话题名称在 XML 中设置配置 profile，但有时你可能希望将同一个 profile 应用于节点上的所有服务或客户端。此时，无需为每个服务生成的话题名称重复复制相同的 profile，只需创建一对名为 ``service`` 的发布者和订阅者 profile 即可。客户端也可以采用相同方式，创建一对名为 ``client`` 的 profile。

创建包含服务和客户端的节点
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

首先创建服务节点。在功能包中添加源文件 ``src/ping_service.cpp``，内容如下：

.. code-block:: c++

   #include <memory>
   #include "rclcpp/rclcpp.hpp"
   #include "example_interfaces/srv/trigger.hpp"

   // 服务回调：返回 success=true，并在终端打印请求信息
   void ping(
     const std::shared_ptr<example_interfaces::srv::Trigger::Request> request,
     std::shared_ptr<example_interfaces::srv::Trigger::Response> response)
   {
     // 本例不使用请求数据
     (void) request;
     response->success = true;
     RCLCPP_INFO(rclcpp::get_logger("ping_server"), "Incoming request");
     RCLCPP_INFO(rclcpp::get_logger("ping_server"), "Sending back response");
   }

   int main(int argc, char ** argv)
   {
     rclcpp::init(argc, argv);
     std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("ping_server");
     rclcpp::Service<example_interfaces::srv::Trigger>::SharedPtr service =
       node->create_service<example_interfaces::srv::Trigger>("ping", &ping);
     RCLCPP_INFO(rclcpp::get_logger("ping_server"), "Ready to serve.");
     rclcpp::spin(node);
     rclcpp::shutdown();
   }

在文件 ``src/ping_client.cpp`` 中创建客户端，内容如下：

.. code-block:: c++

   #include <chrono>
   #include <memory>
   #include "rclcpp/rclcpp.hpp"
   #include "example_interfaces/srv/trigger.hpp"

   using namespace std::chrono_literals;

   int main(int argc, char ** argv)
   {
     rclcpp::init(argc, argv);
     std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("ping_client");
     rclcpp::Client<example_interfaces::srv::Trigger>::SharedPtr client =
       node->create_client<example_interfaces::srv::Trigger>("ping");

     auto request = std::make_shared<example_interfaces::srv::Trigger::Request>();

     // 等待服务可用
     while (!client->wait_for_service(1s)) {
       if (!rclcpp::ok()) {
         RCLCPP_ERROR(rclcpp::get_logger("ping_client"), "Interrupted while waiting for the service. Exiting.");
         return 0;
       }
       RCLCPP_INFO(rclcpp::get_logger("ping_client"), "Service not available, waiting again...");
     }

     RCLCPP_INFO(rclcpp::get_logger("ping_client"), "Sending request");
     auto result = client->async_send_request(request);

     if (rclcpp::spin_until_future_complete(node, result) ==
       rclcpp::FutureReturnCode::SUCCESS)
     {
       RCLCPP_INFO(rclcpp::get_logger("ping_client"), "Response received");
     } else {
       RCLCPP_ERROR(rclcpp::get_logger("ping_client"), "Failed to call service ping");
     }

     rclcpp::shutdown();
     return 0;
   }

打开 ``CMakeLists.txt``，添加两个可执行程序 ``ping_service`` 和 ``ping_client``：

.. code-block:: cmake

   find_package(example_interfaces REQUIRED)

   add_executable(ping_service src/ping_service.cpp)
   ament_target_dependencies(ping_service example_interfaces rclcpp)

   add_executable(ping_client src/ping_client.cpp)
   ament_target_dependencies(ping_client example_interfaces rclcpp)

   install(TARGETS ping_service DESTINATION lib/${PROJECT_NAME})
   install(TARGETS ping_client DESTINATION lib/${PROJECT_NAME})

最后，构建该功能包。

为服务和客户端创建 XML profile
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

创建名为 ``ping.xml`` 的文件，内容如下：

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8" ?>
   <profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
     <!-- 默认发布者 profile -->
     <publisher profile_name="default_publisher" is_default_profile="true">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     </publisher>

     <!-- 默认订阅者 profile -->
     <subscriber profile_name="default_subscriber" is_default_profile="true">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
     </subscriber>

     <!-- 服务发布者使用同步模式 -->
     <publisher profile_name="service">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
       <qos>
         <publishMode><kind>SYNCHRONOUS</kind></publishMode>
       </qos>
     </publisher>

     <!-- 客户端发布者使用异步模式 -->
     <publisher profile_name="client">
       <historyMemoryPolicy>DYNAMIC</historyMemoryPolicy>
       <qos>
         <publishMode><kind>ASYNCHRONOUS</kind></publishMode>
       </qos>
     </publisher>
   </profiles>

该配置文件将服务的发布模式设置为 ``SYNCHRONOUS``，将客户端的发布模式设置为 ``ASYNCHRONOUS``。注意，这里只为服务和客户端定义了发布者 profile，也可以为它们提供订阅者 profile。

执行节点
^^^^^^^^

打开两个终端，并分别加载工作空间环境。然后设置加载 XML 所需的环境变量：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/ping.xml

   .. group-tab:: macOS

      .. code-block:: console

         $ export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ export RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ export FASTRTPS_DEFAULT_PROFILES_FILE=path/to/ping.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ SET RMW_IMPLEMENTATION=rmw_fastrtps_cpp
         $ SET RMW_FASTRTPS_USE_QOS_FROM_XML=1
         $ SET FASTRTPS_DEFAULT_PROFILES_FILE=path/to/ping.xml

在第一个终端中运行服务节点。应该可以看到服务正在等待请求：

.. code-block:: console

   $ ros2 run sync_async_node_example_cpp ping_service
   [INFO] [1612977403.805799037] [ping_server]: Ready to serve.

在第二个终端中运行客户端节点。应该可以看到客户端发送请求并收到响应：

.. code-block:: console

   $ ros2 run sync_async_node_example_cpp ping_client
   [INFO] [1612977404.805799037] [ping_client]: Sending request
   [INFO] [1612977404.825473835] [ping_client]: Response received

与此同时，服务端终端会更新输出：

.. code-block:: console

   [INFO] [1612977403.805799037] [ping_server]: Ready to serve
   [INFO] [1612977404.807314904] [ping_server]: Incoming request
   [INFO] [1612977404.836405125] [ping_server]: Sending back response