.. _kilted-release:

Kilted Kaiju（代号 ``kilted``；2025 年 5 月）
===========================================

.. toctree::
   :hidden:

   Kilted-Kaiju-Complete-Changelog

.. contents:: Table of Contents
   :depth: 2
   :local:

*Kilted Kaiju* 是 ROS 2 的第十一个发行版。
以下内容概述了 Kilted Kaiju 相较上一发行版的重要变更和新功能。
如需查看自 Jazzy 以来的全部变更，请参阅 :doc:`完整变更日志 <Kilted-Kaiju-Complete-Changelog>`。

支持的平台
-------------------

根据`平台支持等级 <../The-ROS2-Project/Platform-Support-Tiers>`，Kilted Kaiju 支持以下平台：

Tier 1 平台：

* Ubuntu 24.04 (Noble): ``amd64`` and ``arm64``
* Windows 10 (Visual Studio 2019): ``amd64``

Tier 2 平台：

* RHEL 9: ``amd64``

Tier 3 平台：

* macOS: ``amd64``
* Debian Bookworm: ``amd64``

目标平台：

+--------------+-------------------+---------------+-------------------+-----------+-----------------+----------------+
| Architecture | Ubuntu Noble      | Windows 10    | RHEL 9            | macOS     | Debian Bookworm | OpenEmbedded / |
|              | (24.04)           | (VS2019)      |                   |           | (12)            | Yocto Project  |
+==============+===================+===============+===================+===========+=================+================+
| amd64        | Tier 1 [d][a][s]  | Tier 1 [a][s] | Tier 2 [d][a][s]  | Tier 3 [s]| Tier 3 [s]      | Tier 3 [s]     |
+--------------+-------------------+---------------+-------------------+-----------+-----------------+----------------+
| arm64        | Tier 1 [d][a][s]  |               |                   |           | Tier 3 [s]      | Tier 3 [s]     |
+--------------+-------------------+---------------+-------------------+-----------+-----------------+----------------+
| arm32        | Tier 3 [s]        |               |                   |           | Tier 3 [s]      | Tier 3 [s]     |
+--------------+-------------------+---------------+-------------------+-----------+-----------------+----------------+

以下标记表示各平台可用的软件交付方式：


\" \[d\] \" 表示该平台会为提交到 rosdistro 的软件包提供特定发行版格式的软件包（Debian、RPM 等）。


\" \[a\] \" 表示该平台会提供单个二进制归档文件，
其中包含 Jazzy ROS 2 repos 文件[^14]中的全部软件包。

\" \[s\] \" 表示需要从源码编译。

中间件实现支持情况：

+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| 中间件库        | 中间件提供方     | 支持等级 | 平台                  | 架构                 |
+===========================+=========================+===============+============================+===============================+
| rmw_fastrtps_cpp*         | eProsima Fast-DDS       | Tier 1        | All Platforms              | All Architectures             |
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_connextdds            | RTI Connext             | Tier 1        | Ubuntu, Windows, and macOS | All Architectures except arm64|
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_cyclonedds_cpp        | Eclipse Cyclone DDS     | Tier 1        | All Platforms              | All Architectures             |
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_zenoh_cpp             | Eclipse Zenoh           | Tier 1        | All Platforms              | All Architectures             |
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_fastrtps_dynamic_cpp  | eProsima Fast-DDS       | Tier 2        | All Platforms              | All Architectures             |
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_gurumdds_cpp          | GurumNetworks GurumDDS  | Tier 3        | Ubuntu and Windows         | All Architectures except arm32|
+---------------------------+-------------------------+---------------+----------------------------+-------------------------------+

\" \* \" 表示默认 RMW 实现。

中间件实现的支持等级取决于平台本身的支持等级。
例如，在 Tier 2 平台上使用 Tier 1 中间件实现时，
该组合只能获得 Tier 2 级别的支持。

最低语言版本要求：

- C++17
- Python 3.9

依赖项版本要求：

