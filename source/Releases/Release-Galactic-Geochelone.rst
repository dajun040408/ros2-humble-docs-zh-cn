.. _galactic-release:

Galactic Geochelone（``galactic``）
==================================

.. toctree::
   :hidden:

   Galactic-Geochelone-Complete-Changelog

.. contents:: Table of Contents
   :depth: 2
   :local:

*Galactic Geochelone* 是 ROS 2 的第七个发行版。
以下内容概述了 Galactic Geochelone 相较上一发行版的重要变更和新功能。
如需查看自 Foxy 以来的全部变更，请参阅`完整变更日志 <Galactic-Geochelone-Complete-Changelog>`。

支持的平台
-------------------

根据`平台支持等级 <../The-ROS2-Project/Platform-Support-Tiers>`，Galactic Geochelone 支持以下平台：

Tier 1 平台：

* Ubuntu 20.04（Focal）：``amd64`` 和 ``arm64``
* Windows 10（Visual Studio 2019）：``amd64``

Tier 2 平台：

* RHEL 8：``amd64``

Tier 3 平台：

* Ubuntu 20.04（Focal）：``arm32``
* Debian Bullseye（11）：``amd64``、``arm64`` 和 ``arm32``
* OpenEmbedded Thud（2.6）/ webOS OSE：``arm32`` 和 ``arm64``
* macOS 10.14（Mojave）：``amd64``

目标平台：

+--------------+------------------+--------------+------------------+-----------+-----------------+-----------------+
| Architecture | Ubuntu Focal     | Windows 10   | RHEL 8           | macOS     | Debian Bullseye | OpenEmbedded /  |
|              | (20.04)          | (VS2019)     |                  |           | (11)            | webOS OSE       |
+==============+==================+==============+==================+===========+=================+=================+
| amd64        | Tier 1 [d][a][s] | Tier 1 [a][s]| Tier 2 [d][a][s] | Tier 3 [s]| Tier 3 [s]      |                 |
+--------------+------------------+--------------+------------------+-----------+-----------------+-----------------+
| arm64        | Tier 1 [d][a][s] |              |                  |           | Tier 3 [s]      | Tier 3 [s]      |
+--------------+------------------+--------------+------------------+-----------+-----------------+-----------------+
| arm32        | Tier 3 [s]       |              |                  |           | Tier 3 [s]      | Tier 3 [s]      |
+--------------+------------------+--------------+------------------+-----------+-----------------+-----------------+


以下标记表示各平台可用的软件交付方式：


\" \[d\] \" 表示该平台会为提交到 rosdistro 的软件包提供特定发行版格式的软件包（Debian、RPM 等）。


\" \[a\] \" 表示该平台会提供单个二进制归档文件，其中包含 Galactic ROS 2 repos 文件[^10]中的全部软件包。


\" \[s\] \" 表示需要从源码编译。

中间件实现支持情况：

+--------------------------+-------------------------+---------------+----------------------------+------------------------------+
| Middleware Library       | Middleware Provider     | Support Level | Platforms                  | Architectures                |
+==========================+=========================+===============+============================+==============================+
| rmw_cyclonedds_cpp*      | Eclipse Cyclone DDS     | Tier 1        | All Platforms              | All Architectures            |
+--------------------------+-------------------------+---------------+----------------------------+------------------------------+
| rmw_fastrtps_cpp         | eProsima Fast-DDS       | Tier 1        | All Platforms              | All Architectures            |
+--------------------------+-------------------------+---------------+----------------------------+------------------------------+
| rmw_connextdds           | RTI Connext             | Tier 1        | Ubuntu, Windows, and macOS | All Architectures except     |
|                          |                         |               |                            | arm64                        |
+--------------------------+-------------------------+---------------+----------------------------+------------------------------+
| rmw_fastrtps_dynamic_cpp | eProsima Fast-DDS       | Tier 2        | All Platforms              | All Architectures            |
+--------------------------+-------------------------+---------------+----------------------------+------------------------------+
| rmw_gurumdds_cpp         | GurumNetworks GurumDDS  | Tier 3        | Ubuntu and Windows         | All Architectures except     |
|                          |                         |               |                            | arm32                        |
+--------------------------+-------------------------+---------------+----------------------------+------------------------------+

\" \* \" 表示默认 RMW 实现。

中间件实现的支持等级取决于平台本身的支持等级。
例如，在 Tier 2 平台上使用 Tier 1 中间件实现时，
该组合只能获得 Tier 2 级别的支持。

最低语言版本要求：

- C++17
- Python 3.6

依赖项版本要求：

+------------+----------------------------+--------------------------------------------------------------------------------+
|            | Required Support           | Recommended Support                                                            |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Package    | Ubuntu Focal| Windows 10** | RHEL 8   | macOS**  | Debian Bullseye | OpenEmbedded**                         |
+============+=============+==============+==========+==========+=================+========================================+
| CMake      | 3.16.3      | 3.19.1       | 3.18.2   | 3.14.4   | 3.18.4          | 3.16.1 / 3.12.2****                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| EmPY       | 3.3.2                                                                                                       |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Gazebo     | 11.0.0*     | N/A          | N/A      | 11.0.0   | 11.0.0*         | N/A                                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Ignition   | Edifice*    | N/A          | N/A      | Edifice* | Edifice*        | N/A                                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Ogre       | 1.10*                                                              | N/A                                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| OpenCV     | 4.2.0       | 3.4.6*       | 3.4.6    | 4.2.0    | 4.5.1           | 4.1.0 / 3.2.0****                      |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| OpenSSL    | 1.1.1d      | 1.1.1i       | 1.1.1g   | 1.1.1f   | 1.1.1i          | 1.1.1d / 1.1.1b****                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Python     | 3.8.0       | 3.8.3        | 3.6.8    | 3.8.2    | 3.9.1           | 3.8.2 / 3.7.5****                      |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Qt         | 5.12.5      | 5.12.10      | 5.12.5   | 5.12.3   | 5.15.2          | 5.14.1 / 5.12.5****                    |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
|                                         | **Linux only**                                                                 |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| PCL        | 1.10.0      | N/A          | 1.11.1   | N/A      | 1.11.1          | 1.10.0                                 |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| **RMW DDS Middleware Providers**                                                                                         |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Cyclone DDS| 0.8.x (Réplique)                                                                                            |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Fast-DDS   | 2.3.x                                                                                                       |
+------------+-------------+--------------+----------+----------+-----------------+----------------------------------------+
| Connext DDS| 5.3.1                      | N/A      | 5.3.1    | N/A                                                      |
+------------+----------------------------+----------+----------+----------------------------------------------------------+
| Gurum DDS  | 2.7.x                      | N/A                                                                            |
+------------+----------------------------+--------------------------------------------------------------------------------+

