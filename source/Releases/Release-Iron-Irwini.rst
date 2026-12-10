.. _iron-release:

Iron Irwini（iron）
===================

.. toctree::
   :hidden:

   Iron-Irwini-Complete-Changelog

.. contents:: 目录
   :depth: 2
   :local:

Iron Irwini 是 ROS 2 的第九个发行版。本文列出相较 Humble 的重要变更和功能。完整变更请参阅`完整变更日志 <Iron-Irwini-Complete-Changelog>`_。

支持平台
--------

Iron Irwini 根据 `平台支持等级 <../The-ROS2-Project/Platform-Support-Tiers>`_ 支持以下平台：

Tier 1 平台：

* Ubuntu 22.04（Jammy）：``amd64`` 和 ``arm64``
* Windows 10（Visual Studio 2019）：``amd64``

Tier 2 平台：

* RHEL 9：``amd64``

Tier 3 平台：

* macOS：``amd64``
* Debian Bullseye：``amd64`

目标平台：

+--------------+------------------+---------------+------------------+------------+-----------------+----------------+
| 架构         | Ubuntu Jammy     | Windows 10    | RHEL 9           | macOS      | Debian Bullseye | OpenEmbedded / |
|              |（22.04）         |（VS2019）     |                  |            |（11）            | Yocto Project  |
+==============+==================+===============+==================+============+=================+================+
| amd64        | Tier 1 [d][a][s] | Tier 1 [a][s] | Tier 2 [d][a][s] | Tier 3 [s] | Tier 3 [s]      | Tier 3 [s]     |
+--------------+------------------+---------------+------------------+------------+-----------------+----------------+
| arm64        | Tier 1 [d][a][s] |               |                  |            | Tier 3 [s]      | Tier 3 [s]     |
+--------------+------------------+---------------+------------------+------------+-----------------+----------------+
| arm32        | Tier 3 [s]       |               |                  |            | Tier 3 [s]      | Tier 3 [s]     |
+--------------+------------------+---------------+------------------+------------+-----------------+----------------+

以下标记表示各个平台可使用的软件交付方式。

\" \[d\] \"：对于提交到 rosdistro 的功能包，将为该平台提供发行版专用软件包（Debian、RPM 等）。

\" \[a\] \"：以每个平台一个二进制归档包的形式提供发行版，其中包含 Iron ROS 2 repos 文件[^12]中的所有功能包。

\" \[s\] \"：从源代码编译。

中间件实现支持：

+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+
| 中间件库                 | 中间件提供方            | 支持等级      | 平台                        | 架构                         |
+==========================+=========================+===============+=============================+==============================+
| rmw_fastrtps_cpp*        | eProsima Fast-DDS       | Tier 1        | 所有平台                    | 所有架构                     |
+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+
| rmw_cyclonedds_cpp       | Eclipse Cyclone DDS     | Tier 1        | 所有平台                    | 所有架构                     |
+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+
| rmw_connextdds           | RTI Connext             | Tier 1        | Ubuntu、Windows 和 macOS     | 除 arm64 外的所有架构        |
+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+
| rmw_fastrtps_dynamic_cpp | eProsima Fast-DDS       | Tier 2        | 所有平台                    | 所有架构                     |
+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+
| rmw_gurumdds_cpp         | GurumNetworks GurumDDS  | Tier 3        | Ubuntu 和 Windows           | 除 arm32 外的所有架构        |
+--------------------------+-------------------------+---------------+-----------------------------+------------------------------+

\" \* \" 表示默认的 RMW 实现。

中间件实现的支持等级取决于平台支持等级。
例如，Tier 2 平台上的 Tier 1 中间件实现只能获得 Tier 2 支持。

最低语言要求：

- C++17
- Python 3.8

依赖项要求：

+-------------------+-----------------------+-----------------------------------------------------------+
|                   | 必需支持              | 推荐支持                                                  |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| 软件包            | Ubuntu    | Windows   | RHEL 9  | macOS**   | Debian          | OpenEmbedded**    |
|                   | Jammy     | 10**      |         |           | Bullseye        |                   |
+===================+===========+===========+=========+===========+=================+===================+
| CMake             | 3.22.1    | 3.22.0    | 3.20.2  | 3.14.4    | 3.18.4          | 3.22.3 / 3.16.5***|
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| EmPY              | 3.3.4     | 3.3.2     | 3.3.4   | 3.3.2                                           |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| Gazebo Classic    | 11.x.x*   | N/A       | N/A     | 11.x.x    | 11.x.x*         | N/A               |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| Gazebo (Ignition) | Fortress* | N/A       | N/A     | Fortress* | Fortress*       | N/A               |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| NumPy             | 1.21.5    | 1.18.4    | 1.20.1  | 1.18.4    | 1.19.5          | N/A               |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| Ogre              | 1.12.1*                                                       | N/A               |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| OpenCV            | 4.5.4     | 3.4.6*    | 4.6.0   | 4.2.0     | 4.5.1           | 4.1.0 / 3.2.0***  |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| OpenSSL           | 3.0.2     | 1.1.1l    | 3.0.1   | 1.1.1f    | 1.1.1i          | 1.1.1d / 1.1.1b***|
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| Python            | 3.10.6    | 3.8.3     | 3.9.14  | 3.10.8    | 3.9.1           | 3.8.2 / 3.7.5***  |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| Qt                | 5.15.3    | 5.12.12   | 5.15.3  | 5.12.3    | 5.15.2          | 5.14.1 / 5.12.5***|
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
|                   | **仅限 Linux**                                                                       |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| PCL               | 1.12.1    | N/A       | 1.12.0  | N/A       | 1.11.1          | 1.10.0            |
+-------------------+-----------+-----------+---------+-----------+-----------------+-------------------+
| **RMW DDS 中间件**                                                                                   |
+-------------------+-----------------------------------------------------------------------------------+
| Cyclone DDS       | 0.9                                                                               |
+-------------------+-----------------------------------------------------------------------------------+
| Fast-DDS          | 2.8                                                                               |
+-------------------+---------------------------------------------+-------------------------------------+
| Connext DDS       | 6.0.1                                       | N/A                                 |
+-------------------+-----------------------+---------------------+-------------------------------------+
| Gurum DDS         | 2.8.x                 | N/A                                                       |
+-------------------+-----------------------+-----------------------------------------------------------+

\" \* \" 表示该版本并非操作系统官方软件仓库中的上游版本，而是由 OSRF 或社区提供的软件包（在自定义仓库中构建和分发）。

\" \*\* \" 表示该依赖项可能发生多次版本变化，因为其软件包管理器会持续更新依赖项，且没有稳定的 API。

\" \*\*\* \" 表示 webOS OSE 提供了不同版本。

本文档仅记录 ROS 发行版首次发布时的依赖版本，之后不会随着依赖项升级而更新。
因此，这些版本号代表最低基准版本。

依赖项使用的软件包管理器：

- Ubuntu、Debian：apt
- Windows：Chocolatey、pip
- macOS：Homebrew、pip
- RHEL：dnf
- OpenEmbedded：opkg

构建系统支持：

- ament_cmake
- cmake
- setuptools

安装
----

请参阅`Iron 安装说明 <../../iron/Installation.html>`_。

本次发行版的新功能
------------------

Python 功能包 API 文档生成
^^^^^^^^^^^^^^^^^^^^^^^^^^

此前 ROS 2 已经为 C++ 功能包自动生成 API 文档。Iron 开始支持自动生成 Python 功能包 API 文档。

更多信息请参阅`rosdoc2 相关 PR <https://github.com/ros-infrastructure/rosdoc2/pull/28>`_、`PR 49 <https://github.com/ros-infrastructure/rosdoc2/pull/49>`_、`PR 51 <https://github.com/ros-infrastructure/rosdoc2/pull/51>`_ 和 `PR 52 <https://github.com/ros-infrastructure/rosdoc2/pull/52>`_。

