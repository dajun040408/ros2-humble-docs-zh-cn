.. _jazzy-release:

Jazzy Jalisco（jazzy）
======================

.. toctree::
   :hidden:

   Jazzy-Jalisco-Complete-Changelog

.. contents:: 目录
   :depth: 2
   :local:

Jazzy Jalisco 是 ROS 2 的第十个发行版。本文列出相较 Iron 的重要变更和功能。完整变更请参阅:doc:`完整变更日志 <Jazzy-Jalisco-Complete-Changelog>`。

支持平台
--------

Jazzy Jalisco 根据 `平台支持等级 <../The-ROS2-Project/Platform-Support-Tiers>`_ 支持以下平台：

Tier 1 平台：

* Ubuntu 24.04（Noble）：``amd64`` 和 ``arm64``
* Windows 10（Visual Studio 2019）：``amd64``

Tier 2 平台：

* RHEL 9：``amd64``

Tier 3 平台：

* macOS：``amd64``
* Debian Bookworm：``amd64``

目标平台：

+--------------+-----------------------+----------------------+----------------------+-----------------------+---------+-----------------------+-----------------------------+
| 架构         | Ubuntu Noble（24.04） | Windows 10（VS2019） | RHEL 9               | Ubuntu Jammy（22.04） | macOS   | Debian Bookworm（12） | OpenEmbedded /              |
|              |                       |                      |                      |                       |         |                       | Yocto Project               |
+==============+=======================+======================+======================+=======================+=========+=======================+=============================+
| amd64        | Tier 1 [d][a][s]      | Tier 1 [a][s]        | Tier 2 [d][a][s]     | Tier 3 [s]            | Tier 3  | Tier 3 [s]            | Tier 3 [s]                  |
|              |                       |                      |                      |                       | [s]     |                       |                             |
+--------------+-----------------------+----------------------+----------------------+-----------------------+---------+-----------------------+-----------------------------+
| arm64        | Tier 1 [d][a][s]      |                      |                      |                       |         | Tier 3 [s]            | Tier 3 [s]                  |
+--------------+-----------------------+----------------------+----------------------+-----------------------+---------+-----------------------+-----------------------------+
| arm32        | Tier 3 [s]            |                      |                      |                       |         | Tier 3 [s]            | Tier 3 [s]                  |
+--------------+-----------------------+----------------------+----------------------+-----------------------+---------+-----------------------+-----------------------------+

以下标记表示各个平台可使用的软件交付方式。

\" \[d\] \"：对于提交到 rosdistro 的功能包，将为该平台提供发行版专用软件包（Debian、RPM 等）。

\" \[a\] \"：以每个平台一个二进制归档包的形式提供发行版，其中包含 Jazzy ROS 2 repos 文件[^13]中的所有功能包。

\" \[s\] \"：从源代码编译。

中间件实现支持：

+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+
| 中间件库                 | 中间件提供方            | 支持等级      | 平台                       | 架构                           |
+==========================+=========================+===============+============================+================================+
| rmw_fastrtps_cpp*        | eProsima Fast-DDS       | Tier 1        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+
| rmw_cyclonedds_cpp       | Eclipse Cyclone DDS     | Tier 1        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+
| rmw_connextdds           | RTI Connext             | Tier 1        | Ubuntu、Windows 和 macOS    | 除 arm64 外的所有架构          |
+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+
| rmw_fastrtps_dynamic_cpp | eProsima Fast-DDS       | Tier 2        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+
| rmw_gurumdds_cpp         | GurumNetworks GurumDDS  | Tier 3        | Ubuntu 和 Windows          | 除 arm32 外的所有架构          |
+--------------------------+-------------------------+---------------+----------------------------+--------------------------------+

\" \* \" 表示默认的 RMW 实现。

中间件实现的支持等级取决于平台支持等级。
例如，Tier 2 平台上的 Tier 1 中间件实现只能获得 Tier 2 支持。

最低语言要求：

- C++17
- Python 3.8