+---------------+-------------------------------+-------------------------------------------------------------+
|               | Required Support              | Recommended Support                                         |
+===============+===============+===============+==========+==========+==================+====================+
| 软件包        | Ubuntu Noble  | Windows 10**  | RHEL 9   | macOS**  | Debian Bookworm  | OpenEmbedded**     |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| CMake         | 3.28.3        | 3.28.3        | 3.26.5   | 3.31.1   | 3.25.1           | 3.22.3             |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| EmPY          | 3.3.4         | 3.3.4         | 3.3.4a   | 3.3.4                                            |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| Gazebo        | Ionic*        | N/A           | N/A      | Ionic*   | Ionic*           | N/A                |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| NumPy         | 1.26.4        | 1.26.4        | 1.20.1   | 2.1.3    | 1.24.2           | N/A                |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| Ogre          | 1.12.10                                                                | N/A                |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| OpenCV        | 4.6.0         | 4.9.0         | 4.6.0    | 4.10.0   | 4.6.0            | 4.1.0 / 3.2.0***   |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| OpenSSL       | 3.0.13        | 3.3.2         | 3.2.2    | 1.1.1w   | 3.0.15           | 1.1.1d / 1.1.1b*** |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| Python        | 3.12.3        | 3.12.3        | 3.9.19   | 3.13.0   | 3.11.2           | 3.8.2 / 3.7.5***   |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| Qt            | 5.15.13       | 5.15.8        | 5.15.9   | 5.15.16  | 5.15.8           | 5.14.1 / 5.12.5*** |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
|                               | **Linux only**                                                              |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| PCL           | 1.14.0        | N/A           | 1.12.0   | 1.14.1   | 1.13.0           | 1.10.0             |
+---------------+---------------+---------------+----------+----------+------------------+--------------------+
| **RMW Middleware**                                                                                          |
+---------------------------------------------------------------------+---------------------------------------+
| Connext DDS   | 7.3.0.0                                             | N/A                                   |
+---------------+-----------------------------------------------------+---------------------------------------+
| Cyclone DDS   | 0.10.5                                                                                      |
+---------------+---------------------------------------------------------------------------------------------+
| Fast-DDS      | 2.14.4                                                                                      |
+---------------+-------------------------------+-------------------------------------------------------------+
| Gurum DDS     | 4.2.0                         | N/A                                                         |
+---------------+-------------------------------+-------------------------------------------------------------+
| Zenoh         | 1.0.4                                                                                       |
+---------------+---------------------------------------------------------------------------------------------+

\" \* \" means that this is not the upstream version (available on the
official Operating System repositories) but a package distributed by
OSRF 或社区分发的软件包（通过自定义软件仓库构建和分发）。


\" \*\* \" 表示该依赖项可能发生多次版本变化，
因为该依赖项使用的软件包管理器会持续更新依赖，而没有稳定的 API。


\" \*\*\* \" 表示 webOS OSE 提供了不同版本。

本文档仅记录 ROS 发行版首次发布时的依赖版本，后续不会随着依赖项升级而更新。

因此，这些版本可视为最低版本基线。

依赖项使用的软件包管理器：

- Ubuntu、Debian：apt、pip
- Windows：pixi/conda、pip
- macOS：Homebrew、pip
- RHEL：dnf
- OpenEmbedded：opkg

构建系统支持：

- ament_cmake
- cargo
- cmake
- setuptools

安装
------------

`安装 Kilted Kaiju <../../kilted/Installation.html>`__

支持的 Gazebo 版本
------------------------
Kilted Kaiju 推荐使用 `Ionic <https://gazebosim.org/docs/ionic/ros_installation>`__ 版本的 Gazebo。

本次 ROS 2 发行版的新功能
----------------------------------

``ament_cmake_ros``
^^^^^^^^^^^^^^^^^^^

新增 rmw_test_fixture，以支持隔离 RMW 的测试
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

新增两个软件包，提供可扩展机制，用于创建基于 RMW 的通信隔离测试夹具。
其设计与 rmw 和 rmw_implementation API 保持高度一致。

``rmw_test_fixture`` 软件包目前只提供 API，RMW 提供方可以实现该 API，以配置其 RMW 并运行测试。

``rmw_test_fixture_implementation`` 软件包提供入口，用于发现、加载和调用相应扩展。

更多信息请参阅 https://github.com/ros2/ament_cmake_ros/pull/21。

``common_interfaces``
^^^^^^^^^^^^^^^^^^^^^

新增 nav_msgs/Goals 消息
""""""""""""""""""""""""""

新增消息类型 {interface(nav_msgs/msg/Goals)}，用于在 nav_msgs 软件包中支持导航目标数组。

更多信息请参阅 https://github.com/ros2/common_interfaces/pull/269。

``ros2cli``
^^^^^^^^^^^

Action 检查
""""""""""""""""""""