服务内省
^^^^^^^^

现在可以针对单个服务启用服务内省。启用后，用户可以查看与服务调用相关的元数据，包括客户端请求、服务端接收请求、服务端发送响应以及客户端接收响应等事件。也可以选择内省客户端和服务端请求/响应的具体内容。

所有信息都会发布到由服务名称生成的隐藏话题中。例如，服务名称为 /myservice 时，事件会发布到 /myservice/_service_event。

该功能默认禁用。创建服务客户端或服务端后，需要调用 configure_introspection 启用。示例请参阅`C++ 服务示例 <https://github.com/ros2/demos/tree/iron/demo_nodes_cpp/src/services>`_ 和`Python 服务示例 <https://github.com/ros2/demos/blob/iron/demo_nodes_py/demo_nodes_py/services/introspection.py>`_。

更多信息请参阅`REP 2012 <https://github.com/ros-infrastructure/rep/pull/360>`_ 和`跟踪问题 <https://github.com/ros2/ros2/issues/1285>`_。

参数设置前后回调
^^^^^^^^^^^^^^^^

此前，用户可以注册参数变更回调，检查外部实体（例如 ros2 param set）对节点参数的修改，并根据参数类型和值决定是否接受整个参数集合。

Iron 新增 pre 和 post 两种回调，执行顺序如下：

* pre 参数设置回调：可以根据任意条件修改参数列表。
* set 参数设置回调：不能修改参数列表，只能根据参数类型和值接受或拒绝参数。这是已有回调。
* post 参数设置回调：只有前两个回调均成功后才执行，可以据此修改节点状态。

C++ 和 Python 参数回调示例分别见 `C++ 示例 <https://github.com/ros2/demos/blob/iron/demo_nodes_cpp/src/parameters/set_parameters_callback.cpp>`_ 和 `Python 示例 <https://github.com/ros2/demos/blob/iron/demo_nodes_py/demo_nodes_py/parameters/set_parameters_callback.py>`_。

更多信息请参阅 `rclcpp PR 1947 <https://github.com/ros2/rclcpp/pull/1947>`_、`rclpy PR 966 <https://github.com/ros2/rclpy/pull/966>`_ 和 `demos PR 565 <https://github.com/ros2/demos/pull/565>`_。

改进发现机制的配置选项
^^^^^^^^^^^^^^^^^^^^^^

此前的 ROS 2 版本提供的发现机制配置选项有限。
基于 DDS 的 RMW 实现默认会发现所有通过组播可达的节点。
可以通过设置 ``ROS_LOCALHOST_ONLY`` 环境变量，将发现范围限制在本机，但其他配置通常需要直接配置中间件，通常要使用特定中间件的 XML 文件和环境变量。

ROS Iron 保留相同的默认发现行为，但弃用 ``ROS_LOCALHOST_ONLY``，转而提供更细粒度的配置选项。

* ``ROS_AUTOMATIC_DISCOVERY_RANGE`` 用于控制 ROS 节点尝试发现其他节点的范围。有效选项如下：

  * ``SUBNET``：默认值。对于基于 DDS 的中间件，会发现所有通过组播可达的节点。
  * ``LOCALHOST``：只尝试发现同一台计算机上的其他节点。
  * ``OFF``：不自动尝试发现任何其他节点，即使节点位于同一台计算机上也不会发现。
  * ``SYSTEM_DEFAULT``：不修改任何发现设置。当用户已经为中间件配置了自定义设置，并且不希望 ROS 覆盖这些设置时，可以使用此选项。

* ``ROS_STATIC_PEERS``：使用分号（``;``）分隔的地址列表，ROS 会尝试在这些地址上发现节点。只要目标节点的发现范围没有设置为 ``OFF``，用户就可以通过该选项连接指定计算机上的节点。

例如，可以将多台机器人上的 ``ROS_AUTOMATIC_DISCOVERY_RANGE`` 设置为 ``LOCALHOST``，使它们彼此之间不进行自动发现。
当需要将 RViz 连接到其中一台机器人时，可以在终端中将该机器人的地址添加到 ``ROS_STATIC_PEERS``。
此时便可以使用 ROS 2 CLI 和可视化工具与该机器人交互。

更多信息请参阅 `ROS 2 跟踪问题 <https://github.com/ros2/ros2/issues/1359>`_。

匹配事件
^^^^^^^^

除了 QoS 事件之外，当发布者和订阅者建立或断开连接时，也可以生成匹配事件。
用户可以为每个发布者和订阅者提供回调函数，在发生匹配事件时触发，并按照自己的需求进行处理，其使用方式类似于处理收到的话题消息。

* 发布者事件：当发布者发现一个话题匹配且 QoS 兼容的订阅者，或者已连接的订阅者断开连接时触发。
* 订阅者事件：当订阅者发现一个话题匹配且 QoS 兼容的发布者，或者已连接的发布者断开连接时触发。

更多信息请参阅 `rmw 跟踪问题 <https://github.com/ros2/rmw/issues/330>`_。

* `C++ 匹配事件示例 <https://github.com/ros2/demos/blob/iron/demo_nodes_cpp/src/events/matched_event_detect.cpp>`_
* `Python 匹配事件示例 <https://github.com/ros2/demos/blob/iron/demo_nodes_py/demo_nodes_py/events/matched_event_detect.py>`_