\" \* \" means that this is not the upstream version (available on the
official Operating System repositories) but a package distributed by
OSRF 或社区通过自定义软件仓库构建和分发的软件包。


\" \*\* \" Rolling distributions will see multiple version changes of
these dependencies during their lifetime. The versions shown for
OpenEmbedded 中的版本由 3.1 Dunfell 发行系列提供；
versions provided by the other supported release series are listed here:
<https://github.com/ros/meta-ros/wiki/Package-Version-Differences> .
请注意，ROS 发行版支持的 OpenEmbedded 发行系列
support will change during its support time frame, as per the
此处展示 OpenEmbedded 支持政策：
<https://github.com/ros/meta-ros/wiki/Policies#openembedded-release-series-support>
. However, it will always be supported by least one stable OpenEmbedded
即对应发行系列。

\" \*\*\*\* \" 表示 webOS OSE 提供了不同版本。

本文档仅记录 ROS 发行版首次发布时的依赖版本，后续不会随着依赖项升级而更新。

因此，这些版本可视为最低版本基线。

依赖项使用的软件包管理器：

- Ubuntu, Debian: apt
- Windows：Chocolatey、pip
- macOS：Homebrew、pip
- RHEL：dnf
- OpenEmbedded：opkg

构建系统支持：

- ament_cmake
- cmake
- setuptools

安装
------------

`安装 Galactic Geochelone <../../galactic/Installation.html>`__

本次 ROS 2 发行版的新功能
----------------------------------

能够为不同 Logger 指定日志级别
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以在命令行中为不同 Logger 指定不同的日志级别：

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --log-level WARN --log-level talker:=DEBUG

上述命令将全局日志级别设置为 WARN，但将 talker 节点消息的日志级别设置为 DEBUG。
``--log-level`` 命令行选项可以重复传入多次，以便为每个 Logger 设置不同的日志级别。

能够通过环境变量配置日志目录
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以通过两个环境变量配置日志目录：``ROS_LOG_DIR`` 和 ``ROS_HOME``。
规则如下：

* 如果 ``ROS_LOG_DIR`` 已设置且非空，则使用 ``$ROS_LOG_DIR``。
* 否则使用 ``$ROS_HOME/log``；如果 ``ROS_HOME`` 未设置或为空，则将其视为 ``~/.ros``。

因此，默认目录保持不变：``~/.ros/log``。

相关 PR：`ros2/rcl_logging#53 <https://github.com/ros2/rcl_logging/pull/53>`_ 和 `ros2/launch#460 <https://github.com/ros2/launch/pull/460>`_。

例如：

.. code-block:: bash

  ROS_LOG_DIR=/tmp/foo ros2 run demo_nodes_cpp talker

这会将所有日志保存到 ``/tmp/foo``。

.. code-block:: bash

  ROS_HOME=/path/to/home ros2 run demo_nodes_cpp talker

这会将所有日志保存到 ``/path/to/home/log``。

能够在 CMake 之外调用 ``rosidl`` 流程
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以方便地在 CMake 之外调用 ``rosidl`` 接口生成流程。
可以通过统一的命令行接口调用源代码生成器和接口定义转换器。

例如，假设某个 ``demo`` 软件包中定义了如下 ``Demo`` 消息：

.. code-block:: console

  $ mkdir -p demo/msg
  $ cd demo
  $ cat << EOF > msg/Demo.msg
  std_msgs/Header header
  geometry_msgs/Twist twist
  geometry_msgs/Accel accel
  EOF

it is easy to generate C, C++, and Python support source code:

.. code-block:: console

  $ rosidl generate -o gen -t c -t cpp -t py -I$(ros2 pkg prefix --share std_msgs)/.. \
    -I$(ros2 pkg prefix --share geometry_msgs)/.. demo msg/Demo.msg

生成的源代码将放入 ``gen`` 目录。

也可以将消息定义转换为其他格式，供第三方代码生成工具使用：

.. code-block:: console

  $ rosidl translate -o gen --to idl -I$(ros2 pkg prefix --share std_msgs)/.. \
    -I$(ros2 pkg prefix --share geometry_msgs)/.. demo msg/Demo.msg

转换后的消息定义将放入 ``gen`` 目录。

请注意，这些工具只负责生成源代码，不负责构建；构建工作仍由调用方完成。
这是让 ``rosidl`` 接口生成流程支持 CMake 以外构建系统的第一步。
更多背景和后续计划请参阅`设计文档 <https://github.com/ros2/design/pull/310>`_。

在启动时从外部配置 QoS
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以在节点启动时从外部配置其 QoS 设置。
QoS 设置**不能**在运行时修改，只能在启动时配置。
节点作者必须显式选择启用启动时修改 QoS 设置的功能。
如果节点启用了该功能，就可以在节点首次启动时通过 ROS 参数设置 QoS。