依赖项要求：

+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
|             | 必需支持                      | 推荐支持                                                        |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| 软件包      | Ubuntu Noble  | Windows 10**  | RHEL 9 | Ubuntu Jammy | macOS**    | Debian Bookworm | OpenEmbedded**      |
+=============+===============+===============+========+==============+============+=================+=====================+
| CMake       | 3.28.3        | 3.22.0        | 3.20.2 | 3.22.1       | 3.20.0     | 3.25.1          | 3.22.3              |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| EmPY        | 3.3.4         | 3.3.2         | 3.3.4                                                                      |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Gazebo      | Harmonic*     | N/A           | N/A    | Harmonic*    | Harmonic*  | Harmonic*       | N/A                 |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| NumPy       | 1.26.4        | 1.18.4        | 1.20.1 | 1.21.5       | 1.18.4     | 1.24.2          | N/A                 |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Ogre        | 1.12.10                                                                              | N/A                 |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| OpenCV      | 4.6.0         | 3.4.6*        | 4.6.0  | 4.5.4        | 4.2.0      | 4.6.0           | 4.1.0 / 3.2.0***    |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| OpenSSL     | 3.0.13        | 1.1.1l        | 3.0.7  | 1.1.1l       | 1.1.1f     | 3.0.11          | 1.1.1d / 1.1.1b***  |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Python      | 3.12.3        | 3.8.3         | 3.9.16 | 3.10.4       | 3.10.8     | 3.11.2          | 3.8.2 / 3.7.5***    |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Qt          | 5.15.10       | 5.12.12       | 5.15.3 | 5.15.3       | 5.12.3     | 5.15.8          | 5.14.1 / 5.12.5***  |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
|             | **仅限 Linux**                                                                             |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| PCL         | 1.14.0        | N/A           | 1.12.0 | 1.12.1       | N/A        | 1.13.0          | 1.10.0              |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| **RMW DDS 中间件**                                                                                                   |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Cyclone DDS | 0.10.4                                                                                                     |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Fast-DDS    | 2.14.0                                                                                                     |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Connext DDS | 6.0.1                                                              | N/A                                   |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+
| Gurum DDS   | 4.2.0                         | N/A                                                                        |
+-------------+---------------+---------------+--------+--------------+------------+-----------------+---------------------+

\" \* \" 表示该版本并非操作系统官方软件仓库中的上游版本，而是由 OSRF 或社区提供的软件包（在自定义软件仓库中构建和分发）。

\" \*\* \" 表示该依赖项可能发生多次版本变化，因为其软件包管理器会持续更新依赖项，且没有稳定的 API。

\" \*\*\* \" 表示 webOS OSE 提供了不同版本。

本文档仅记录 ROS 发行版首次发布时的依赖版本，之后不会随着依赖项升级而更新。
因此，这些版本号代表最低基准版本。

依赖项使用的软件包管理器：

- Ubuntu、Debian：apt、pip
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

请参阅`Jazzy 安装说明 <../../jazzy/Installation.html>`_。

ROS 2 与 Gazebo 集成方式的变化
------------------------------

从 Jazzy Jalisco 开始，我们将简化 ROS 2 与 `Gazebo <https://gazebosim.org>`__ 的集成方式。
每个 ROS 2 发行版都会有一个与之配套、推荐使用且受支持的 Gazebo 发行版。
对于 Jazzy Jalisco，推荐使用的 Gazebo 发行版为 Harmonic。

为了让 ROS 2 功能包更容易使用 Gazebo 功能包，现在新增了一组 `gz_*_vendor` 功能包：