日志记录器的外部配置服务
^^^^^^^^^^^^^^^^^^^^^^^^

现在可以通过服务远程配置节点的日志记录器级别。
创建节点时启用 ``enable_logger_service`` 选项后，将提供 ``set_logger_levels`` 和 ``get_logger_levels`` 服务。

请注意，``enable_logger_service`` 默认处于禁用状态，因此需要在创建节点时显式启用该选项。

更多信息请参阅 `ROS 2 跟踪问题 <https://github.com/ros2/ros2/issues/1355>`_。

类型描述分发
^^^^^^^^^^^^

现在可以传递 ROS 2 消息类型的相关信息，使具有相同名称但类型定义可能不同的系统能够更透明地发现彼此的兼容性。
这一组能力由 REP-2011《演进消息类型》中的部分内容定义，其中许多功能已在 Iron 中落地。

首先，新增 ``type_description_interfaces`` 功能包，为 ROS 2 通信接口类型（msg、srv、action）的描述信息提供统一的通信方式。详见 `type_description_interfaces <https://index.ros.org/p/type_description_interfaces/github-ros2-rcl_interfaces/#iron>`_。

接下来，ROS Interface Hashing Standard（RIHS，ROS 接口哈希标准）确定了类型描述的哈希方法，首个版本为 RIHS01。
所有已编译的 ROS 类型都会在构建时自动计算 RIHS 哈希，并将其写入生成的代码中，以便后续检查。
这些哈希也会在发现过程中自动传递，并包含在 ``rmw_topic_endpoint_info_t`` 中，供 ``get_publishers_info_by_topic`` 等图信息查询接口使用。

完整的 ``TypeDescription`` 数据结构以及用于生成该结构的原始源文本（例如 ``.msg`` 文件），现在默认都会嵌入消息库中，供 ``typesupport`` 或最终用户使用。
虽然我们预计大多数用户都能从这项数据中受益，但对于希望尽量减少安装空间占用的用户，可以在构建 ROS 2 Core 时定义 CMake 变量 ``ROSIDL_GENERATOR_C_DISABLE_TYPE_DESCRIPTION_CODEGEN`` 来禁用该功能。

最后，新增服务 ``type_description_interfaces/GetTypeDescription.srv``。
当节点遇到未知的 RIHS 类型哈希时，可以通过该服务向发布该类型的节点请求完整定义。
目前正在开发 ROS 2 节点原生支持该功能的实现，计划将其作为节点构造时可选的开关。
该功能尚未随当前版本发布，预计会在 2023 年年中回移植到 Iron。
在此期间，用户节点可以基于稳定的服务接口自行实现该服务。

设计提案请参阅 `REP 2011 <https://github.com/ros-infrastructure/rep/pull/358>`_。
功能开发跟踪请参阅 `Type Description Distribution <https://github.com/ros2/ros2/issues/1159>`_。

动态类型和动态消息
^^^^^^^^^^^^^^^^^^

除了上述类型描述分发功能外，还可以在运行时构造和访问动态创建的类型，即动态类型。
Iron 中的 Fast DDS 和 ``rcl`` 已支持此功能，并新增 ``rmw`` 接口，以支持以动态消息形式获取消息（即根据动态类型结构构建或遵循该结构的消息）。

首先，``rosidl`` 中新增了用于构建和操作类型描述的工具，详见 `rosidl <https://index.ros.org/r/rosidl/github-ros2-rosidl/#iron>`_。

随后新增 ``rosidl_dynamic_typesupport`` 功能包，提供与中间件无关的接口，用于在运行时构建动态类型和动态消息。
用户可以通过编程方式构建类型，也可以解析 ``type_description_interfaces/TypeDescription`` 消息来构建类型。
详见 `rosidl_dynamic_typesupport <https://index.ros.org/r/rosidl_dynamic_typesupport/github-ros2-rosidl_dynamic_typesupport/#iron>`_。

.. note::

   ``rosidl_dynamic_typesupport`` 库要求序列化支持库实现特定于中间件的动态类型行为。
   Fast DDS 的序列化支持库已在 `rosidl_dynamic_typesupport_fastrtps <https://index.ros.org/r/rosidl_dynamic_typesupport_fastrtps/github-ros2-rosidl_dynamic_typesupport_fastrtps/#iron>`__ 中实现。
   理想情况下，更多中间件也会实现相应支持库，从而扩大支持此功能的中间件范围。

最后，为了支持动态类型和动态消息，``rmw`` 和 ``rcl`` 新增了以下能力：

- 获取特定于中间件的序列化支持。
- 在运行时构建使用动态类型的消息类型支持。
- 使用动态类型获取动态消息。

目前仍在开发通过客户端库使用动态类型创建订阅的功能（参见下方 ``rclcpp`` 相关问题），但该功能何时落地或回移植尚不确定。
该功能将允许用户订阅那些类型描述仅在运行时才可知的话题。
在此期间，用户可以利用本功能新增的 ``rmw`` 和 ``rcl`` 能力，自行编写订阅动态类型的代码。

设计提案请参阅 `REP 2011 <https://github.com/ros-infrastructure/rep/pull/358>`_。
功能开发跟踪请参阅 `Dynamic Subscription <https://github.com/ros2/ros2/issues/1374>`_，其中主要工作由 `rclcpp <https://github.com/ros2/rclcpp/pull/2176>`_ 完成。

``launch``
^^^^^^^^^^

``PythonExpression`` 现在支持导入模块
""""""""""""""""""""""""""""""""""""

现在可以在执行 launch 的 ``PythonExpression`` 求值之前导入模块。
这样在计算表达式时，就可以使用额外模块提供的功能。

更多信息请参阅 `launch PR 655 <https://github.com/ros2/launch/pull/655>`_。

``ReadyToTest`` 可以从事件处理器中调用
"""""""""""""""""""""""""""""""""""""

现在可以注册一个事件处理器，并在其输出中使用 ``ReadyToTest``。
例如，可以先下载某个资源，再允许测试开始执行。

更多信息请参阅 `launch PR 665 <https://github.com/ros2/launch/pull/665>`_。

新增 ``AnySubstitution`` 和 ``AllSubstitution``
"""""""""""""""""""""""""""""""""""""""""""""

现在可以指定替换操作：当任意一个输入参数为 true 时执行 ``AnySubstitution``，或者当所有输入参数均为 true 时执行 ``AllSubstitution``。

更多详情请参阅 `launch PR 649 <https://github.com/ros2/launch/pull/649>`_。

新增用于获取 launch 日志目录的替换项
"""""""""""""""""""""""""""""""""""""

现在可以使用名为 ``LaunchLogDir`` 的替换项获取当前 launch 的日志目录。

更多详情请参阅 `launch PR 652 <https://github.com/ros2/launch/pull/652>`_。

``launch_ros``
^^^^^^^^^^^^^

新增 ``LifecycleTransition`` action
""""""""""""""""""""""""""""""""""