现在可以通过命令行检查 action。
使用 ``ros2cli`` 工具：``ros2 action echo <action name>``。

更多信息请参阅 https://github.com/ros2/ros2cli/pull/978。

``rclcpp``
^^^^^^^^^^

通用 Action 客户端
"""""""""""""""""""""

支持通用 Action 客户端，该功能用于支持 rosbag2 中的 action。

更多信息请参阅 https://github.com/ros2/rclcpp/pull/2759。

``rclpy``
^^^^^^^^^

静态类型检查
""""""""""""""""""""

为 ``ActionClient`` 和 ``ActionServer`` 添加静态类型提示。

更多信息请参阅 https://github.com/ros2/rclpy/pull/1349。

为 ``pub/sub/client/server/actions``、``Future/Task`` 和 ``Parameter`` 添加对 `泛型 <https://typing.python.org/en/latest/reference/generics.html>`_ 的支持。

``Publisher``、``Subscription``、``Server``、``Task`` 和 ``Parameter`` 无需修改即可支持泛型。

``Client`` 需要按照以下方式更新，才能获得改进后的类型检查。

.. code-block:: python

    self._get_parameter_client: Client[GetParameters.Request,
                                       GetParameters.Response] = self.node.create_client(
                                        GetParameters, '/get_parameters',
                                        qos_profile=qos_profile, callback_group=callback_group)

``ActionClient`` 需要按照以下方式更新，才能获得改进后的类型检查。

.. code-block:: python

    ac: ActionClient[Fibonacci.Goal,
                     Fibonacci.Result,
                     Fibonacci.Feedback] = ActionClient(self.node, Fibonacci, 'fibonacci')

``Future`` 需要按照以下方式更新，才能获得改进后的类型检查。

.. code-block:: python

    log_msgs_future: Future[bool] = Future()

更多信息请参阅 https://github.com/ros2/rclpy/pull/1239、https://github.com/ros2/rclpy/pull/1275、https://github.com/ros2/rclpy/pull/1246 和 https://github.com/ros2/rclpy/pull/1254/files。

``rclpy`` 还进行了其他多项小幅改进和修正。

可以使用封装了 `mypy <https://www.mypy-lang.org/>`_ 的 `ament_mypy <https://github.com/ament/ament_lint/tree/kilted/ament_mypy>`_ 对 Python 类型进行静态检查。

事件执行器（EventsExecutor）
""""""""""""""

为 ``rclpy`` 提供实验性的事件执行器，它是对原始 ``rclcpp`` 事件执行器概念的移植。

更多信息请参阅 https://github.com/ros2/rclpy/pull/1391。

``Rosbag2``
^^^^^^^^^^^

Rosbag2 支持 Action 检查
""""""""""""""""""""""""""""""""""""

允许从 rosbag 中录制和回放 action。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1955。
设计文档：https://github.com/ros2/rosbag2/pull/1928。

``ros2 bag play`` 进度条
""""""""""""""""""""""""""""""""""

为 ``ros2 bag play`` 命令行工具添加进度条，显示 bag 的播放时间和总时长，类似于
ROS 1 中的显示方式。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1836。

``ros2 bag play`` 命令行工具新增同时回放多个 bag 的功能
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

如需回放多个 bag，请使用新增的 ``-i, --input`` 命令行选项：

.. code-block:: console

    $ ros2 bag play -i bag1 -i bag2 -i bag3 [storage_id]

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1848。

新增根据消息发布时间戳按时间顺序回放消息的功能
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

该功能通过 ``ros2 bag play`` 新增的 ``--message-order {received,sent}`` 选项提供。
默认情况下，消息仍按照接收顺序回放。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1876。

每次触发快照写入时都创建一个新文件
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1842。

``ros2 bag info`` 命令新增 ``--sort`` 选项
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

使用新增的 ``--sort`` 选项，用户可以按照名称、话题类型或录制消息数量，对话题、服务和 action 进行排序。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1804。

使用 ``ros2 bag info`` 显示各话题的空间占用
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

结合 ``ros2 bag info -v`` 使用新增的 ``--size-contribution`` 选项，用户可以查看 bag 文件中每个话题所占用的空间大小。

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1726。

为 ``ros2 bag play`` 和 ``ros2 bag record`` 添加 ``--log-level`` 选项，以便输出调试消息
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

更多信息请参阅 https://github.com/ros2/rosbag2/pull/1625。