* gz_common_vendor：https://github.com/gazebo-release/gz_common_vendor
* gz_cmake_vendor：https://github.com/gazebo-release/gz_cmake_vendor
* gz_math_vendor：https://github.com/gazebo-release/gz_math_vendor
* gz_transport_vendor：https://github.com/gazebo-release/gz_transport_vendor
* gz_sensor_vendor：https://github.com/gazebo-release/gz_sensor_vendor
* gz_sim_vendor：https://github.com/gazebo-release/gz_sim_vendor
* gz_tools_vendor：https://github.com/gazebo-release/gz_tools_vendor
* gz_utils_vendor：https://github.com/gazebo-release/gz_utils_vendor
* sdformat_vendor：https://github.com/gazebo-release/sdformat_vendor

ROS 2 功能包可以通过在 `package.xml` 中添加依赖来使用这些功能包，例如：

.. code-block::

   <depend>gz_math_vendor</depend>

然后在 `CMakeLists.txt` 中使用，例如：

.. code-block::

   find_package(gz_math_vendor REQUIRED)
   find_package(gz-math)

   add_executable(my_executable src/exe.cpp)
   target_link_libraries(my_executable gz-math::core)

.. note::

   Jazzy Jalisco 仍然可以使用其他版本的 Gazebo。
   但这些版本不会像推荐版本那样经过充分测试，也不会与 ROS 2 进行同等程度的集成。
   更多信息请参阅 https://gazebosim.org/docs/harmonic/ros_installation。

本次 ROS 2 发行版的新功能
--------------------------

`common_interfaces`
^^^^^^^^^^^^^^^^^^^^

新增 VelocityStamped 消息
"""""""""""""""""""""""""

新增一种消息，包含定义速度及其变换所需的全部字段。

更多详情请参阅 https://github.com/ros2/common_interfaces/pull/240。

Marker.msg 新增 ARROW_STRIP 类型
""""""""""""""""""""""""""""""""

在 Marker.msg 中新增 Marker 类型 `ARROW_STRIP`。

更多详情请参阅 https://github.com/ros2/common_interfaces/pull/242。

`image_transport`
^^^^^^^^^^^^^^^^^

支持惰性订阅者
""""""""""""""

更多详情请参阅 https://github.com/ros-perception/image_common/issues/272。

开放设置回调组的选项
"""""""""""""""""""

更多详情请参阅 https://github.com/ros-perception/image_common/issues/274。

启用允许列表
""""""""""""

新增参数，允许用户在运行时有选择地禁用 `image_transport` 插件。

更多详情请参阅 https://github.com/ros-perception/image_common/issues/264。

使用自定义 QoS 发布和订阅
"""""""""""""""""""""""""

允许用户在创建 `image_transport` 发布者和订阅者时传入自定义服务质量（QoS）配置。

更多详情请参阅 https://github.com/ros-perception/image_common/issues/288。

为 Republish 新增 rclcpp 组件
"""""""""""""""""""""""""""""

用户现在可以将 `image_transport` republisher 节点作为 rclcpp_component 启动。

更多详情请参阅 https://github.com/ros-perception/image_common/issues/275。

`message_filters`
^^^^^^^^^^^^^^^^^

支持 TypeAdapter
""""""""""""""""

允许用户在 message_filters 中使用类型适配（Type Adaptation）。

更多信息请参阅 https://github.com/ros2/message_filters/pull/96。

`rcl`
^^^^^

新增获取类型描述的服务
"""""""""""""""""""""

实现 `~/get_type_description` 服务，允许外部用户获取节点所提供的每种类型的描述信息。
根据 `REP 2016 <https://github.com/ros-infrastructure/rep/pull/381>`__，每个节点都会提供该服务。

更多详情请参阅 https://github.com/ros2/rcl/pull/1052。

`rclcpp`
^^^^^^^^

新增服务类型支持辅助函数
"""""""""""""""""""""""

新增服务类型支持辅助函数 `rclcpp::get_service_typesupport_handle`，用于提取服务的类型支持句柄。

更多详情请参阅 https://github.com/ros2/rclcpp/pull/2209。

`rclpy`
^^^^^^^