现在可以通过新的 ``LifecycleTransition`` action 向生命周期节点发送状态转换信号。

更多信息请参阅 `launch_ros PR 317 <https://github.com/ros2/launch_ros/pull/317>`_。

新增 ``SetROSLogDir`` action
""""""""""""""""""""""""""

现在可以通过 ``SetROSLogDir`` action 配置日志记录所使用的目录。

更多信息请参阅 `launch_ros PR 325 <https://github.com/ros2/launch_ros/pull/325>`_。

可以为 ``ComposableNode`` 指定条件
"""""""""""""""""""""""""""""""""

现在可以为 ``ComposableNode`` 指定一个条件，只有满足该条件时，才会将该节点插入其容器中。

更多信息请参阅 `launch_ros PR 311 <https://github.com/ros2/launch_ros/pull/311>`_。

``launch_testing``
^^^^^^^^^^^^^^^^^

现在可以配置进程启动超时时间
"""""""""""""""""""""""""""""

在此版本之前，``ReadyToTest`` action 会固定等待进程启动 15 秒。
如果进程启动耗时超过该时间，测试就会失败。
现在新增了 ``ready_to_test_action_timeout`` 装饰器，允许用户配置等待进程启动的时间。

更多信息请参阅 `launch PR 625 <https://github.com/ros2/launch/pull/625>`_。

``rclcpp``
^^^^^^^^

新增处理 ``Node`` 和 ``LifecycleNode`` 的范式
""""""""""""""""""""""""""""""""""""""""""

``Node`` 和 ``LifecycleNode`` 类具有相关性，因为它们都提供相同的一组基础方法（尽管 ``LifecycleNode`` 还提供额外方法）。
由于各种实现方面的考虑，这两个类并未继承自同一个基类。

这给下游代码带来了一些问题：某些代码希望同时接受 ``Node`` 或 ``LifecycleNode``。
一种解决方案是提供两个方法签名，一个接受 ``Node``，另一个接受 ``LifecycleNode``。
另一种推荐方案是让方法接受“节点接口”指针，这些指针可以从这两个类中获取，例如：

.. code-block:: C++

   void do_thing(rclcpp::node_interfaces::NodeGraphInterface graph)
   {
     fprintf(stderr, "Doing a thing\n");
   }

   void do_thing(rclcpp::Node::SharedPtr node)
   {
     do_thing(node->get_node_graph_interface());
   }

   void do_thing(rclcpp::LifecycleNode::SharedPtr node)
   {
     do_thing(node->get_node_graph_interface());
   }

这种方式可行，但当需要使用多个节点接口时，代码可能会变得比较繁琐。
为改善这一问题，现在新增了 ``NodeInterfaces`` 类，可以通过构造函数封装这些接口，然后供其他代码使用。

使用示例请参阅 `rclcpp PR 2041 <https://github.com/ros2/rclcpp/pull/2041>`_。

新增执行器类型：Events Executor
"""""""""""""""""""""""""""""""

来自 iRobot 的 ``EventsExecutor`` 已合并到 ``rclcpp`` 主代码库中。
这种替代执行器实现使用中间件实现提供的事件驱动回调，在 ``rclcpp`` 层触发回调。
除了基于推送的模型外，``EventsExecutor`` 还将定时器管理移至独立线程，这有助于提高定时器触发的准确性，并降低开销，尤其是在存在大量定时器时。

``EventsExecutor`` 已有较为完善的文档和实际应用经验，因此成为合并到 ``rclcpp`` 代码库中的有力候选。
有关最初实现提案和性能基准，请参阅 `ROS 2 中间件变更提案 <https://discourse.ros.org/t/ros2-middleware-change-proposal/15863>`_。
有关设计详情，请参阅 `设计 PR 305 <https://github.com/ros2/design/pull/305>`_。

由于 API 保持一致，试用 ``EventsExecutor`` 非常简单，只需将当前执行器实现（例如 ``SingleThreadedExecutor``）替换为以下代码：

.. code-block:: C++

    #include <rclcpp/experimental/executors/events_executor/events_executor.hpp>
    using rclcpp::experimental::executors::EventsExecutor;

    EventsExecutor executor;
    executor.add_node(node);
    executor.spin();

**注意：** ``EventsExecutor`` 和 ``TimersManager`` 目前位于 ``experimental`` 命名空间中。
虽然它已经作为独立实现使用了一段时间（见 `iRobot Events Executor <https://github.com/irobot-ros/events-executor>`_），但项目决定至少在一个发行版周期内将其放在 ``experimental`` 命名空间中，以便在该发行版周期内保留修改 API 的灵活性。
请谨慎使用，因为它不会获得与非实验性代码相同的 API/ABI 保证。

``rclpy``
^^^^^^^

等待另一个节点加入图
"""""""""""""""""""""

现在可以使用类似下面的代码，等待另一个节点加入网络图：

.. code-block:: Python

   node.wait_for_node('/fully_qualified_node_name')

更多信息请参阅 `rclpy PR 930 <https://github.com/ros2/rclpy/pull/930>`_。

实现 ``AsyncParameterClient``
""""""""""""""""""""""""""

``rclpy`` 现在新增 ``AsyncParameterClient`` 类，使其功能与 ``rclcpp`` 保持一致。
该类用于对远程节点执行参数操作，而不会阻塞调用节点。

更多信息和示例请参阅 `rclpy PR 959 <https://github.com/ros2/rclpy/pull/959>`_。

订阅回调现在可以选择接收消息信息
"""""""""""""""""""""""""""""""""

现在可以注册一种订阅回调函数，其函数签名同时接收消息和消息信息，例如：

.. code-block:: Python

   def msg_info_cb(msg, msg_info):
       print('Message info:', msg_info)

   node.create_subscription(msg_type=std_msgs.msg.String, topic='/chatter', qos_profile=10, callback=msg_info_cb)

更多信息请参阅 `rclpy PR 945 <https://github.com/ros2/rclpy/pull/945>`_。

消息信息结构包含多项内容，例如消息序列号、消息源时间戳、接收时间戳以及发布者的 GID。

更多信息请参阅 `rclpy PR 922 <https://github.com/ros2/rclpy/pull/922>`_。