``rosidl_rust``
^^^^^^^^^^^^^^^

新增 ``rosidl_rust``
"""""""""""""""""""""

将 Rust IDL 生成器添加到默认代码生成器列表中。

更多信息请参阅 https://github.com/ros2/ros2/pull/1674。

``ros2``
^^^^^^^^

Windows 改用 Pixi/Conda
""""""""""""""""""""""""""""""""""""""

这样可以更轻松地管理依赖项，并在未来更新依赖。
安装流程得到了显著简化。
安装依赖项不再需要几十个步骤，只需执行几条命令即可。
依赖项更新也变得更加容易。
依赖项安装在各自独立的工作空间中，不再进行“全局”安装。

更多信息请参阅 https://github.com/ros2/ci/pull/802 和 https://github.com/ros2/ros2/pull/1642。
如需在 Windows 上安装，请参阅 :doc:`Windows 源码安装说明 <../Installation/Alternatives/Windows-Development-Setup>`。

支持 DDS 话题中的 Topic Instance
"""""""""""""""""""""""""""""""""""""

Topic Instance 是一种复用传输机制，允许通过同一个资源（即话题）传输多个相同逻辑类型对象的更新。

更多信息请参阅 https://github.com/ros2/ros2/issues/1538。
也可以查看设计文档：https://github.com/ros2/design/pull/340/files。

自 Jazzy 发行版以来的变更
-------------------------------

``common_interfaces``
^^^^^^^^^^^^^^^^^^^^^

在像素格式中新增 NV12
"""""""""""""""""""""""""""

在像素格式中新增 NV12，该格式是硬件加速解码器常见的输出格式。

更多信息请参阅 https://github.com/ros2/common_interfaces/pull/253。

``rclcpp``
^^^^^^^^^^

统一 Subordinate 节点的行为
"""""""""""""""""""""""""""""""""""""""""

修复了 Subordinate 节点行为不一致的问题。
Subordinate 节点是与主节点关联的辅助节点。它与主节点共享底层 context 和资源，同时保持独立的名称和命名空间。
此行为修改可能影响依赖旧实现的现有应用程序：

1. 通过 Subordinate 节点创建的通用客户端，现在能够正确遵循该节点的子命名空间。
2. 通过 Subordinate 节点获取参数时，现在会正确使用其父节点的 ``rclcpp::node_interfaces::NodeParametersInterface``。

更多信息请参阅 https://github.com/ros2/rclcpp/pull/2822。

``rmw_connextdds_cpp``
^^^^^^^^^^^^^^^^^^^^^^

版本升级至 7.3
"""""""""""""""""""""

RTI Connext DDS 版本升级至 7.3.0。

更多信息请参阅 https://github.com/ros2/ci/pull/811。

``Connextmicro``
^^^^^^^^^^^^^^^^

弃用 Connextmicro
"""""""""""""""""""""""

RTI Connext Micro RMW 软件包 ``rmw_connextddsmicro`` 将在 Kilted Kaiju 中停止接收更新，并在未来的 ROS 2 发行版中移除。

更多信息请参阅 https://github.com/ros2/rmw_connextdds/pull/182。

``rosidl_dynamic_typesupport``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

移除对 float128 的支持
"""""""""""""""""""""""""""""

由于定义存在不一致，已移除对 float128 的支持。

更多信息请参阅 https://github.com/ros2/rosidl_dynamic_typesupport/issues/11。

``rmw_fastrtps_cpp``
^^^^^^^^^^^^^^^^^^^^