`此处提供了 C++ 和 Python 示例。 <https://github.com/ros2/demos/tree/a66f0e894841a5d751bce6ded4983acb780448cf/quality_of_service_demo#qos-overrides>`_

更多信息请参阅`设计文档 <http://design.ros2.org/articles/qos_configurability.html>`_。

注意，使用已注册回调处理参数变更的用户代码，应避免拒绝未知参数的更新。
在 Galactic 之前，这被认为是不良实践；但启用外部 QoS 配置后，这种做法会导致程序直接失败。

相关 PR：`ros2/rclcpp#1408 <https://github.com/ros2/rclcpp/pull/1408>`_ 和 `ros2/rclpy#635 <https://github.com/ros2/rclpy/pull/635>`_。

提供 Python point_cloud2 工具
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

多个用于在 Python 中处理 `PointCloud2 消息 <https://github.com/ros2/common_interfaces/blob/galactic/sensor_msgs/msg/PointCloud2.msg>`__ 的工具已`移植到 ROS 2 <https://github.com/ros2/common_interfaces/pull/128>`__。
这些工具允许从 PointCloud2 消息中获取点列表（``read_points`` 和 ``read_points_list``），也可以根据点列表创建 PointCloud2 消息（``create_cloud`` 和 ``create_cloud_xyz32``）。

以下示例展示如何创建 PointCloud2 消息，再将其读取出来：

.. code-block:: python

  import sensor_msgs_py.point_cloud2
  from std_msgs.msg import Header

  pointlist = [[0.0, 0.1, 0.2]]

  pointcloud = sensor_msgs_py.point_cloud2.create_cloud_xyz32(Header(frame_id='frame'), pointlist)

  for point in sensor_msgs_py.point_cloud2.read_points(pointcloud):
      print(point)

RViz2 时间面板
^^^^^^^^^^^^^^^^

RViz2 时间面板已`移植到 RViz2 <https://github.com/ros2/rviz/pull/599>`__，可显示当前系统时间和 ROS 时间，以及已流逝的系统时间和 ROS 时间。
要启用时间面板，请单击 Panels → Add New Panel，然后选择“Time”。
随后会出现如下所示的面板：

.. image:: rviz2-time-panel-2021-05-17.png

ros2 topic echo can print serialized data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

排查中间件问题时，查看 RMW 正在发送的原始序列化数据会很有帮助。
``ros2 topic echo`` 新增了 `--raw 命令行选项 <https://github.com/ros2/ros2cli/pull/470>`__，用于显示这些数据。
运行以下命令即可查看实际效果。

终端 1：

.. code-block:: console

  $ ros2 topic pub /chatter std_msgs/msg/String "data: 'hello'"

终端 2：

.. code-block:: console

  $ ros2 topic echo --raw /chatter
  b'\x00\x01\x00\x00\x06\x00\x00\x00hello\x00\x00\x00'
  ---

获取消息的 YAML 表示形式
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以在 C++ 中使用 `to_yaml <https://github.com/ros2/rosidl/issues/523>`__ 函数获取所有消息的 YAML 表示形式。
以下代码示例会打印消息的 YAML 表示形式：

.. code-block:: c++

  #include <cstdio>

  #include <std_msgs/msg/string.hpp>

  int main()
  {
    std_msgs::msg::String msg;
    msg.data = "hello world";
    printf("%s", rosidl_generator_traits::to_yaml(msg).c_str());
    return 0;
  }

能够通过 ros2 命令在运行时加载参数文件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ROS 2 长期以来都支持在启动时指定参数值（通过命令行参数或 YAML 文件），也支持将当前参数导出到文件（通过 ``ros2 param dump``）。
Galactic 新增了通过 ``ros2 param load`` 命令，从 YAML 文件中`在运行时加载参数值 <https://github.com/ros2/ros2cli/pull/590>`__ 的能力。
例如：

终端 1：

.. code-block:: console

  $ ros2 run demo_nodes_cpp parameter_blackboard

终端 2：

.. code-block:: console

  $ ros2 param set /parameter_blackboard foo bar  # sets 'foo' parameter to value 'bar'
  $ ros2 param dump /parameter_blackboard  # dumps current value of parameters to ./parameter_blackboard.yaml
  $ ros2 param set /parameter_blackboard foo different  # sets 'foo' parameter to value 'different'
  $ ros2 param load /parameter_blackboard ./parameter_blackboard.yaml  # reloads previous state of parameters, 'foo' is back to 'bar'

检查 QoS 不兼容的工具
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

基于新增的 QoS 兼容性检查 API，``ros2doctor`` 和 ``rqt_graph`` 现在可以检测并报告发布者与订阅者之间的 QoS 不兼容问题。

假设发布者和订阅者使用了`不兼容的 QoS 设置 <../../Concepts/Intermediate/About-Quality-of-Service-Settings>`：

终端 1：

.. code-block:: console

  $ ros2 run demo_nodes_py talker_qos -n 1000  # i.e. best_effort publisher

终端 2：

.. code-block:: console

  $ ros2 run demo_nodes_py listener_qos --reliable -n 1000  # i.e. reliable subscription

``ros2doctor`` 会报告：

.. code-block:: console

  $ ros2 doctor --report
  ~ ...
     QOS COMPATIBILITY LIST
  topic [type]            : /chatter [std_msgs/msg/String]
  publisher node          : talker_qos
  subscriber node         : listener_qos
  compatibility status    : ERROR: Best effort publisher and reliable subscription;
  ~ ...

while ``rqt_graph`` shows:

.. image:: images/rqt_graph-qos-incompatibility-2021-05-17.png

相关 PR：`ros2/ros2cli#621 <https://github.com/ros2/ros2cli/pull/621>`_、`ros-visualization/rqt_graph#61 <https://github.com/ros-visualization/rqt_graph/pull/61>`_

在参数文件中使用 launch 替换表达式
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