ParameterEventHandler
"""""""""""""""""""""

新增 `ParameterEventHandler` 类，允许通过参数事件监视参数变化并作出响应。

更多详情请参阅 https://github.com/ros2/rclpy/pull/1135。

`ros2cli`
^^^^^^^^^

新增 `--log-file-name` 命令行参数
"""""""""""""""""""""""""""""""""

现在可以使用 `--log-file-name` 命令行参数指定日志文件名前缀。

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --log-file-name filename

更多信息请参阅 https://github.com/ros2/ros2cli/issues/856。

在订阅选项中新增 QoS
"""""""""""""""""""

`TopicStatisticsOptions` 新增用户可设置的 QoS 参数，允许统计功能使用与订阅本身不同的 QoS 配置。

更多详情请参阅 https://github.com/ros2/rclcpp/pull/2323。

新增客户端和服务数量统计
""""""""""""""""""""""

现在可以获取某个服务创建的客户端数量。

`ros2action`
^^^^^^^^^^^^

支持 `type` 子命令
"""""""""""""""""

现在可以使用 `type` 子命令检查 action 类型。

.. code-block:: console

   $ ros2 action type /fibonacci
   action_tutorials_interfaces/action/Fibonacci

更多信息请参阅 https://github.com/ros2/ros2cli/pull/894。

`rosbag2`
^^^^^^^^^

服务录制和回放
""""""""""""""

现在可以通过 `ros2bag` 命令行接口录制和回放服务数据。

该功能基于 Iron Irwini 已提供的 `服务内省 <https://github.com/ros2/ros2/issues/1285>`__。
`服务录制和显示 <https://github.com/ros2/rosbag2/pull/1480>`__ 增加了将服务数据录制到 bag 文件中的能力。
`服务回放 <https://github.com/ros2/rosbag2/pull/1481>`__ 则可以从 bag 文件中回放这些服务数据。

录制所有服务数据：

.. code-block:: console

   $ ros2 bag record --all-services

录制所有服务和所有话题数据：

.. code-block:: console

   $ ros2 bag record --all

从 bag 文件中回放服务数据：

.. code-block:: console

   $ ros2 bag play --publish-service-requests bag_path

更多信息请参阅 `设计文档 <https://github.com/ros2/rosbag2/blob/rolling/docs/design/rosbag2_record_replay_service.md>`__。

新增过滤模式
""""""""""""

现在可以根据话题类型进行过滤。

.. code-block:: console

   $ ros2 bag record --topic_types sensor_msgs/msg/Image sensor_msgs/msg/CameraInfo

.. code-block:: console

   $ ros2 bag record --topic_types sensor_msgs/msg/Image

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1577 和 https://github.com/ros2/rosbag2/pull/1582。

Player 和 Recorder 现在作为 rclcpp 组件公开
"""""""""""""""""""""""""""""""""""""""""""

这使得录制或回放数据时，在使用进程内通信的情况下可以实现“零拷贝”。
处理高带宽数据流时，这可以显著降低录制或回放过程中的 CPU 负载，并有助于避免传输层的数据丢失。
此外，还可以为可组合节点 `rosbag2_transport::Player` 和 `rosbag2_transport::Recorder` 使用 YAML 配置文件。

更多详情请参阅 `rosbag2 组合使用说明 <https://github.com/ros2/rosbag2/tree/jazzy?tab=readme-ov-file#using-with-composition>`__。

新增禁用录制器键盘控制的选项
"""""""""""""""""""""""""""

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1607。

录制时使用 message_info 中间件发送和接收时间戳
"""""""""""""""""""""""""""""""""""""""""""""

在可用的情况下，`rosbag2` 现在会使用中间件提供的发送时间戳和接收时间戳。
这些时间戳更能准确地反映数据实际发送和接收的时间。
请注意，目前只有 MCAP 文件（默认格式）支持将这些时间戳保存到 bag 中。

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1531。

录制选项新增压缩线程优先级
""""""""""""""""""""""""

现在可以指定执行压缩操作的线程优先级。

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1457。