消息类新增可选参数，用于隐藏字段断言
"""""""""""""""""""""""""""""""""""""""

现在，所有消息类都新增了一个可选参数，用于控制是否隐藏消息各字段类型的断言。
默认情况下，这些断言会被隐藏，从而提升运行时性能。
如果在开发或调试时需要启用断言，可以通过以下两种方式进行配置：

1. 将环境变量 ``ROS_PYTHON_CHECK_FIELDS`` 定义为 ``'1'``（这会影响项目中的所有消息）：

.. code-block:: Python

   import os
   from std_msgs.msg import String

   os.environ['ROS_PYTHON_CHECK_FIELDS'] = '1'
   new_message=String()

2. 在构造单条消息时显式设置新增参数，以便只为该消息启用断言：

.. code-block:: Python

   from std_msgs.msg import String

   new_message=String(check_fields=True)

更多信息请参阅 `rosidl_python PR 194 <https://github.com/ros2/rosidl_python/pull/194>`_。

``ros2param``
^^^^^^^^^^^

``ros2 param`` 等待节点时支持超时选项
"""""""""""""""""""""""""""""""""""

现在可以向 ``ros2 param`` 命令传递 ``--timeout`` 参数，为等待节点的过程设置超时时间。

更多信息请参阅 `ros2cli PR 802 <https://github.com/ros2/ros2cli/pull/802>`_。

移除已弃用的选项
""""""""""""""""

``dump`` 命令的 ``--output-dir`` 和 ``--print`` 选项已被移除。

更多信息请参阅 `ros2cli PR 824 <https://github.com/ros2/ros2cli/pull/824>`_。

``ros2topic``
^^^^^^^^^^^

``builtin_interfaces.msg.Time`` 的 ``now`` 关键字和 ``std_msgs.msg.Header`` 的 ``auto`` 关键字
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

现在，``ros2 topic pub`` 可以通过 ``now`` 关键字将 ``builtin_interfaces.msg.Time`` 消息设置为当前时间。
类似地，传入 ``auto`` 关键字时，会自动生成 ``std_msg.msg.Header`` 消息。
该行为与 ROS 1 的 ``rostopic`` 一致（http://wiki.ros.org/ROS/YAMLCommandLine#Headers.2Ftimestamps）。

相关 PR：`ros2/ros2cli#749 <https://github.com/ros2/ros2cli/pull/749>`_。

``ros2 topic pub`` 可以配置最大等待时间
""""""""""""""""""""""""""""""""""""

命令 ``ros2 topic pub -w 1`` 会在发布消息之前，至少等待指定数量的订阅者出现。
本次发行新增 ``--max-wait-time`` 选项，使命令在没有发现订阅者时，最多等待指定时间，然后退出。

更多信息请参阅 `ros2cli PR 800 <https://github.com/ros2/ros2cli/pull/800>`_。

``ros2 topic echo`` 可以配置最大等待时间
"""""""""""""""""""""""""""""""""""""""

现在，``ros2 topic echo`` 接受 ``--timeout`` 选项，用于控制命令等待消息发布的最长时间。

更多信息请参阅 `ros2cli PR 792 <https://github.com/ros2/ros2cli/pull/792>`_。

移除已弃用的选项
""""""""""""""""

``echo`` 命令的 ``--lost-messages`` 选项已被移除。

更多信息请参阅 `ros2cli PR 824 <https://github.com/ros2/ros2cli/pull/824>`_。

相较 Humble 发行版的变更
------------------------

默认控制台日志文件刷新行为发生变化
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

此项变更专门适用于 ROS 2 默认的、基于 ``spdlog`` 的日志后端，该后端由 ``rcl_logging_spdlog`` 实现。
现在，每次使用“error”级别日志消息时都会刷新日志文件（例如每次调用 ``RCLCPP_ERROR()``），此外还会每隔五秒定期刷新一次。

此前，``spdlog`` 除创建用于写入文件的 sink 外，没有进行其他配置。

我们对该变更进行了测试，即使在磁盘速度较慢的设备（例如 SD 卡）上，也没有发现明显的 CPU 开销。
但是，如果该变更导致问题，可以将环境变量 ``RCL_LOGGING_SPDLOG_EXPERIMENTAL_OLD_FLUSHING_BEHAVIOR=1`` 设置为旧行为。

后续希望支持完整的配置文件（参见 https://github.com/ros2/rcl_logging/issues/92），以便用户更灵活地配置日志记录方式，但目前这项工作仍处于计划阶段。

因此，**该环境变量应视为实验性选项；当 ``rcl_logging_spdlog`` 日志后端加入配置文件支持后，该变量可能在不经过弃用流程的情况下被移除。**

有关此项变更的更多详情，请参阅 Pull Request：https://github.com/ros2/rcl_logging/pull/95。

``ament_cmake_auto``
^^^^^^^^^^^^^^^^^^^

自动添加的 include 依赖现在标记为 SYSTEM
"""""""""""""""""""""""""""""""""""""""""""

使用 ``ament_auto_add_executable`` 或 ``ament_auto_add_library`` 时，现在会自动将依赖项标记为 ``SYSTEM``。
这意味着依赖项头文件中的警告不会被报告。

更多详情请参阅 https://github.com/ament/ament_cmake/pull/385。

``ament_cmake_nose``
^^^^^^^^^^^^^^^^^^

该功能包已弃用并移除
""""""""""""""""""

Python ``nose`` 软件包早已弃用。
由于目前发布到 Humble 或 Rolling 的开源功能包均不再依赖该软件包，因此本次发行弃用并移除了围绕它的 ament 封装。

更多信息请参阅 https://github.com/ament/ament_cmake/pull/415。

``ament_lint``
^^^^^^^^^^^^

可以从代码检查中排除文件
"""""""""""""""""""""""

现在可以通过设置 CMake 变量 ``AMENT_LINT_AUTO_FILE_EXCLUDE``，从代码检查中排除指定文件。
该变量需要在调用 ``ament_lint_auto_find_test_dependencies`` 之前设置。

更多信息请参阅 https://github.com/ament/ament_lint/pull/386。

``camera_info_manager``
^^^^^^^^^^^^^^^^^^^^^