与 ROS 1 ``roslaunch`` 中的 ``rosparam`` 标签类似，``launch_ros`` 现在可以在参数文件中计算替换表达式。

例如，假设有如下 ``parameter_file_with_substitutions.yaml`` 文件：

.. code-block:: yaml

  /**:
    ros__parameters:
      launch_date: $(command date)

将 ``allow_substs`` 设置为 ``True``，即可在 ``Node`` 启动时计算替换表达式：

.. code-block:: python

  import launch
  import launch_ros.parameter_descriptions
  import launch_ros.actions

  def generate_launch_description():
      return launch.LaunchDescription([
          launch_ros.actions.Node(
              package='demo_nodes_cpp',
              executable='parameter_blackboard',
              parameters=[
                  launch_ros.parameter_descriptions.ParameterFile(
                      param_file='parameter_file_with_substitutions.yaml',
                      allow_substs=True)
              ]
          )
      ])

XML launch 文件也支持此功能。

.. code-block:: xml

  <launch>
    <node pkg="demo_nodes_cpp" exec="parameter_blackboard">
      <param from="parameter_file_with_substitutions.yaml" allow_substs="true"/>
    </node>
  </launch>

相关 PR：`ros2/launch_ros#168 <https://github.com/ros2/launch_ros/pull/168>`_

支持唯一网络流
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

应用程序现在可以要求基于 UDP/TCP 和 IP 的 RMW 实现，为发布者和订阅者提供唯一的*网络流*（即唯一的 `Differentiated Services Code Point <https://tools.ietf.org/html/rfc2474>`_、唯一的 `IPv6 Flow Label <https://tools.ietf.org/html/rfc6437>`_，和/或 IP 数据包头中的唯一端口）。这使得在支持该功能的网络架构（例如 5G 网络）中，可以为这些 IP 流指定 QoS。

如需查看实际效果，可以运行以下 C++ 示例（位于 `ros2/examples <https://github.com/ros2/examples>`__ 仓库中）：

终端 1：

.. code-block:: console

  $ ros2 run examples_rclcpp_minimal_publisher publisher_member_function_with_unique_network_flow_endpoints


终端 2：

.. code-block:: console

  $ ros2 run examples_rclcpp_minimal_subscriber subscriber_member_function_with_unique_network_flow_endpoints


更多信息请参阅`唯一网络流设计文档 <https://github.com/ros2/design/pull/304>`_。

Rosbag2 新功能
^^^^^^^^^^^^^^^^^^^^

按时间拆分录制文件
"""""""""""""""""""""""

在 Foxy 中，录制过程中只能按照 bag 文件大小进行拆分；现在也可以按照经过的时间进行拆分。
以下命令会将 bag 文件拆分为每段 100 秒。

.. code-block:: console

  $ ros2 bag record --all --max-bag-duration 100

ros2 bag list
"""""""""""""

This new command lists installed plugins of various types that rosbag2 uses.

.. code-block:: console

  $ ros2 bag list storage
  rosbag2_v2
  sqlite3

  $ ros2 bag list converter
  rosbag_v2_converter


压缩实现采用插件机制
""""""""""""""""""""""""""""""""""""""

在 Foxy 中，rosbag2 的压缩功能被硬编码为使用 Zstd 库实现。
现在已重新设计该架构，将压缩实现改为插件，因此无需修改 rosbag2 核心代码即可替换压缩实现。
``ros-galactic-rosbag2`` 默认附带的插件仍然是 Zstd 插件；但现在可以发布和使用更多压缩插件，也可以通过选择性安装软件包，在安装时排除 Zstd。


按消息压缩
""""""""""""""""""""

在 Foxy 中，rosbag 文件拆分时可以自动压缩每个文件（按文件压缩）；现在还可以指定按消息压缩。

.. code-block:: console

  $ ros2 bag record --all --compression-format zstd --compression-mode message


Rosbag2 Python API
"""""""""""""""""""""

Galactic 新增了提供 Python API 的软件包 ``rosbag2_py``。
该软件包通过 ``pybind11`` 为 C++ API 提供绑定。
在 Galactic 初始发行版中，该 API 尚未暴露 ``rosbag2_cpp`` API 的全部功能；不过，``ros2 bag`` 命令行工具完全通过它连接，因此已经可以使用相当多的功能。


performance testing package and performance improvements
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

自 Foxy 发行版以来，rosbag2 开展了一项全面的性能分析工作。
完整的初始报告见 https://github.com/ros2/rosbag2/blob/galactic/rosbag2_performance/rosbag2_performance_benchmarking/docs/rosbag2_performance_improvements.pdf。
软件包 ``rosbag2_performance_benchmarking`` 提供了性能分析工具，尤其用于分析录制性能，帮助维护和提升 rosbag2 的性能。

根据该报告，项目开展了多项关键工作，使 rosbag2 的性能提升到更适合实际机器人工作流的水平。
举一个关键指标：在 200 Mbps 的高带宽压力测试中，Foxy 版本最多丢失 70% 的消息，而 Galactic 版本的消息保留率接近 100%。
更多详情请参阅上述报告。

用于选择话题的 ``--regex`` 和 ``--exclude`` 选项
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""

新增的录制选项 ``--regex`` 和 ``--exclude`` 可以精细控制录入 bag 的话题，而无需显式列出所有话题。
这些选项可以单独使用，也可以组合使用，还可以与 ``--all`` 一起使用。

以下命令只会录制名称中包含“scan”的话题。

.. code-block:: console

  $ ros2 bag record --regex "*scan*"

以下命令会录制除 ``/my_namespace/`` 中话题以外的所有话题。

.. code-block:: console

  $ ros2 bag record --all --exclude "/my_namespace/*"


``ros2 bag reindex``
""""""""""""""""""""

ROS 2 bag 由一个目录表示，而不是单个文件。
该目录包含一个 ``metadata.yaml`` 文件以及一个或多个 bag 文件。
如果 ``metadata.yaml`` 文件丢失或缺失，``ros2 bag reindex $bag_dir`` 会尝试读取目录中的所有 bag 文件并重建该文件。

回放时间控制
"""""""""""""""""""""

rosbag2 回放新增了暂停和恢复、修改播放速率以及播放下一条消息等控制功能。
在 Galactic 发行版中，这些控制功能仅通过 rosbag2 播放器节点上的服务提供。
目前正在开发将这些功能集成到 ``ros2 bag play`` 键盘控制中的支持。在此之前，用户可以轻松编写带按钮或键盘控制的应用程序来调用这些服务。

在一个终端中：

.. code-block:: console

  $ ros2 bag play my_bag

在另一个终端中：

.. code-block:: console

  $ ros2 service list -t
  /rosbag2_player/get_rate [rosbag2_interfaces/srv/GetRate]
  /rosbag2_player/is_paused [rosbag2_interfaces/srv/IsPaused]
  /rosbag2_player/pause [rosbag2_interfaces/srv/Pause]
  /rosbag2_player/play_next [rosbag2_interfaces/srv/PlayNext]
  /rosbag2_player/resume [rosbag2_interfaces/srv/Resume]
  /rosbag2_player/set_rate [rosbag2_interfaces/srv/SetRate]
  /rosbag2_player/toggle_paused [rosbag2_interfaces/srv/TogglePaused]

  $ ros2 service call /rosbag2_player/is_paused rosbag2_interfaces/IsPaused

暂停回放：

.. code-block:: console

  $ ros2 service call /rosbag2_player/pause rosbag2_interfaces/Pause

恢复回放：

.. code-block:: console

  $ ros2 service call /rosbag2_player/resume rosbag2_interfaces/Resume

切换回放的暂停状态：
如果正在播放，则暂停。
如果处于暂停状态，则恢复播放。

.. code-block:: console

  $ ros2 service call /rosbag2_player/toggle_paused rosbag2_interfaces/TogglePaused

获取当前播放速率：

.. code-block:: console

  $ ros2 service call /rosbag2_player/get_rate

设置当前播放速率（必须大于 0）：

.. code-block:: console

  $ ros2 service call /rosbag2_player/set_rate rosbag2_interfaces/SetRate "rate: 0.1"

播放下一条消息（仅在暂停状态下有效）：

.. code-block:: console

  $ ros2 service call /rosbag2_player/play_next rosbag2_interfaces/PlayNext


回放时发布 /clock
"""""""""""""""""""""""""

rosbag2 还可以在回放期间向 ``/clock`` 话题发布消息，从而控制“仿真时间”。
以下命令会按固定间隔发布 clock 消息。

以默认的 40 Hz 频率发布：

.. code-block:: console

  $ ros2 bag play my_bag --clock


以指定频率发布，例如 100 Hz：

.. code-block:: console

  $ ros2 bag play my_bag --clock 100

自 Foxy 发行版以来的变更
------------------------------

默认 RMW 更改为 Eclipse Cyclone DDS
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在 Galactic 开发过程中，ROS 2 技术指导委员会通过`投票 <https://discourse.ros.org/t/ros-2-galactic-default-middleware-announced/18064>`__，决定将默认 ROS 中间件（RMW）更改为 `Eclipse Foundation <https://www.eclipse.org>`__ 的 `Eclipse Cyclone DDS <https://github.com/eclipse-cyclonedds/cyclonedds>`__ 项目。
用户无需修改任何配置，即可默认使用 Eclipse Cyclone DDS。
Fast DDS 和 Connext 仍然是 Tier 1 支持的 RMW 提供方。用户可以根据需要，通过 ``RMW_IMPLEMENTATION`` 环境变量选择其中一种 RMW。
更多信息请参阅 :doc:`使用多个 RMW 实现 <../../How-To-Guides/Working-with-multiple-RMW-implementations>`。

Connext RMW 更改为 rmw_connextdds
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Galactic 合并了一个新的 Connext RMW：`rmw_connextdds <https://github.com/ros2/rmw_connextdds>`_。
该 RMW 性能更好，并修复了旧版 RMW ``rmw_connext_cpp`` 中的许多问题。

测试和整体质量得到大幅提升
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Galactic 包含许多改动，用于修复竞态条件、内存泄漏以及用户报告的问题。
除此之外，Galactic 开发期间还通过实施 `REP 2004 <https://reps.openrobotics.org/rep-2004/>`__，集中提升系统整体质量。
通过以下措施，``rclcpp`` 软件包及其所有依赖项（包括大多数非 Python 的 ROS 2 核心软件包）达到了 `Quality Level 1 <https://reps.openrobotics.org/rep-2004/#quality-level-1>`__：

* 制定版本策略（QL1 要求 1）。
* 制定有文档记录的变更控制流程（QL1 要求 2）。
* 为所有功能和公共 API 编写文档（QL1 要求 3）。
* 增加大量测试（QL1 要求 4）：

  * System tests for all features
  * Unit tests for all public APIs
  * Nightly performance tests
  * Code coverage at 95%

* 确保软件包的所有运行时依赖项质量等级不低于该软件包（QL1 要求 5）。
* 支持 REP-2000 中的所有平台（QL1 要求 6）。
* 制定漏洞披露政策（QL1 要求 7）。

rmw
^^^

新增 QoS 配置兼容性检查 API
""""""""""""""""""""""""""""""""""""""""""""""

``rmw_qos_profile_check_compatible`` 是一个用于检查两个 QoS 配置是否兼容的新函数。

RMW 提供方应实现该 API，以确保 ``rqt_graph`` 等工具中的 QoS 调试和检查功能能够正常工作。

相关 PR：`ros2/rmw#299 <https://github.com/ros2/rmw/pull/299>`_

ament_cmake
^^^^^^^^^^^

``ament_install_python_package()`` 现在会安装 Python egg
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

通过安装扁平化的 Python egg，使用 ``ament_install_python_package()`` 安装的 Python 包可以被 ``pkg_resources`` 和 ``importlib.metadata`` 等模块发现。此外，还可以在 ``setup.cfg`` 文件中提供其他元数据（包括入口点）。

相关 PR：`ament/ament_cmake#326 <https://github.com/ament/ament_cmake/pull/326>`_

``ament_target_dependencies()`` 支持 SYSTEM 依赖
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

现在可以将某些软件包依赖标记为 SYSTEM 依赖，以便处理外部代码中的警告。通常，SYSTEM 依赖也会从依赖项计算中排除，请谨慎使用。

相关 PR：`ament/ament_cmake#297 <https://github.com/ament/ament_cmake/pull/297>`_

nav2
^^^^

这些变更包括但不限于多项稳定性改进、新插件、接口变更和 costmap 滤波器。
完整列表请参阅 `迁移指南 <https://navigation.ros.org/migration/Foxy.html>`_。

tf2_ros Python split out of tf2_ros
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

原先位于 tf2_ros 中的 Python 代码已迁移到独立软件包 tf2_ros_py。
现有依赖 tf2_ros 的 Python 代码仍可继续工作，但这些软件包的 package.xml 应添加对 tf2_ros_py 的 ``exec_depend`` 依赖。

tf2_ros Python TransformListener uses global namespace
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Python ``TransformListener`` 现在会在全局命名空间中订阅 ``/tf`` 和 ``/tf_static``。
此前，它是在节点的命名空间中订阅这些话题。
这意味着节点的命名空间不再影响 ``/tf`` 和 ``/tf_static`` 订阅。

例如：

.. code-block:: console

  $ ros2 run tf2_ros tf2_echo --ros-args -r __ns:=/test -- odom base_link

will subscribe to ``/tf`` and ``/tf_static``, as ``ros2 topic list`` will show.

相关 PR：`ros2/geometry2#390 <https://github.com/ros2/geometry2/pull/390>`_

rclcpp
^^^^^^

spin_until_future_complete 模板参数变更
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

此前，``Executor::spin_until_future_complete`` 的第一个模板参数是 future 结果类型 ``ResultT``，该方法只接受 ``std::shared_future<ResultT>``。
为了接受其他类型的 future（例如 ``std::future``），该参数现已改为 future 类型本身。

如果调用 ``spin_until_future_complete`` 的代码依赖模板参数推导，则无需修改。
否则，可以参考以下差异示例：

.. code-block:: dpatch

   std::shared_future<MyResultT> future;
   ...
   -executor.spin_until_future_complete<MyResultT>(future);
   +executor.spin_until_future_complete<std::shared_future<MyResultT>>(future);


更多详情请参阅 `ros2/rclcpp#1160 <https://github.com/ros2/rclcpp/pull/1160>`_。
用户代码所需修改的示例请参阅 `ros-visualization/interactive_markers#72 <https://github.com/ros-visualization/interactive_markers/pull/72>`_。

默认 ``/clock`` 订阅 QoS 配置变更
"""""""""""""""""""""""""""""""""""""""""""""""""""""

默认配置从可靠通信、历史深度 10，改为尽力而为通信、历史深度 1。
更多信息请参阅 `ros2/rclcpp#1312 <https://github.com/ros2/rclcpp/pull/1312>`_。

Waitable API
""""""""""""

修改了 Waitable API，以避免与 ``MultiThreadedExecutor`` 配合使用时出现问题。
此变更只影响实现自定义 waitable 的用户。
更多信息请参阅 `ros2/rclcpp#1241 <https://github.com/ros2/rclcpp/pull/1241>`_。

``rclcpp`` 日志宏变更
"""""""""""""""""""""""""""""""""""""
此前，日志宏容易受到`格式字符串攻击 <https://owasp.org/www-community/attacks/Format_string_attack>`_：格式字符串在求值时可能执行代码、读取栈内容，或导致运行中的程序发生段错误。
为解决这一安全问题，日志宏现在只接受字符串字面量作为格式字符串参数。

如果以前的代码如下：

.. code-block::

  const char *my_const_char_string format = "Foo";
  RCLCPP_DEBUG(get_logger(), my_const_char_string);

you should now replace it with:

.. code-block::

  const char *my_const_char_string format = "Foo";
  RCLCPP_DEBUG(get_logger(), "%s", my_const_char_string);

or:

.. code-block::

  RCLCPP_DEBUG(get_logger(), "Foo");


这一变更降低了日志宏使用上的部分便利性，因为 ``std::string`` 不再被接受为格式参数。


如果以前的代码没有格式参数，例如：

.. code-block::

  std::string my_std_string = "Foo";
  RCLCPP_DEBUG(get_logger(), my_std_string);

you should now replace it with:

.. code-block::

    std::string my_std_string = "Foo";
    RCLCPP_DEBUG(get_logger(), "%s", my_std_string.c_str());

.. note::
    If you are using a ``std::string`` as a format string with format arguments, converting that string to a ``char *`` and using it as the format string will yield a format security warning. That's because the compiler has no way at compile to introspect into the ``std::string`` to verify the arguments.  To avoid the security warning, we recommend you build the string manually and pass it in with no format arguments like the previous example.

流式日志宏仍然接受 ``std::stringstream`` 类型作为参数。
更多信息请参阅 `ros2/rclcpp#1442 <https://github.com/ros2/rclcpp/pull/1442>`_。

参数类型现在默认是静态的
"""""""""""""""""""""""""""""""""""""""""

此前，设置参数时可以更改参数的数据类型。
例如，如果某个参数声明为整数，之后调用参数设置接口时，可以将其类型改为字符串。
这种行为可能导致错误，而且通常并非用户所期望的。
从 Galactic 开始，参数类型默认是静态的，尝试更改类型将会失败。
如果仍需要以前的动态类型行为，可以通过显式配置启用（见下方代码）。

.. code-block:: cpp

    // declare integer parameter with default value, trying to set it to a different type will fail.
    node->declare_parameter("my_int", 5);
    // declare string parameter with no default and mandatory user provided override.
    // i.e. the user must pass a parameter file setting it or a command line rule -p <param_name>:=<value>
    node->declare_parameter("string_mandatory_override", rclcpp::PARAMETER_STRING);
    // Conditionally declare a floating point parameter with a mandatory override.
    // Useful when the parameter is only needed depending on other conditions and no default is reasonable.
    if (mode == "modeA") {
        node->declare_parameter("conditionally_declare_double_parameter", rclcpp::PARAMETER_DOUBLE);
    }
    // You can also get the old dynamic typing behavior if you want:
    rcl_interfaces::msg::ParameterDescriptor descriptor;
    descriptor.dynamic_typing = true;
    node->declare_parameter("dynamically_typed_param", rclcpp::ParameterValue{}, descriptor);

更多详情请参阅 https://github.com/ros2/rclcpp/blob/galactic/rclcpp/doc/notes_on_statically_typed_parameters.md。

新增 QoS 配置兼容性检查 API
""""""""""""""""""""""""""""""""""""""""""""""

``qos_check_compatible`` 是一个用于检查两个 QoS 配置是否兼容的新函数。

相关 PR：`ros2/rclcpp#1554 <https://github.com/ros2/rclcpp/pull/1554>`_

rclpy
^^^^^

移除已弃用的 Node.set_parameters_callback
""""""""""""""""""""""""""""""""""""""""""""""""""

方法 ``Node.set_parameters_callback`` 已在 `ROS Foxy 中弃用 <https://github.com/ros2/rclpy/pull/504>`_，并在 `ROS Galactic 中移除 <https://github.com/ros2/rclpy/pull/633>`_。
请改用 ``Node.add_on_set_parameters_callback()``。
以下是使用该方法的示例代码。

.. code-block:: python

    import rclpy
    import rclpy.node
    from rcl_interfaces.msg import ParameterType
    from rcl_interfaces.msg import SetParametersResult


    rclpy.init()
    node = rclpy.node.Node('callback_example')
    node.declare_parameter('my_param', 'initial value')


    def on_parameter_event(parameter_list):
        for parameter in parameter_list:
            node.get_logger().info(f'Got {parameter.name}={parameter.value}')
        return SetParametersResult(successful=True)


    node.add_on_set_parameters_callback(on_parameter_event)
    rclpy.spin(node)

运行以下命令，查看参数回调的实际效果。

.. code-block::

    ros2 param set /callback_example my_param "Hello World"

参数类型现在默认是静态的
"""""""""""""""""""""""""""""""""""""""""

在 Foxy 及更早版本中，调用参数设置接口可以更改参数类型。
从 Galactic 开始，参数类型默认是静态的，不能更改。
如果需要以前的行为，请在参数描述符中将 ``dynamic_typing`` 设置为 true。
示例如下。

.. code-block:: python

  import rclpy
  import rclpy.node
  from rcl_interfaces.msg import ParameterDescriptor

  rclpy.init()
  node = rclpy.node.Node('static_param_example')
  node.declare_parameter('static_param', 'initial value')
  node.declare_parameter('dynamic_param', 'initial value', descriptor=ParameterDescriptor(dynamic_typing=True))
  rclpy.spin(node)

运行以下命令，查看静态类型和动态类型参数之间的区别。

.. code-block:: console

    $ ros2 param set /static_param_example dynamic_param 42
    Set parameter successful
    $ ros2 param set /static_param_example static_param 42
    Setting parameter failed: Wrong parameter type, expected 'Type.STRING' got 'Type.INTEGER'

更多详情请参阅 https://github.com/ros2/rclcpp/blob/galactic/rclcpp/doc/notes_on_statically_typed_parameters.md。

新增 QoS 配置兼容性检查 API
""""""""""""""""""""""""""""""""""""""""""""""

``rclpy.qos.qos_check_compatible`` 是一个用于检查两个 QoS 配置兼容性的`新函数 <https://github.com/ros2/rclpy/pull/708>`_。
如果两个 QoS 配置兼容，使用它们的发布者和订阅者就能够相互通信。

.. code-block:: python

    import rclpy.qos

    publisher_profile = rclpy.qos.qos_profile_sensor_data
    subscription_profile = rclpy.qos.qos_profile_parameter_events

    print(rclpy.qos.qos_check_compatible(publisher_profile, subscription_profile))

.. code-block:: console

    $ python3 qos_check_compatible_example.py
    (QoSCompatibility.ERROR, 'ERROR: Best effort publisher and reliable subscription;')

rclcpp_action
^^^^^^^^^^^^^

Action 客户端目标响应回调签名变更
""""""""""""""""""""""""""""""""""""""""""""""""""""""

目标响应回调现在应接收指向目标句柄的共享指针，而不是 future。

例如，`旧签名 <https://github.com/ros2/examples/pull/291>`_：

.. code-block:: c++

   void goal_response_callback(std::shared_future<GoalHandleFibonacci::SharedPtr> future)

新签名：

.. code-block:: c++

   void goal_response_callback(GoalHandleFibonacci::SharedPtr goal_handle)

相关 PR：`ros2/rclcpp#1311 <https://github.com/ros2/rclcpp/pull/1311>`_

rosidl_typesupport_introspection_c
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

获取数组元素的函数发生 API 破坏性变更
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

由于该函数的语义与其他用于获取数组或序列元素的函数不同，因此修改了函数签名。
此变更只影响使用 introspection typesupport 的 RMW 实现开发者。

更多详情请参阅 `ros2/rosidl#531 <https://github.com/ros2/rosidl/pull/531>`_。

rcl_lifecycle and rclcpp_lifecycle
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

RCL 生命周期状态机新增初始化 API
"""""""""""""""""""""""""""""""""""""""""""""""

rcl_lifecycle 中的生命周期状态机已修改为接收新增的 options 结构体，该结构体整合了状态机的通用配置。
该 options 结构体可以指定状态机是否使用默认值初始化、关联服务是否启用，以及使用哪个分配器。

.. code-block:: c

  rcl_ret_t
  rcl_lifecycle_state_machine_init(
    rcl_lifecycle_state_machine_t * state_machine,
    rcl_node_t * node_handle,
    const rosidl_message_type_support_t * ts_pub_notify,
    const rosidl_service_type_support_t * ts_srv_change_state,
    const rosidl_service_type_support_t * ts_srv_get_state,
    const rosidl_service_type_support_t * ts_srv_get_available_states,
    const rosidl_service_type_support_t * ts_srv_get_available_transitions,
    const rosidl_service_type_support_t * ts_srv_get_transition_graph,
    const rcl_lifecycle_state_machine_options_t * state_machine_options);

RCL 生命周期状态机保存分配器实例
"""""""""""""""""""""""""""""""""""""""""""""""""""""""

上文介绍的 options 结构体包含用于初始化状态机的分配器实例。
该 options 结构体及其中的分配器会保存在生命周期状态机内部。
因此，``rcl_lifecycle_fini`` 函数不再要求调用方在 fini 函数中传入分配器，而是使用 options 结构体中设置的分配器释放内部数据结构。

.. code-block:: c

  rcl_ret_t
  rcl_lifecycle_state_machine_fini(
    rcl_lifecycle_state_machine_t * state_machine,
    rcl_node_t * node_handle);

RCLCPP 生命周期节点新增不创建服务的选项
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

为了在使用 rclcpp 生命周期节点时不暴露 ``change_state``、``get_state`` 等内部服务，生命周期节点构造函数新增了一个参数，用于指定是否启用这些服务。
该布尔标志默认设置为 true，因此不需要修改现有 API。

.. code-block:: c++

  explicit LifecycleNode(
    const std::string & node_name,
    const rclcpp::NodeOptions & options = rclcpp::NodeOptions(),
    bool enable_communication_interface = true);

相关 PR：`ros2/rcl#882 <https://github.com/ros2/rcl/pull/882>`_ 和 `ros2/rclcpp#1507 <https://github.com/ros2/rclcpp/pull/1507>`_

rcl_lifecycle and rclcpp_lifecycle
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

录制 - 按时间拆分
"""""""""""""""""""""""""""""""""""""""""""""""



已知问题
------------

ros2cli
^^^^^^^

Windows 上 Daemon 会降低 CLI 速度
""""""""""""""""""""""""""""""""

作为临时解决方法，可以不使用 daemon 执行 CLI 命令，例如：

.. code-block:: console

  $ ros2 topic list --no-daemon


该问题由 `ros2/ros2cli#637 <https://github.com/ros2/ros2cli/issues/637>`_ 跟踪。

rqt
^^^

部分 rqt_bag 图标缺失
""""""""""""""""""""""""""""""

``rqt_bag`` 中“放大”、“缩小”、“缩放到主页”和“切换缩略图”图标缺失。
该问题由 `ros-visualization/rqt_bag#102 <https://github.com/ros-visualization/rqt_bag/issues/102>`_ 跟踪。

大多数 rqt 工具无法在 Windows 上独立运行
"""""""""""""""""""""""""""""""""""""""""""""""""""

在 Windows 上独立启动 rqt 工具（例如 ``ros2 run rqt_graph rqt_graph``）通常无法正常工作。
临时解决方法是先启动 rqt 容器进程（``rqt``），然后再加载需要使用的插件。

rviz2
^^^^^

RViz2 面板关闭按钮为空白
"""""""""""""""""""""""""""""""""""

每个 RViz2 面板的右上角都应该有一个“X”按钮，用于关闭面板。
这些按钮仍然存在，但在所有平台上，按钮内部的“X”都没有显示。
该问题由 `ros2/rviz2#692 <https://github.com/ros2/rviz/issues/692>`__ 跟踪。

发行前时间线
---------------------------

    Mon. March 22, 2021 - Alpha
        Preliminary testing and stabilization of ROS Core [1]_ packages.

    Mon. April 5, 2021 - Freeze
        API and feature freeze for ROS Core [1]_ packages in Rolling Ridley.
        Note that this includes ``rmw``, which is a recursive dependency of ``ros_core``.
        Only bug fix releases should be made after this point.
        New packages can be released independently.

    Mon. April 19, 2021 - Branch
        Branch from Rolling Ridley.
        ``rosdistro`` is reopened for Rolling PRs for ROS Core [1]_ packages.
        Galactic development shifts from ``ros-rolling-*`` packages to ``ros-galactic-*`` packages.

    Mon. April 26, 2021 - Beta
        Updated releases of ROS Desktop [2]_ packages available.
        Call for general testing.

    Mon. May 17, 2021 - RC
      Release Candidate packages are built.
        Updated releases of ROS Desktop [2]_ packages available.

    Thu. May 20, 2021 - Distro Freeze
        Freeze rosdistro.
        No PRs for Galactic on the ``rosdistro`` repo will be merged (reopens after the release announcement).

    Sun. May 23, 2021 - General Availability
      Release announcement.
        ``rosdistro`` is reopened for Galactic PRs.

.. [1] The ``ros_core`` variant is described in `REP 2001 (ros-core) <https://reps.openrobotics.org/rep-2001/#ros-core>`_.
.. [2] The ``desktop`` variant is described in `REP 2001 (desktop-variants) <https://reps.openrobotics.org/rep-2001/#desktop-variants>`_.