新增按时间拆分已有 ros2 bag 的能力
""""""""""""""""""""""""""""""""""

在 `StorageOptions` 中新增 `start_time_ns` 和 `end_time_ns`，以便在执行 `ros2 bag convert` 时排除不在 `[start_time;end_time]` 范围内的消息。

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1455。

直接在 bag 文件中存储序列化元数据
"""""""""""""""""""""""""""""""""

`rosbag2` 一直将元数据存储在与 bag 文件关联的 `metadata.yaml` 文件中。
现在，元数据也会存储在每个 bag 文件内部：打开文件时写入一次，写入的 bag 文件关闭时再写入一次。
这样 bag 文件就可以自包含，在 rosbag2 player 或第三方应用程序中使用时，不再依赖 `metadata.yaml` 文件。
如果需要，仍可以使用 `ros2 bag reindex` 恢复 `metadata.yaml` 文件。

在元数据中存储 ROS_DISTRO 名称
"""""""""""""""""""""""""""""""

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1241。

Python 绑定新增内省 QoS 方法
"""""""""""""""""""""""""""

现在可以通过 Python 绑定检查 QoS 设置。

更多详情请参阅 https://github.com/ros2/rosbag2/pull/1648。

`rosidl`
^^^^^^^^

新增支持 key 注解的接口
"""""""""""""""""""""

`key` 注解用于指示某个数据成员属于键字段。
一个类型可以有零个或多个键字段，并且该注解可以应用于多种类型的结构体字段。

更多详情请参阅 https://github.com/ros2/rosidl/pull/796 和 https://github.com/ros2/rosidl_typesupport_fastrtps/pull/116。

`rviz2`
^^^^^^^

TF 显示新增正则表达式过滤字段
""""""""""""""""""""""""""""

当 `/tf` 中存在大量 frame 时，可能很难在 RViz 中正确显示它们，尤其是多个 frame 相互重叠时。
通常的解决方法是在 TF 显示的 Frames 字段中启用或禁用所需的 frame。
现在可以使用正则表达式过滤 frame。

更多详情请参阅 https://github.com/ros2/rviz/pull/1032。

在话题状态中附加测得的订阅频率
"""""""""""""""""""""""""""""

现在可以在话题状态组件中查看 Hz。

更多详情请参阅 https://github.com/ros2/rviz/issues/1113。

重置功能
""""""""

现在可以通过新增服务或使用键盘快捷键 `R` 重置 Time。

更多详情请参阅 https://github.com/ros2/rviz/issues/1109 和 https://github.com/ros2/rviz/issues/1088。

新增对 point_cloud_transport 的支持
"""""""""""""""""""""""""""""""""""

现在可以使用 `point_cloud_transport` 功能包订阅点云。

更多详情请参阅 https://github.com/ros2/rviz/pull/1008。

与 ROS 版 RViz 的功能保持一致
"""""""""""""""""""""""""""""

现在可以使用 ROS 1 版本中已有的相同插件：

* DepthCloud
* AccelStamped
* TwistStamped
* WrenchStamped
* Effort

Camera info 显示
"""""""""""""""

现在可以在 3D 场景中可视化 CameraInfo 消息。

更多详情请参阅 https://github.com/ros2/rviz/pull/1166。

`rcpputils`
^^^^^^^^^^^

新增 tl_expected
"""""""""""""""

`std::expected <https://en.cppreference.com/w/cpp/utility/expected>`__ 是 C++23 特性，ROS 2 目前尚未支持 C++23。
不过，可以通过回移植实现，在 rcpputils 中使用 `tl::expected`。

更多详情请参阅 https://github.com/ros2/rcpputils/pull/185。

`rcutils`
^^^^^^^^^

在日志格式中添加易读日期
"""""""""""""""""""""""

现在，在使用控制台日志时，可以通过 `RCUTILS_CONSOLE_OUTPUT_FORMAT` 环境变量中的 `{date_time_with_ms}` 标记，以人类可读的格式输出日期。

更多详情请参阅 https://github.com/ros2/rcutils/pull/441。