支持生命周期节点
""""""""""""""""

``camera_info_manager`` 现在除了支持普通 ROS 2 节点外，还支持生命周期节点。

更多信息请参阅 https://github.com/ros-perception/image_common/pull/190。

``launch``
^^^^^^^^

``LaunchConfigurationEquals`` 和 ``LaunchConfigurationNotEquals`` 已弃用
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

``LaunchConfigurationEquals`` 和 ``LaunchConfigurationNotEquals`` 条件已被弃用，并将在未来版本中移除。
应改用通用性更强的 ``Equals`` 和 ``NotEquals`` 替换项。

更多详情请参阅 https://github.com/ros2/launch/pull/649。

``launch_ros``
^^^^^^^^^^^^

将名称中使用 ``Ros`` 的类重命名为 ``ROS``，以符合 PEP8
"""""""""""""""""""""""""""""""""""""""""""""""""""""""

以下类已更名：

* ``launch_ros.actions.RosTimer`` -> ``launch_ros.actions.ROSTimer``
* ``launch_ros.actions.PushRosNamespace`` -> ``launch.actions.PushROSNamespace``

旧类名仍然保留，但将被弃用。

更多信息请参阅 https://github.com/ros2/launch_ros/pull/326。

``launch_xml``
^^^^^^^^^^^^

XML 前端支持 ``emulate_tty``
"""""""""""""""""""""""""""

此前多个发行版已经支持在 ``launch`` Python 代码中使用伪终端模拟 TTY（例如实现彩色输出）。
现在，XML 前端也支持此功能，可以在 executable 命令中传递 ``emulate_tty`` 参数。

更多信息请参阅 https://github.com/ros2/launch/pull/669。

XML 前端支持 ``sigterm_timeout`` 和 ``sigkill_timeout``
"""""""""""""""""""""""""""""""""""""""""""""""""""

此前多个发行版已经支持在 ``launch`` Python 代码中配置 SIGTERM 和 SIGKILL 信号的最大超时时间。
现在，XML 前端也支持此功能，可以在 executable 命令中传递 ``sigterm_timeout`` 或 ``sigkill_timeout`` 参数。

更多信息请参阅 https://github.com/ros2/launch/pull/667。

``launch_yaml``
^^^^^^^^^^^^^

YAML 前端支持 ``emulate_tty``
""""""""""""""""""""""""""""

此前多个发行版已经支持在 ``launch`` Python 代码中使用伪终端模拟 TTY（例如实现彩色输出）。
现在，YAML 前端也支持此功能，可以在 executable 命令中传递 ``emulate_tty`` 参数。

更多信息请参阅 https://github.com/ros2/launch/pull/669。

YAML 前端支持 ``sigterm_timeout`` 和 ``sigkill_timeout``
""""""""""""""""""""""""""""""""""""""""""""""""""""

此前多个发行版已经支持在 ``launch`` Python 代码中配置 SIGTERM 和 SIGKILL 信号的最大超时时间。
现在，YAML 前端也支持此功能，可以在 executable 命令中传递 ``sigterm_timeout`` 或 ``sigkill_timeout`` 参数。

更多信息请参阅 https://github.com/ros2/launch/pull/667。

``message_filters``
^^^^^^^^^^^^^^^^^

新增近似时间同步策略
""""""""""""""""""

新增更简单的近似时间同步策略 ``ApproximateEpsilonTime``。
该策略与 ``ExactTime`` 类似，但允许时间戳在 epsilon 容差范围内存在差异。

更多信息请参阅 https://github.com/ros2/message_filters/pull/84。

新增上采样时间策略
""""""""""""""""

新增名为 ``LatestTime`` 的时间策略。
该策略可以通过零阶保持上采样，根据消息频率同步最多 9 条消息。

更多信息请参阅 https://github.com/ros2/message_filters/pull/73。

``rcl_yaml_param_parser``
^^^^^^^^^^^^^^^^^^^^^^^

参数文件支持 YAML ``!!str`` 语法
"""""""""""""""""""""""""""""

现在可以使用 YAML ``!!str`` 语法，强制 ROS 参数文件解析器将某个字段解释为字符串。

更多信息请参阅 https://github.com/ros2/rcl/pull/999。

``rclcpp``
^^^^^^^^^^

多线程执行器的默认线程数发生变化
""""""""""""""""""""""""""""""""

如果用户没有另行指定，多线程执行器的默认线程数现在会设置为计算机上的 CPU 数量。
如果底层操作系统不支持获取该信息，则默认线程数设置为 2。

更多信息请参阅 https://github.com/ros2/rclcpp/pull/2032。

当 KEEP_LAST QoS 的深度设置为 0 时，现在会打印警告
"""""""""""""""""""""""""""""""""""""""""""""""""""""""

将 KEEP_LAST QoS 的深度设置为 0 是不合理的，因为这样实体将无法发送或接收任何数据。
现在，如果指定了这种组合，``rclcpp`` 会打印警告，但仍会继续执行，并让底层中间件选择合理的值（通常为深度 1）。

更多信息请参阅 https://github.com/ros2/rclcpp/pull/2048。

移除已弃用的 ``RCLCPP_SCOPE_EXIT`` 宏
"""""""""""""""""""""""""""""""""""""

在 Humble 中，``RCLCPP_SCOPE_EXIT`` 宏已被弃用，建议改用 ``RCPPUTILS_SCOPE_EXIT``。
在 Iron 中，``RCLCPP_SCOPE_EXIT`` 宏已被完全移除。

``rclpy``
^^^^^^^

多线程执行器的默认线程数发生变化
""""""""""""""""""""""""""""""""

如果用户没有另行指定，多线程执行器的默认线程数现在会设置为计算机上的 CPU 数量。
如果底层操作系统不支持获取该信息，则默认线程数设置为 2。

更多信息请参阅 https://github.com/ros2/rclpy/pull/1031。

当 KEEP_LAST QoS 的深度设置为 0 时，现在会打印警告
"""""""""""""""""""""""""""""""""""""""""""""""""""""""

将 KEEP_LAST QoS 的深度设置为 0 是不合理的，因为这样实体将无法发送或接收任何数据。
现在，如果指定了这种组合，``rclpy`` 会打印警告，但仍会继续执行，并让底层中间件选择合理的值（通常为深度 1）。

更多信息请参阅 https://github.com/ros2/rclpy/pull/1048。

Time 和 Duration 与其他类型比较时不再抛出异常
""""""""""""""""""""""""""""""""""""""""""""""""

现在，可以将 ``rclpy.time.Time`` 和 ``rclpy.duration.Duration`` 与其他类型进行比较，而不会引发异常。
如果这些类型不可比较，比较结果将返回 ``False``。
请注意，这是相较于之前发行版的行为变化。

.. code-block:: Python

   print(None in [rclpy.time.Time(), rclpy.duration.Duration()])  # 现在打印 "False"，而不是抛出 TypeError

更多信息请参阅 https://github.com/ros2/rclpy/pull/1007。

``rcutils``
^^^^^^^^^

提升消息日志记录性能
""""""""""""""""""""

用于输出日志消息的代码（``RCUTILS_LOG_*`` 或 ``RCLCPP_*``）已经过优化，以减少开销。
现在，这些日志消息的输出效率更高，但仍不应以很高的频率调用。

更多信息请参阅 https://github.com/ros2/rcutils/pull/381、https://github.com/ros2/rcutils/pull/372、https://github.com/ros2/rcutils/pull/369 和 https://github.com/ros2/rcutils/pull/367。

移除已弃用的 ``rcutils/get_env.h`` 头文件
""""""""""""""""""""""""""""""""""""""""