将软件包名称从 fastrtps 更改为 fastdds
"""""""""""""""""""""""""""""""""""""""""

``fastrtps`` 已更名为 ``fastdds``。
RMW 实现的名称保持不变。
XML Profile 环境变量字符串将发生变化。

更多信息请参阅 https://github.com/ros2/ros2/pull/1641。

ament_target_dependencies 已弃用
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

CMake 宏 ``ament_target_dependencies()`` 已弃用，建议改用现代 CMake target 配合 ``target_link_libraries()``。
该宏仍然可以使用，但构建时会产生如下 CMake 弃用警告：

.. code-block::

    CMake Deprecation Warning at [...]/ament_cmake_target_dependencies/share/ament_cmake_target_dependencies/cmake/ament_target_dependencies.cmake:89 (message):
    ament_target_dependencies() is deprecated.  Use target_link_libraries()
    with modern CMake targets instead.  Try replacing this call with:

        target_link_libraries([...] PUBLIC
        [...]
        )

请尝试按照警告建议，将 ``ament_target_dependencies()`` 调用替换为 ``target_link_libraries()``。

更多信息请参阅 `ament/ament_cmake#572 <https://github.com/ament/ament_cmake/pull/572>`__ 和 `ament/ament_cmake#292 <https://github.com/ament/ament_cmake/issues/292>`__。

``launch``
^^^^^^^^^^

``PathJoinSubstitution``
""""""""""""""""""""""""

``PathJoinSubstitution`` 现在支持将字符串或替换表达式拼接为单个路径组件。
例如：

.. code-block:: python

    PathJoinSubstitution(['robot_description', 'urdf', [LaunchConfiguration('model'), '.xacro']])

如果 launch 配置中的 ``model`` 设置为 ``my_model``，最终生成的路径将为：

.. code-block:: python

    'robot_description/urdf/my_model.xacro'

更多信息请参阅 `ros2/launch#835 <https://github.com/ros2/launch/issues/835>`__ 和 `ros2/launch#838 <https://github.com/ros2/launch/pull/838>`__。

``rmw_zenoh_cpp``
^^^^^^^^^^^^^^^^^

``Tier 1``
""""""""""

``rmw_zenoh_cpp`` 现在被列为 Tier 1。
ROS 2 核心软件包中为实现这一目标合并了许多 PR（汇总见 `ros2/rmw_zenoh#265 <https://github.com/ros2/rmw_zenoh/issues/265>`__），例如：

  * Make the rmw pass all core tests.
  * Implement and document security
  * Make it work in the Tier 1 platforms.
  * Added Quality declarations
  * Added to REP 2005
  * A dedicated nightly CI job
  * Among others

更多信息请参阅 https://github.com/ros2/rmw_zenoh/issues/265。

开发进度
--------------------

有关 Kilted Kaiju 的开发进度，请参阅 `项目看板 <https://github.com/orgs/ros2/projects/63>`__。

有关 Kilted Kaiju 遵循的整体流程，请参阅 :doc:`发行流程说明 <Release-Process>`。

发行时间线
----------------

    December, 2024 - Platform decisions
        REP 2000 is updated with the target platforms and major dependency versions.

    Mon. April 7, 2025 - Alpha + RMW freeze
        Preliminary testing and stabilization of ROS Base [1]_ packages, and API and feature freeze for RMW provider packages.

    Mon. April 14, 2025 - Freeze
        API and feature freeze for ROS Base [1]_ packages in Rolling Ridley.
        Only bug fix releases should be made after this point.
        New packages can be released independently.

    Mon. April 21, 2025 - Branch
        Branch from Rolling Ridley.
        ``rosdistro`` is reopened for Rolling PRs for ROS Base [1]_ packages.
        Kilted development shifts from ``ros-rolling-*`` packages to ``ros-kilted-*`` packages.

    Mon. April 28, 2025 - Beta
        Updated releases of ROS Desktop [2]_ packages available.
        Call for general testing.

    Thu, May 1, 2025 - Kick off of Tutorial Party
        Tutorials hosted at https://github.com/ros2/kilted_tutorial_party are open for community testing.

    Mon. May 12, 2025 - Release Candidate
        Release Candidate packages are built.
        Updated releases of ROS Desktop [2]_ packages available.

    Mon. May 19, 2025 - Distro Freeze
        Freeze all Kilted branches on all `ROS 2 desktop packages <https://reps.openrobotics.org/rep-2001/#kilted-kaiju-may-2025-november-2026>`__ and ``rosdistro``.
        No pull requests for any ``kilted`` branch or targeting ``kilted/distribution.yaml`` in ``rosdistro`` repo will be merged.

    Fri. May 23, 2025 - General Availability
        Release announcement.
        `ROS 2 desktop packages <https://reps.openrobotics.org/rep-2001/#kilted-kaiju-may-2025-november-2026>`__ source freeze is lifted and ``rosdistro`` is reopened for Kilted pull requests.

.. [1] ``ros_base`` 变体的说明请参阅 `REP 2001（ros-base） <https://reps.openrobotics.org/rep-2001/#ros-base>`_。
.. [2] ``desktop`` 变体的说明请参阅 `REP 2001（desktop-variants） <https://reps.openrobotics.org/rep-2001/#desktop-variants>`_。