在 Humble 中，``rcutils/get_env.h`` 头文件已被弃用，建议改用 ``rcutils/env.h``。
在 Iron 中，``rcutils/get_env.h`` 头文件已被完全移除。

``rmw``
^^^^^

将 GID 存储长度改为 16 字节
"""""""""""""""""""""""""""

RMW 层中的 GID 用作 ROS 图中各写入者的全局唯一标识符。
此前，由于旧版 RMW 实现中的一个错误，该值被错误地设置为 24 字节。
但该定义应由 ``rmw`` 功能包统一规定，并由所有实现遵循。
因此，本次发行将其定义为 16 字节（符合 DDS 标准），并修改所有实现以使用该定义。

更多信息请参阅 https://github.com/ros2/rmw/pull/345，以及已关闭但仍相关的 https://github.com/ros2/rmw/pull/328。

``rmw_dds_common``
^^^^^^^^^^^^^^^^

将 GID 存储长度改为 16 字节
"""""""""""""""""""""""""""

配合 ``rmw`` 层的变更，将发送 GID 信息的消息也改为 16 字节。

更多信息请参阅 https://github.com/ros2/rmw_dds_common/pull/68。

``ros2topic``
^^^^^^^^^^^

``ros2 topic hz/bw/pub`` 现在遵循 ``use_sim_time``
"""""""""""""""""""""""""""""""""""""""""""""""

在仿真环境中，ROS 2 生态系统通常使用仿真器发布的 ``/clock`` 话题获取时间，而不是使用系统时钟。
ROS 2 节点通常通过设置节点的 ``use_sim_time`` 参数获知这一变化。
现在，``ros2 topic`` 命令中的 ``hz``、``bw`` 和 ``pub`` 所创建的节点也会遵循该参数，并在适当情况下使用仿真时间。

更多信息请参阅 https://github.com/ros2/ros2cli/pull/754。

``rosbag2``
^^^^^^^^^

默认 bag 文件类型改为 ``mcap``
"""""""""""""""""""""""""""""

在此发行版之前，rosbag2 默认会将数据录制到 SQLite3 数据库中。
测试发现，在许多情况下，这种格式的性能不足，并且缺少一些离线处理所需的功能。

为满足这些需求，开发了一种名为 ``mcap`` 的新 bag 格式（其设计受到原始 ROS 1 bag 文件格式的启发）。
这种 bag 文件格式具备 SQLite3 格式所缺少的多项功能，性能也应当更好。

本次发行将新录制 bag 时的默认文件格式切换为 ``mcap``。
旧的 ``sqlite3`` 文件格式仍然可用，用户仍可以根据需要选择使用它进行录制。
本次发行也支持播放 ``sqlite3`` 和 ``mcap`` 两种格式的数据。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1160。

SQLite3 插件现在会在 bag 文件中保存消息定义
"""""""""""""""""""""""""""""""""""""""""""""

现在，``sqlite3`` 数据库文件也支持以与 ``mcap`` 文件相同的格式保存消息定义。
这使第三方工具能够反序列化由 ``sqlite3`` 插件录制的 rosbag2 文件，而无需在解码机器上安装录制该 bag 时所使用的全部原始 ``.msg`` 文件的对应版本。

更多信息请参阅 https://github.com/ros2/rosbag2/issues/782 和 https://github.com/ros2/rosbag2/pull/1293。

新增播放和录制控制功能
""""""""""""""""""""""

本次增加了多个 Pull Request，以增强用户对 bag 播放过程的控制。
Pull Request `960 <https://github.com/ros2/rosbag2/pull/960>`_ 增加了按指定秒数播放 bag 的能力。
Pull Request `1005 <https://github.com/ros2/rosbag2/pull/1005>`_ 增加了播放 bag 直到指定时间戳的能力。
另一个 Pull Request `1007 <https://github.com/ros2/rosbag2/pull/1007>`_ 增加了通过服务调用远程停止播放的能力。
停止操作会在播放器处于暂停状态时先取消暂停，然后停止播放；如果 ``play()`` 方法正在执行，也会强制使其退出。

通过服务调用管理录制过程
""""""""""""""""""""""""

现在新增了从远程节点控制录制过程的选项。
Pull Request `1131 <https://github.com/ros2/rosbag2/pull/1131>`_ 增加了通过服务调用暂停和恢复录制的能力。
另一个 Pull Request `1115 <https://github.com/ros2/rosbag2/pull/1115>`_ 增加了通过发送服务调用，在录制过程中拆分 bag 的能力。

播放期间通过正则表达式过滤话题
"""""""""""""""""""""""""""""""

用户有时只需要重放录制 bag 中的一部分话题，以下两个 Pull Request 增加了这种能力。
Pull Request `1034 <https://github.com/ros2/rosbag2/pull/1034>`_ 新增 ``--topics-regex`` 选项，允许通过正则表达式过滤话题。
``--topics-regex`` 选项接受多个以空格分隔的正则表达式。
Pull Request `1046 <https://github.com/ros2/rosbag2/pull/1046>`_ 则新增 ``--exclude``（以及 ``-x``）选项，允许通过正则表达式排除不希望重放的话题。

允许插件注册自己的 CLI 动词参数
"""""""""""""""""""""""""""""""

Pull Request `1209 <https://github.com/ros2/rosbag2/pull/1209>`_ 增加了 ``rosbag2`` 插件注册可选 Python 入口点的能力，以提供插件专用的 CLI 参数值。
因此，``ros2 bag record`` 命令的 ``--storage-preset-profile`` 选项，其有效选项会根据底层存储插件的不同而变化。

其他变更
""""""""

Pull Request `1038 <https://github.com/ros2/rosbag2/pull/1038>`_ 增加了在 ``metadata.yaml`` 文件的 ``custom`` 字段中记录任意键值对的能力。
当用户需要保存某些硬件专用 ID，或录制数据时所在位置的坐标时，这项功能会很有用。
Pull Request `1180 <https://github.com/ros2/rosbag2/pull/1180>`_ 新增了 ``--node-name`` 命令行选项，允许更改录制器底层节点的名称。
该选项可用于创建包含多个 rosbag2 recorder 实例的远程分布式录制系统。
这样就可以向指定的 rosbag2 recorder 实例发送服务调用，以管理录制过程。

``rosidl_python``
^^^^^^^^^^^^^^^

修改 ``__slots__`` 属性的内容
"""""""""""""""""""""""""""

此前，Python 消息类的 ``__slots__`` 属性用于存储消息字段名称。
在 Iron 中，该属性不再只包含消息结构中的字段名称，还会包含所有类成员的名称。
因此，用户不应再依赖该属性获取字段名称信息，而应改用 ``get_field_and_field_types()`` 方法。

更多信息请参阅 https://github.com/ros2/rosidl_python/pull/194。

``rviz``
^^^^^^

地图显示现在可以采用二值方式显示
"""""""""""""""""""""""""""""""""

RViz 的地图显示现在可以将地图显示为二值形式，并允许设置阈值。
这在检查地图或配合具有可配置阈值的规划器使用时会很有帮助。

更多信息请参阅 https://github.com/ros2/rviz/pull/846。

相机显示插件遵循 CameraInfo 消息中的 ROI
"""""""""""""""""""""""""""""""""""""""""

如果 CameraInfo 消息提供了感兴趣区域（ROI）设置，CameraDisplay 插件现在会遵循这些设置。
这考虑到了相机驱动程序可能已经裁剪图像以减少带宽占用的情况。

更多信息请参阅 https://github.com/ros2/rviz/pull/864。

SOLIDWORKS 生成的二进制 STL 文件现在可以正常加载
""""""""""""""""""""""""""""""""""""""""""""""""

STL 加载器已作出修改，现在可以接受包含单词 ``solid`` 的 SOLIDWORKS 二进制 STL 文件。
从技术上讲，这违反了 STL 规范，但这种情况较为常见，因此增加了专门的处理逻辑来兼容这些文件。

更多信息请参阅 https://github.com/ros2/rviz/pull/917。

``tracetools``
^^^^^^^^^^^^

Linux 上默认包含跟踪插桩
""""""""""""""""""""""""

ROS 2 核心此前已经包含跟踪插桩功能，但默认情况下这些插桩代码不会被编译进去。
如果要使用插桩，必须先手动安装 LTTng 跟踪器，然后从源码重新构建 ROS 2。
在 Iron 中，跟踪插桩和 tracepoint 默认包含在构建中，因此 LTTng 跟踪器现在成为 ROS 2 的依赖项。

请注意，这项变更仅适用于 Linux。

更多信息请参阅 https://github.com/ros2/ros2_tracing/pull/31 和 https://github.com/ros2/ros2/issues/1177。
有关移除插桩（或在 Humble 及更早版本中添加插桩）的方法，请参阅 :doc:``../How-To-Guides/Building-ROS-2-with-Tracing-Instrumentation``。

新增 ``rclcpp`` 进程内通信 tracepoint
"""""""""""""""""""""""""""""""""""

新增了用于支持 ``rclcpp`` 进程内通信的 tracepoint。
这使用户能够评估进程内通信中消息发布与回调开始执行之间的时间间隔。

更多信息请参阅 https://github.com/ros2/ros2_tracing/pull/30 和 https://github.com/ros2/rclcpp/pull/2091。

已知问题
--------

* ``rmw_connextdds`` 无法与 Windows 二进制发行软件包配合使用。
  RTI 不再分发用于 Windows 二进制软件包构建任务的 ``RTI ConnextDDS 6.0.1``。
  目前 RTI 分发的是 ``RTI ConnextDDS 6.1.0``，该版本与已生成的二进制文件 ABI 不兼容。
  解决方法是在 Windows 上从源码构建 ROS 2 和 ``rmw_connextdds``。

* Windows 上的 ``sros2`` 要求用户将 Python ``cryptography`` 模块降级为 ``cryptography==38.0.4``，详见 `相关问题 <https://github.com/ros2/sros2/issues/285>`_。

* ``ros1_bridge`` 无法与来自 `Ubuntu 上游软件仓库 <https://packages.ubuntu.com/jammy/ros-core-dev>`_ 的 ROS Noetic 软件包配合使用。
  建议的解决方法是从源码构建 ROS Noetic，然后使用该版本构建 ``ros1_bridge``。

发行时间线
----------

    2022 年 11 月 - 平台决策
        更新 REP 2000，确定目标平台和主要依赖项版本。

    2023 年 1 月之前 - Rolling 平台切换
        更新构建集群，以使用 Iron Irwini 的新平台版本和依赖项版本（如有必要）。

    2023 年 4 月 10 日，星期一 - Alpha 阶段及 RMW 冻结
        对 ROS Base [1]_ 软件包进行初步测试和稳定化，并冻结 RMW 提供方软件包的 API 和功能。

    2023 年 4 月 17 日，星期一 - 冻结
        冻结 Rolling Ridley 中 ROS Base [1]_ 软件包的 API 和功能。
        此后只应发布缺陷修复版本。
        新软件包仍可独立发布。

    2023 年 4 月 24 日，星期一 - 分支
        从 Rolling Ridley 创建分支。
        重新开放 ``rosdistro``，接受面向 Rolling 的 ROS Base [1]_ 软件包 PR。
        Iron 开发从 ``ros-rolling-*`` 软件包切换到 ``ros-iron-*`` 软件包。

    2023 年 5 月 1 日，星期一 - Beta 阶段
        提供更新后的 ROS Desktop [2]_ 软件包。
        开始邀请社区进行全面测试。

    2023 年 5 月 15 日，星期一 - 发布候选版本
        构建发布候选软件包。
        提供更新后的 ROS Desktop [2]_ 软件包。

    2023 年 5 月 18 日，星期四 - 发行版冻结
        冻结 rosdistro。
        ``rosdistro`` 仓库中面向 Iron 的 PR 将不再合并（发行公告发布后重新开放）。

    2023 年 5 月 23 日，星期二 - 正式发布
        发布发行公告。
        重新开放 ``rosdistro`` 中面向 Iron 的 PR。

.. [1] ``ros_base`` 变体的说明参见 `REP 2001（ros-base） <https://reps.openrobotics.org/rep-2001/#ros-base>`_。
.. [2] ``desktop`` 变体的说明参见 `REP 2001（desktop-variants） <https://reps.openrobotics.org/rep-2001/#desktop-variants>`_。

开发进度
--------

有关 Iron Irwini 的开发和发行进度，请参阅 `跟踪 GitHub Issue <https://github.com/ros2/ros2/issues/1298>`__。

有关 Iron Irwini 所遵循的整体流程，请参阅 :doc:`发行流程说明页面 <Release-Process>`。
