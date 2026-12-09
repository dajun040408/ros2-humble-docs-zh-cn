.. _humble-release:

Humble Hawksbill（``humble``）
=============================

.. toctree::
   :hidden:

   Humble-Hawksbill-Complete-Changelog

.. contents:: 目录
   :depth: 2
   :local:

*Humble Hawksbill* 是 ROS 2 的第八个发行版。
以下内容概述了 Humble Hawksbill 相较上一发行版的重要变更和新功能。
如需查看自 Galactic 以来的全部变更，请参阅`完整变更日志 <Humble-Hawksbill-Complete-Changelog>`。

支持的平台
-------------------

Humble Hawksbill 根据 `平台支持等级 <../The-ROS2-Project/Platform-Support-Tiers>`_ 支持以下平台：

Tier 1 平台：

* Ubuntu 22.04（Jammy）：``amd64`` 和 ``arm64``
* Windows 10（Visual Studio 2019）：``amd64``

Tier 2 平台：

* RHEL 8: ``amd64``

Tier 3 平台：

* Ubuntu 20.04（Focal）：``amd64``
* macOS：``amd64``
* Debian Bullseye：``amd64``

目标平台：

+--------------+----------------------+---------------------+------------------+----------------------+------------+----------------------+------------------------------+
| 架构 | Ubuntu Jammy（22.04） | Windows 10（VS2019） | RHEL 8 | Ubuntu Focal（20.04） | macOS | Debian Bullseye（11） | OpenEmbedded / Yocto Project |
+==============+======================+=====================+==================+======================+============+======================+==============================+
| amd64        | Tier 1 [d][a][s]     | Tier 1 [a][s]       | Tier 2 [d][a][s] | Tier 3 [s]           | Tier 3 [s] | Tier 3 [s]           | Tier 3 [s]                   |
+--------------+----------------------+---------------------+------------------+----------------------+------------+----------------------+------------------------------+
| arm64        | Tier 1 [d][a][s]     |                     |                  | Tier 3 [s]           |            | Tier 3 [s]           | Tier 3 [s]                   |
+--------------+----------------------+---------------------+------------------+----------------------+------------+----------------------+------------------------------+
| arm32        | Tier 3 [s]           |                     |                  | Tier 3 [s]           |            | Tier 3 [s]           | Tier 3 [s]                   |
+--------------+----------------------+---------------------+------------------+----------------------+------------+----------------------+------------------------------+

以下标记表示各个平台可使用的软件交付方式。

\" \[d\] \"：对于提交到 rosdistro 的功能包，将为该平台提供发行版专用软件包（Debian、RPM 等）。

\" \[a\] \"：以每个平台一个二进制归档包的形式提供发行版，其中包含 Humble ROS 2 repos 文件[^11]中的所有功能包。

\" \[s\] \"：从源代码编译。

中间件实现支持：

+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| 中间件库 | 中间件提供方 | 支持等级 | 平台 | 架构 |
+==========================+=========================+===============+============================+===============================+
| rmw_fastrtps_cpp*        | eProsima Fast-DDS       | Tier 1        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_cyclonedds_cpp       | Eclipse Cyclone DDS     | Tier 1        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_connextdds           | RTI Connext             | Tier 1        | Ubuntu、Windows 和 macOS    | 除 arm64 外的所有架构           |
+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_fastrtps_dynamic_cpp | eProsima Fast-DDS       | Tier 2        | 所有平台                   | 所有架构                       |
+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+
| rmw_gurumdds_cpp         | GurumNetworks GurumDDS  | Tier 3        | Ubuntu 和 Windows           | 除 arm32 外的所有架构           |
+--------------------------+-------------------------+---------------+----------------------------+-------------------------------+


\" \* \" 表示默认的 RMW 实现。

中间件实现的支持等级取决于平台支持等级。例如，Tier 2 平台上的 Tier 1 中间件实现只能获得 Tier 2 支持。

最低语言要求：

- C++17
- Python 3.6

依赖项要求：

+------------------+-------------------+-----------------------------------------------------------------------------------------------------------+
|                  | 必需支持 | 推荐支持 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| 软件包 | Ubuntu | Windows | RHEL 8 | Ubuntu Focal | macOS** | Debian Bullseye | OpenEmbedded** |
|                  | Jammy | 10** | | | | | |
+==================+==========+========+========+==============+==========+==================+=====================================================+
| CMake            | 3.22.1   | 3.22.0 | 3.20.2 | 3.16.3       | 3.14.4   | 3.18.4           | 3.22.3 / 3.16.5***                                  |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| EmPY             | 3.3.4    | 3.3.2                                                                                                              |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Gazebo Classic   | 11.x.x*  | N/A    | N/A    | 11.0.0*      | 11.x.x   | 11.x.x*          | N/A                                                 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Gazebo (Ignition)| Fortress*| N/A    | N/A    | Fortress*    | Fortress*| Fortress*        | N/A                                                 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| NumPy            | 1.21.5   | 1.18.4 | 1.14.3 | 1.17.4       | 1.18.4   | 1.19.5           | N/A                                                 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Ogre             | 1.12.1*                                                                 | N/A                                                 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| OpenCV           | 4.5.4    | 3.4.6* | 3.4.6  | 4.2.0        | 4.2.0    | 4.5.1            | 4.1.0 / 3.2.0***                                    |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| OpenSSL          | 1.1.1l   | 1.1.1l | 1.1.1k | 1.1.1d       | 1.1.1f   | 1.1.1i           | 1.1.1d / 1.1.1b***                                  |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Python           | 3.10.4   | 3.8.3  | 3.6.8  | 3.8.0        | 3.8.2    | 3.9.1            | 3.8.2 / 3.7.5***                                    |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Qt               | 5.15.3   | 5.12.12| 5.15.2 | 5.12.5       | 5.12.3   | 5.15.2           | 5.14.1 / 5.12.5***                                  |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
|                             | **仅限 Linux**                                                                                                     |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| PCL              | 1.12.1   | N/A    | 1.11.1 | 1.10.0       | N/A      | 1.11.1           | 1.10.0                                              |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| **RMW DDS 中间件提供方**                                                                                                                 |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Cyclone DDS      | 0.9.x (Papillons)                                                                                                             |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Fast-DDS         | 2.6.x                                                                                                                         |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Connext DDS      | 6.0.1             | N/A    | 6.0.1                   | N/A                                                                    |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+
| Gurum DDS        | 2.7.x             | N/A    | 2.7.x        | N/A                                                                               |
+------------------+----------+--------+--------+--------------+----------+------------------+-----------------------------------------------------+

\" \* \" 表示该版本并非操作系统官方软件仓库中的上游版本，而是由 OSRF 或社区提供的软件包（在自定义仓库中构建和分发）。

\" \*\* \" 表示该依赖项可能发生多次版本变化，因为其软件包管理器会持续更新依赖项，且没有稳定的 API。

\" \*\*\* \" 表示 webOS OSE 提供了不同版本。

本文档仅记录 ROS 发行版首次发布时的依赖版本，之后不会随着依赖项升级而更新。因此，这些版本号代表最低基准版本。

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
------------

`安装 Humble Hawksbill <../../humble/Installation.html>`__

补丁版本 1 的变更（2022-11-23）
---------------------------------------

ros2topic
^^^^^^^^^

``builtin_interfaces.msg.Time`` 使用 ``now`` 关键字，``std_msgs.msg.Header`` 使用 ``auto`` 关键字
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
现在，``ros2 topic pub`` 可以通过 ``now`` 关键字将 ``builtin_interfaces.msg.Time`` 消息设置为当前时间。类似地，传入 ``auto`` 关键字时，会自动生成 ``std_msgs.msg.Header`` 消息。
该行为与 ROS 1 的 ``rostopic`` 一致（http://wiki.ros.org/ROS/YAMLCommandLine#Headers.2Ftimestamps）。

相关 PR：`ros2/ros2cli#751 <https://github.com/ros2/ros2cli/pull/751>`_

本次 ROS 2 发行版的新功能
----------------------------------

ament_cmake_gen_version_h
^^^^^^^^^^^^^^^^^^^^^^^^^

生成包含版本信息的 C/C++ 头文件
"""""""""""""""""""""""""""""""""""""""""""
``ament_cmake_gen_version_h`` 新增了一个 CMake 函数，用于生成包含功能包版本信息的头文件，详见 `ament/ament_cmake#377 <https://github.com/ament/ament_cmake/pull/377>`__。
以下是最简单的用法：

.. code-block:: CMake

    project(my_project)
    add_library(my_lib ...)
    ament_generate_version_header(my_lib)

该函数会从 ``package.xml`` 中读取版本信息并生成头文件，供链接到 ``my_lib`` 库的 target 使用。

包含该头文件的方式：

.. code-block:: C

    #include <my_project/version.h>

头文件的安装位置：

.. code-block:: cmake

    set(VERSION_HEADER ${CMAKE_INSTALL_PREFIX}/include/my_project/my_project/version.h)

launch
^^^^^^

在 group action 中限定环境变量作用域
""""""""""""""""""""""""""""""""""""""""""""""

与 launch 配置类似，现在环境变量的状态默认也限定在 group action 的作用域内。

例如，在以下启动文件中，执行的进程将输出 ``1``（在 Humble 之前会输出 ``2``）：

.. tabs::

   .. group-tab:: XML

    .. code-block:: xml

      <launch>
        <set_env name="FOO" value="1" />
        <group>
          <set_env name="FOO" value="2" />
        </group>
        <executable cmd="echo $FOO" output="screen" shell="true" />
      </launch>

   .. group-tab:: Python

      .. code-block:: python

        import launch
        import launch.actions

        def generate_launch_description():
            return launch.LaunchDescription([
                launch.actions.SetEnvironmentVariable(name='FOO', value='1'),
                launch.actions.GroupAction([
                    launch.actions.SetEnvironmentVariable(name='FOO', value='2'),
                ]),
                launch.actions.ExecuteProcess(cmd=['echo', '$FOO'], output='screen', shell=True),
            ])

如果希望关闭 launch 配置和环境变量的作用域限制，可以将 ``scoped`` 参数（或属性）设置为 ``false``。

相关 PR：`ros2/launch#601 <https://github.com/ros2/launch/pull/601>`_

launch_pytest
"""""""""""""

新增了一个软件包 ``launch_pytest``，作为 ``launch_testing`` 的替代方案。

``launch_pytest`` 是一个简单的 pytest 插件，提供 pytest fixtures，用于管理 launch service 的生命周期。

详情和示例请参阅`该软件包的 README <https://github.com/ros2/launch/tree/humble/launch_pytest>`_。

相关 PR：`ros2/launch#528 <https://github.com/ros2/launch/pull/528>`_

允许使用可调用对象匹配目标 action
"""""""""""""""""""""""""""""""""""""""""""""

以前，事件处理器需要接收目标 action 对象进行匹配；现在也可以接收可调用对象来执行匹配。

相关 PR：`ros2/launch#540 <https://github.com/ros2/launch/pull/540>`_

计算 Python 表达式时可以访问 math 模块
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

现在，在 ``PythonExpression`` 替换（``eval``）中可以使用 Python ``math`` 模块中的符号。
例如：

.. code-block:: xml

   <launch>
     <log message="$(eval 'ceil(pi)')" />
   </launch>

相关 PR：`ros2/launch#557 <https://github.com/ros2/launch/pull/557>`_

布尔替换
"""""""""""""""""""""

新增的替换项 ``NotSubstitution``、``AndSubstitution`` 和 ``OrSubstitution`` 提供了执行逻辑运算的便捷方式，例如：

.. code-block:: xml

   <launch>
     <let name="p" value="true" />
     <let name="q" value="false" />
     <group if="$(or $(var p) $(var q))">
       <log message="The first condition is true" />
     </group>
     <group unless="$(and $(var p) $(var q))">
       <log message="The second condition is false" />
     </group>
     <group if="$(not $(var q))">
       <log message="The third condition is true" />
     </group>
   </launch>

相关 PR：`ros2/launch#598 <https://github.com/ros2/launch/pull/598>`_

新增的 action
"""""""""""

* ``AppendEnvironmentVariable`` 将一个值追加到现有环境变量中。

  * 相关 PR：`ros2/launch#543 <https://github.com/ros2/launch/pull/543>`_

* ``ResetLaunchConfigurations`` 重置应用于 launch 配置的所有配置项。

  * 相关 PR：`ros2/launch#515 <https://github.com/ros2/launch/pull/515>`_

launch_ros
^^^^^^^^^^

向节点 action 传递 ROS 参数
"""""""""""""""""""""""""""""""""""""

现在可以直接提供 `ROS 专用节点参数 <../../How-To-Guides/Node-arguments>`，无需再通过带有 ``--ros-args`` 前缀的 ``args`` 参数传递：

.. tabs::

   .. group-tab:: XML

    .. code-block:: xml

      <launch>
        <node pkg="demo_nodes_cpp" exec="talker" ros_args="--log-level debug" />
      </launch>

   .. group-tab:: YAML

      .. code-block:: yaml

        launch:
        - node:
            pkg: demo_nodes_cpp
            exec: talker
            ros_args: '--log-level debug'

在 Python 启动文件中，``Node`` action 对应的参数为 ``ros_arguments``：

.. code-block:: python

  from launch import LaunchDescription
  import launch_ros.actions

  def generate_launch_description():
      return LaunchDescription([
          launch_ros.actions.Node(
              package='demo_nodes_cpp',
              executable='talker',
              ros_arguments=['--log-level', 'debug'],
          ),
      ])

相关 PR：`ros2/launch_ros#249 <https://github.com/ros2/launch_ros/pull/249>`_ 和 `ros2/launch_ros#253 <https://github.com/ros2/launch_ros/pull/253>`_。

前端支持可组合节点
"""""""""""""""""""""""""""""""""""""

现在可以从前端启动文件启动节点容器，并向容器中加载组件，例如：

.. tabs::

   .. group-tab:: XML

    .. code-block:: xml

       <launch>
         <node_container pkg="rclcpp_components" exec="component_container" name="my_container" namespace="">
           <composable_node pkg="composition" plugin="composition::Talker" name="talker" />
         </node_container>
         <load_composable_node target="my_container">
           <composable_node pkg="composition" plugin="composition::Listener" name="listener" />
         </load_composable_node>
       </launch>

   .. group-tab:: YAML

      .. code-block:: yaml

         launch:
           - node_container:
               pkg: rclcpp_components
               exec: component_container
               name: my_container
               namespace: ''
               composable_node:
                 - pkg: composition
                   plugin: composition::Talker
                   name: talker
           - load_composable_node:
               target: my_container
               composable_node:
                 - pkg: composition
                   plugin: composition::Listener
                   name: listener

相关 PR：`ros2/launch_ros#235 <https://github.com/ros2/launch_ros/pull/235>`_

参数替换
""""""""""""""""""""""

新增的 ``ParameterSubstitution`` 可以替换此前在 launch 中通过 ``SetParameter`` action 设置的参数值。
例如：

.. code-block:: xml

   <launch>
     <set_parameter name="foo" value="bar" />
     <log message="Parameter foo has value $(param foo)" />
   </launch>

相关 PR：`ros2/launch_ros#297 <https://github.com/ros2/launch_ros/pull/297>`_

新增的 action
"""""""""""

* ``RosTimer`` 的作用类似 launch 中的 ``TimerAction``，但它使用 ROS 时钟（因此可以使用仿真时间）。

  * 相关 PR：`ros2/launch_ros#244 <https://github.com/ros2/launch_ros/pull/244>`_ 和 `ros2/launch_ros#264 <https://github.com/ros2/launch_ros/pull/264>`_

* ``SetParametersFromFile`` 将 ROS 参数文件传递给启动文件中的所有节点（包括节点组件）。

  * 相关 PR：`ros2/launch_ros#260 <https://github.com/ros2/launch_ros/pull/260>`_ 和 `ros2/launch_ros#281 <https://github.com/ros2/launch_ros/pull/281>`_

SROS2 安全隔离区支持证书吊销列表
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

证书吊销列表（Certificate Revocation Lists，CRL）允许在证书到期之前吊销指定证书。从 Humble 开始，可以将 CRL 放入 SROS2 安全隔离区，并使其生效。使用示例请参阅 `SROS2 教程 <https://github.com/ros2/sros2/blob/humble/SROS2_Linux.md#certificate-revocation-lists>`__。

内容过滤话题
^^^^^^^^^^^^^^^^^^^^^^^

内容过滤话题支持更精细的订阅方式，订阅者可以声明自己不需要接收该话题下每个实例发布的所有数据值。当底层 RMW 实现支持此功能时，可以使用内容过滤话题请求基于内容的订阅。

.. list-table:: RMW 内容过滤话题支持情况
   :widths: 25 25

   * - rmw_fastrtps
     - 支持
   * - rmw_connextdds
     - supported
   * - rmw_cyclonedds
     - 不支持

更多信息请参阅 `content_filtering 示例 <https://github.com/ros2/examples/blob/humble/rclcpp/topics/minimal_subscriber/content_filtering.cpp>`_。

相关设计 PR：`ros2/design#282 <https://github.com/ros2/design/pull/282>`_。

ros2cli
^^^^^^^

``ros2 launch`` 新增 ``--launch-prefix`` 参数
""""""""""""""""""""""""""""""""""""""""""""""""""

该参数允许为启动文件中的所有可执行程序添加前缀，在许多调试场景中都很有用。更多信息请参阅相关 `Pull Request <https://github.com/ros2/launch_ros/pull/254>`__ 和 :ref:`教程 <launch-prefix-example>`。

此外，还新增了命令行选项 ``--launch-prefix-filter``，可以选择性地将 ``--launch-prefix`` 指定的前缀添加到可执行程序。更多信息请参阅该 `Pull Request <https://github.com/ros2/launch_ros/pull/261>`__。

``ros2 topic echo`` 新增 ``--flow-style`` 参数
"""""""""""""""""""""""""""""""""""""""""""""""""""

该参数允许用户强制以 YAML 的“流式（flow style）”格式输出话题数据。
不使用此选项时，``ros2 topic echo /tf_static`` 的输出可能如下所示：

.. code-block::

  transforms:
  - header:
      stamp:
        sec: 1651172841
        nanosec: 433705575
      frame_id: single_rrbot_link3
    child_frame_id: single_rrbot_camera_link
    transform:
      translation:
        x: 0.05
        y: 0.0
        z: 0.9
      rotation:
        x: 0.0
        y: 0.0
        z: 0.0
        w: 1.0

使用该选项后，输出将类似如下：

.. code-block::

  transforms: [{header: {stamp: {sec: 1651172841, nanosec: 433705575}, frame_id: single_rrbot_link3}, child_frame_id: single_rrbot_camera_link, transform: {translation: {x: 0.05, y: 0.0, z: 0.9}, rotation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}}]

更多信息请参阅 `PyYAML 文档 <https://pyyaml.docsforge.com/master/documentation/#dictionaries-without-nested-collections-are-not-dumped-correctly>`__。

``ros2 topic echo`` 可以根据消息内容过滤数据
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

该功能允许用户只输出符合指定 Python 表达式的话题数据。例如，使用以下参数时，只会输出以 ``foo`` 开头的字符串消息：

.. code-block::

   ros2 topic echo --filter 'm.data.startswith("foo")` /chatter

更多信息请参阅 `Pull Request <https://github.com/ros2/ros2cli/pull/654>`__。


rviz2
^^^^^

为任意三角形列表应用纹理
""""""""""""""""""""""""""""""""""""""""""

现在新增了`通过 UV 坐标为任意三角形列表应用 URI 指定纹理的能力 <https://github.com/ros2/rviz/pull/719>`__。
这样就可以从纹理贴图生成渐变效果，而不再局限于默认灰度显示，从而实现更复杂的 Marker 着色。
使用时，需要采用 ``visualization_msgs/Marker.msg``，并填写 ``texture_resource``、``texture``、``uv_coordinates`` 和 ``mesh_file`` 字段。更多信息请参阅 `此处 <https://github.com/ros2/common_interfaces/pull/153>`__。

.. image:: images/triangle_marker_with_gradient.png

可视化质量属性（包括惯性）
""""""""""""""""""""""""""""""""""""""""""""""""""""

此外，还新增了惯性可视化功能。要启用该功能，请在机器人模型下的“Mass Properties（质量属性）”中勾选“Inertia（惯性）”：

.. image:: images/rviz_mass_inertia.png

下面是惯性可视化的示例图。

.. image:: images/tb4_inertia.png

在 RViz 中可视化 YUV 图像
""""""""""""""""""""""""""""

现在可以直接在 RViz 中可视化 YUV 图像，无需先将其转换为 RGB。详情请参阅 `ros2/rviz#701 <https://github.com/ros2/rviz/pull/701>`__。

允许渲染距离超过 100 米的对象
"""""""""""""""""""""""""""""""""""""""

默认情况下，RViz 只渲染距离相机 100 米以内的对象。现在可以通过 RViz 相机插件中的新配置属性“Far Plane Distance（远裁剪面距离）”调整渲染距离。

.. image:: images/rviz2-far-plane-distance.png

更多信息请参阅 `ros2/rviz#849 <https://github.com/ros2/rviz/pull/849>`__。

相较 Galactic 发行版的变更
----------------------------------

C++ 头文件现在安装在子目录中
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在 Humble 之前的 ROS 2 发行版中，所有功能包的 C++ 头文件都安装在同一个 include 目录中。
例如，在 Galactic 中，目录结构如下（为简洁起见已省略部分内容）：

.. code::

    /opt/ros/galactic/include/
    ├── rcl
    │   ├── node.h
    ├── rclcpp
    │   ├── node.hpp


这种结构在使用 overlay 工作空间时可能导致严重问题：由于 include 目录的搜索顺序，程序很可能使用错误版本的头文件。问题详情请参阅 https://colcon.readthedocs.io/en/released/user/overriding-packages.html。

为解决这一问题，从 Humble 开始（以及后续所有 ROS 2 发行版），目录结构已调整为：

.. code::

    /opt/ros/humble/include
    ├── rcl
    │   └── rcl
    │       ├── node.h
    ├── rclcpp
    │   └── rclcpp
    │       ├── node.hpp

请注意，使用这些头文件的下游功能包*无需修改*；``#include <rclcpp/node.hpp>`` 的用法与以前完全相同。
不过，如果使用 IDE 自动查找 include 目录，可能需要将各个功能包独立的 include 目录添加到搜索路径中。

有关此变更及其原因的更多信息，请参阅 https://github.com/ros2/ros2/issues/1150。

common_interfaces
^^^^^^^^^^^^^^^^^

Marker 消息支持纹理和嵌入式网格
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

这两项新增功能既能利用标准消息以新的方式可视化数据，也能将这些数据记录到 rosbag 中。

**纹理（Textures）** 为 Marker 消息新增了三个字段：

.. code-block:: bash

   # Texture resource is a special URI that can either reference a texture file in
   # a format acceptable to (resource retriever)[https://index.ros.org/p/resource_retriever/]
   # or an embedded texture via a string matching the format:
   #   "embedded://texture_name"
   string texture_resource
   # An image to be loaded into the rendering engine as the texture for this marker.
   # This will be used iff texture_resource is set to embedded.
   sensor_msgs/CompressedImage texture
   # Location of each vertex within the texture; in the range: [0.0-1.0]
   UVCoordinate[] uv_coordinates

RViz 将通过嵌入式格式全面支持纹理渲染。

熟悉 ``mesh_resource`` 的用户应该也了解 ``resource_retriever``。它允许程序开发者选择从本地文件或网络文件加载数据。为了能够将所有数据记录到 rosbag 中，此次还加入了嵌入纹理图像的能力。

**网格（Meshes）** 也进行了类似修改，新增了嵌入原始 Mesh 文件的能力，以便记录数据。Meshfile 消息包含两个字段：

.. code-block:: bash

   # The filename is used for both debug purposes and to provide a file extension
   # for whatever parser is used.
   string filename

   # This stores the raw text of the mesh file.
   uint8[] data

目前，嵌入式 ``Meshfile`` 消息尚未在实现中得到支持。

相关 PR：`ros2/common_interfaces#153 <https://github.com/ros2/common_interfaces/pull/153>`_、`ros2/rviz#719 <https://github.com/ros2/rviz/pull/719>`_。

SolidPrimitive 新增 ``PRISM`` 类型
""""""""""""""""""""""""""""""""""""""

``SolidPrimitive`` 消息新增了 ``PRISM`` 类型及相应元数据。更多信息请参阅 `ros2/common_interfaces#167 <https://github.com/ros2/common_interfaces/pull/167>`_。

rmw
^^^

``struct`` 类型名称后缀从 ``_t`` 改为 ``_s``
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""

为了避免生成代码文档时，``struct`` 类型名称与其 ``typedef`` 别名之间发生名称重复错误，所有 ``struct`` 类型名称的后缀已从 ``_t`` 改为 ``_s``。
后缀为 ``_t`` 的别名仍然保留。
因此，只有使用完整 ``struct`` 类型说明符（例如 ``struct type_name_t``）的代码会受到这一破坏性变更影响。

更多详情请参阅 `ros2/rmw#313 <https://github.com/ros2/rmw/pull/313>`__。

rmw_connextdds
^^^^^^^^^^^^^^

默认使用 Connext 6
""""""""""""""""""""""""

Humble Hawksbill 默认使用 Connext 6.0.1 作为 ``rmw_connextdds`` 的 DDS 实现。
仍然可以让 ``rmw_connextdds`` 使用 Connext 5.3.1，但必须从源码重新构建。

rcl
^^^

``struct`` 类型名称后缀从 ``_t`` 改为 ``_s``
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""

为了避免生成代码文档时 ``struct`` 类型名称与其 ``typedef`` 别名之间发生名称重复错误，所有 ``struct`` 类型名称的后缀已从 ``_t`` 改为 ``_s``。
后缀为 ``_t`` 的别名仍然保留。
因此，只有使用完整 ``struct`` 类型说明符（例如 ``struct type_name_t``）的代码会受到这一破坏性变更影响。

更多详情请参阅 `ros2/rcl#932 <https://github.com/ros2/rcl/pull/932>`__。

新增 ROS_DISABLE_LOANED_MESSAGES 环境变量
""""""""""""""""""""""""""""""""""""""""""""""""""""""

该环境变量可用于禁用 loaned message（借用消息）支持，无论底层 RMW 是否支持该功能均可生效。详情请参阅 :doc:`配置零拷贝借用消息 <../How-To-Guides/Configure-ZeroCopy-loaned-messages>` 指南。

rclcpp
^^^^^^

发布者和订阅者支持类型适配
""""""""""""""""""""""""""""""""""""""""""""""""""""""

定义类型适配器后，发布者和订阅者可以直接使用自定义数据结构，从而减少开发者的额外工作以及潜在错误来源。
这在处理复杂数据类型时尤其有用，例如将 OpenCV 的 ``cv::Mat`` 转换为 ROS 的 ``sensor_msgs/msg/Image`` 类型。

以下示例展示了如何定义一个将 ``std_msgs::msg::String`` 转换为 ``std::string`` 的类型适配器：

.. code-block:: cpp

   template<>
   struct rclcpp::TypeAdapter<
      std::string,
      std_msgs::msg::String
   >
   {
     using is_specialized = std::true_type;
     using custom_type = std::string;
     using ros_message_type = std_msgs::msg::String;

     static
     void
     convert_to_ros_message(
       const custom_type & source,
       ros_message_type & destination)
     {
       destination.data = source;
     }

     static
     void
     convert_to_custom(
       const ros_message_type & source,
       custom_type & destination)
     {
       destination = source.data;
     }
   };

以下示例展示如何使用该类型适配器：

.. code-block:: cpp

   using MyAdaptedType = TypeAdapter<std::string, std_msgs::msg::String>;

   // Publish a std::string
   auto pub = node->create_publisher<MyAdaptedType>(...);
   std::string custom_msg = "My std::string"
   pub->publish(custom_msg);

   // Pass a std::string to a subscription's callback
   auto sub = node->create_subscription<MyAdaptedType>(
     "topic",
     10,
     [](const std::string & msg) {...});

更多信息请参阅 `发布者示例 <https://github.com/ros2/examples/blob/b83b18598b198b4a5ba44f9266c1bb39a393fa17/rclcpp/topics/minimal_publisher/member_function_with_type_adapter.cpp>`_、`订阅者示例 <https://github.com/ros2/examples/blob/b83b18598b198b4a5ba44f9266c1bb39a393fa17/rclcpp/topics/minimal_subscriber/member_function_with_type_adapter.cpp>`_，以及更复杂的 `演示 <https://github.com/ros2/demos/pull/482>`_。
详情请参阅 `REP 2007 <https://reps.openrobotics.org/rep-2007/>`_。

``Client::asnyc_send_request(request)`` 返回 ``std::future``，而不是 ``std::shared_future``
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

该变更由 `rclcpp#1734 <https://github.com/ros2/rclcpp/pull/1734>`_ 实现。
这是一项 API 破坏性变更，因为 ``std::future::get()`` 会从 future 中取出值。这意味着，如果第二次调用该方法，就会抛出异常。
``std::shared_future`` 不会出现这种情况，因为它的 ``get()`` 方法返回 ``const &``。
例如：

.. code-block:: cpp

    auto future = client->async_send_request(req);
    ...
    do_something_with_response(future.get());
    ...
    do_something_else_with_response(future.get());  // this will throw an exception now!!

应更新为：

.. code-block:: cpp

    auto future = client->async_send_request(req);
    ...
    auto response = future.get();
    do_something_with_response(response);
    ...
    do_something_else_with_response(response);

如果需要共享 future，可以使用 ``std::future::share()`` 方法。

``Publisher`` 新增 ``wait_for_all_acked`` 方法
""""""""""""""""""""""""""""""""""""""""""""""""""""

该新方法会阻塞，直到发布者队列中的所有消息都被匹配的订阅者确认，或者指定的超时时间到期。
该方法仅适用于 RELIABLE 发布者，因为在 Best Effort QoS 模式下不存在确认机制。
示例：

.. code-block:: cpp

    auto pub = node->create_publisher<std_msgs::msg::String>(...);
    ...
    pub->publish(my_msg);
    ...
    pub->wait_for_all_acked(); // or pub->wait_for_all_acked(timeout)

更完整的示例请参阅 `此处 <https://github.com/ros2/examples/blob/humble/rclcpp/topics/minimal_publisher/member_function_with_wait_for_all_acked.cpp>`__。

从 ``NodeBase`` 和 ``Node`` 类中移除 ``get_callback_groups`` 方法
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

现在使用 ``for_each_callback_group()`` 方法替代 ``get_callback_groups()``，以线程安全的方式访问 ``callback_groups_`` 向量。
``for_each_callback_group()`` 接收一个函数作为参数，遍历已存储的回调组，并对有效的回调组调用传入的函数。

详情请参阅此 `Pull Request <https://github.com/ros2/rclcpp/pull/1723>`_。

``Waitable`` 类的 ``add_to_wait_set`` 方法返回类型从 ``bool`` 改为 ``void``
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
此前，派生自 ``Waitable`` 并重写 ``add_to_wait_set`` 的类，在无法向 wait set 添加元素时会返回 false，因此调用方必须检查返回值并抛出或处理错误。
现在应直接在 ``add_to_wait_set`` 方法中处理错误，必要时抛出异常。如果没有发生错误，则无需返回任何内容。
因此，这一变更会影响下游对 ``Waitable`` 的使用，属于破坏性变更。

更多详情请参阅 `ros2/rclcpp#1612 <https://github.com/ros2/rclcpp/pull/1612>`__。

``NodeBaseInterface`` 类的 ``get_notify_guard_condition`` 方法返回类型发生变化
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
现在，``rclcpp`` 使用 ``GuardCondition`` 类封装 ``rcl_guard_condition_t``，因此 ``get_notify_guard_condition`` 返回对节点 ``rclcpp::GuardCondition`` 的引用。
因此，这一变更会影响下游对 ``NodeBaseInterface`` 和 ``NodeBase`` 的使用，属于破坏性变更。

更多详情请参阅 `ros2/rclcpp#1612 <https://github.com/ros2/rclcpp/pull/1612>`__。

``Clock`` 新增 ``sleep_until`` 和 ``sleep_for`` 方法
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
`ros2/rclcpp#1814 <https://github.com/ros2/rclcpp/pull/1814>`__ 和 `ros2/rclcpp#1828 <https://github.com/ros2/rclcpp/pull/1828>`__ 新增了两个方法，允许线程基于指定时钟休眠。
``Clock::sleep_until`` 会暂停当前线程，直到时钟达到指定时间。
``Clock::sleep_for`` 会暂停当前线程，直到时钟从调用该方法时起推进指定时长。
如果 ``Context`` 被关闭，这两个方法都会提前唤醒。

rclcpp_lifecycle
^^^^^^^^^^^^^^^^

发布者的激活和停用转换将自动触发
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

此前，用户需要重写 ``LifecycleNode::on_activate()`` 和 ``LifecycleNode::on_deactivate()``，并调用 ``LifecyclePublisher`` 中同名方法，才能真正触发状态转换。
现在，``LifecycleNode`` 为这些方法提供了默认实现，会自动完成上述操作。
请参阅 `此处 <https://github.com/ros2/demos/tree/humble/lifecycle>`__ 的 ``lifecycle_talker`` 节点实现。

rclpy
^^^^^

托管节点
"""""""""""""

rclpy 新增了对生命周期节点的支持。完整演示请参阅 `此处 <https://github.com/ros2/demos/tree/humble/lifecycle_py>`__。

``Publisher`` 新增 ``wait_for_all_acked`` 方法
""""""""""""""""""""""""""""""""""""""""""""""""""""

与 rclcpp 中新增的同名功能类似。

``Clock`` 新增 ``sleep_until`` 和 ``sleep_for`` 方法
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
`ros2/rclpy#858 <https://github.com/ros2/rclpy/pull/858>`__ 和 `ros2/rclpy#864 <https://github.com/ros2/rclpy/pull/864>`__ 新增了两个方法，允许线程基于指定时钟休眠。
``sleep_until`` 会暂停当前线程，直到时钟达到指定时间。
``sleep_for`` 会暂停当前线程，直到时钟从调用该方法时起推进指定时长。
如果 ``Context`` 被关闭，这两个方法都会提前唤醒。

ros1_bridge
^^^^^^^^^^^

由于 Ubuntu Jammy 及之后的版本没有官方 ROS 1 发行版，``ros1_bridge`` 现在兼容通过 Ubuntu 软件包安装的 ROS 1 版本。
有关在 Jammy 软件包环境中使用 ``ros1_bridge`` 的更多详情，请参阅 :doc:`操作指南 <../How-To-Guides/Using-ros1_bridge-Jammy-upstream>`。

ros2cli
^^^^^^^

``ros2`` 命令默认禁用输出缓冲
"""""""""""""""""""""""""""""""""""""""""""""""""""""

在此发行版之前，运行如下命令时：

.. code-block::

  ros2 echo /chatter | grep "Hello"

在输出缓冲区填满之前，不会打印任何数据。用户可以通过设置 ``PYTHONUNBUFFERED=1`` 绕过这一问题，但这种方式不够友好。

现在，所有 ``ros2`` 命令默认采用行缓冲，因此上述命令会在输出换行符后立即生效。如需禁用此行为并使用 Python 默认的缓冲规则，可以使用选项 ``--use-python-default-buffering``。
详情请参阅`原始 Issue <https://github.com/ros2/ros2cli/issues/595>`__ 和 `Pull Request <https://github.com/ros2/ros2cli/pull/659>`__。

使用 ``--times/--once/-1`` 时，``ros2 topic pub`` 会等待一个匹配的订阅者
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

使用 ``--times/--once/-1`` 标志时，``ros2 topic pub`` 会先等待找到一个匹配的订阅者，然后才开始发布。
这样可以避免 ros2cli 节点在发现匹配订阅者之前就开始发布，导致最初的部分消息丢失。使用 RELIABLE QoS 配置时，这种消息丢失尤其令人意外。

可以通过 ``-w/--wait-matching-subscriptions`` 标志配置开始发布前需要等待的匹配订阅者数量，例如：

.. code-block:: console

   $ ros2 topic pub -1 -w 3 /chatter std_msgs/msg/String "{data: 'foo'}"

该命令会等待三个匹配的订阅者出现后再开始发布。

``-w`` 也可以独立于 ``--times/--once/-1`` 使用；只有与这些选项组合时，其默认值才为 1，否则 ``-w`` 的默认值为 0。

更多详情请参阅 https://github.com/ros2/ros2cli/pull/642。

``ros2 param dump`` 的默认输出方式发生变化
""""""""""""""""""""""""""""""""""""""""""

  * dump 命令的 ``--print`` 选项已被`弃用 <https://github.com/ros2/ros2cli/pull/638>`_。

    现在默认会将输出打印到 stdout：

    .. code-block:: console

      $ ros2 param dump /my_node_name

  * dump 命令的 ``--output-dir`` 选项已被`弃用 <https://github.com/ros2/ros2cli/pull/638>`_。

    如需将参数转储到文件，请运行：

    .. code-block:: console

      $ ros2 param dump /my_node_name > my_node_name.yaml

``ros2 param set`` 现在支持更多 YAML 语法
"""""""""""""""""""""""""""""""""""""""""""""""

此前，尝试将类似 ``off`` 的字符串设置给字符串类型参数时会失败。
这是因为 ``ros2 param set`` 会将命令行参数解析为 YAML，而 YAML 会将 ``off`` 识别为布尔类型。
从 https://github.com/ros2/ros2cli/pull/684 开始，``ros2 param set`` 现在接受 YAML 转义标记 ``!!str off``，以确保该值被识别为字符串。

``ros2 pkg create`` 可以自动生成 LICENSE 文件
"""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

如果向 ``ros2 pkg create`` 传入 ``--license`` 标志，且指定的许可证属于已知许可证之一，那么该命令现在会自动在功能包根目录中生成 LICENSE 文件。
如需查看已知许可证列表，请运行 ``ros2 pkg create --license ? <package_name>``。
更多信息请参阅相关 `Pull Request <https://github.com/ros2/ros2cli/pull/650>`__。

robot_state_publisher
^^^^^^^^^^^^^^^^^^^^^

新增 ``frame_prefix`` 参数
""""""""""""""""""""""""""""""""
`ros/robot_state_publisher#159 <https://github.com/ros/robot_state_publisher/pull/159>`__ 新增了 ``frame_prefix`` 参数。
该参数是一个字符串，会添加到 ``robot_state_publisher`` 发布的所有 frame 名称之前。
与 ROS 1 原始 ``tf`` 库中的 ``tf_prefix`` 类似，该参数可用于多次发布同一机器人描述，并为每次发布指定不同的 frame 名称。

移除已弃用的 ``use_tf_static`` 参数
"""""""""""""""""""""""""""""""""""""""""""""""""

``robot_state_publisher`` 已移除弃用的 ``use_tf_static`` 参数。
这意味着静态变换将始终发布到 ``/tf_static`` 话题，并使用 ``transient_local`` QoS 发布。
这本来就是默认行为，也是 ``tf2_ros::TransformListener`` 类此前所期望的行为，因此大多数代码无需修改。
如果某些代码依赖 ``robot_state_publisher`` 定期向 ``/tf`` 发布静态变换，则必须更新为以 ``transient_local`` 订阅方式订阅 ``/tf_static``。


rosidl_cmake
^^^^^^^^^^^^

弃用 ``rosidl_target_interfaces()``
"""""""""""""""""""""""""""""""""""""""""""""

CMake 函数 ``rosidl_target_interfaces()`` 已被弃用，调用时现在会产生 CMake 警告。
如果用户希望在生成消息/服务/动作的同一个 ROS 功能包中使用这些接口，应改为调用 ``rosidl_get_typesupport_target()``，然后使用 ``target_link_libraries()`` 让 target 依赖该函数返回的 typesupport target。
更多详情请参阅 https://github.com/ros2/rosidl/pull/606；新函数的使用示例请参阅 https://github.com/ros2/demos/pull/529。


rviz2
^^^^^

* `提高了 3 字节像素格式的处理效率 <https://github.com/ros2/rviz/pull/743>`__
* `改变惯量计算方式，改用 ignition math 而不是 Ogre 数学库 <https://github.com/ros2/rviz/pull/751>`__。


geometry2
^^^^^^^^^

弃用 TF2Error::NO_ERROR 等枚举值
""""""""""""""""""""""""""""""""""""""

``tf2`` 库使用名为 ``TF2Error`` 的枚举返回错误。
其中一个枚举值名为 ``NO_ERROR``，但它与 Windows 上的一个宏冲突。
为解决此问题，``TF2Error`` 中新增了一组枚举值，名称均以 ``TF2`` 为前缀。
原有枚举值仍然可用，但现已弃用，使用时会打印弃用警告。
所有使用 ``TF2Error`` 枚举值的代码都应更新为使用新的 ``TF2`` 前缀错误值。
更多详情请参阅 https://github.com/ros2/geometry2/pull/349。

static_transform_publisher 使用更直观的命令行参数
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

以前，``static_transform_publisher`` 程序接收类似以下参数：``ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 1 foo bar``。
前三个数字表示平移量 x、y、z，接下来的四个数字表示四元数 x、y、z、w，最后两个参数表示父 frame ID 和子 frame ID。
虽然这种方式可用，但存在一些问题：

* 即使只想设置一个数值，用户也必须指定*所有*参数。
* 很难仅通过命令行判断它实际发布的内容。

为解决这两个问题，命令行处理方式改为使用标志参数；除了 ``--frame-id`` 和 ``--child-frame-id`` 之外，所有标志均为可选。
因此，上述命令可以简化为：``ros2 run tf2_ros static_transform_publisher --frame-id foo --child-frame-id bar``。
如果只想修改 x 方向的平移量，可以使用：``ros2 run tf2_ros static_transform_publisher --x 1.5 --frame-id foo --child-frame-id bar``。

本发行版仍允许使用旧式参数，但它们已被弃用，使用时会打印警告，并将在未来发行版中移除。
更多详情请参阅 https://github.com/ros2/geometry2/pull/392。

TransformListener 的 spin 线程不再执行节点回调
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

``tf2_ros::TransformListener`` 不再对传入的节点对象执行 spin。
相反，它会创建一个回调组，用于执行其内部创建实体的回调。
这意味着，如果创建 transform listener 时将参数 ``spin_thread=true``，就不能再依赖它执行你自己的回调。
必须在自己的节点上调用 ``spin`` 函数（例如 ``rclcpp::spin``），或将节点添加到自己的 executor 中。

相关 Pull Request：`geometry2#442 <https://github.com/ros2/geometry2/pull/442>`_

rosbag2
^^^^^^^

新增播放和录制控制功能
"""""""""""""""""""""""""""""""""""

新增了多个 Pull Request，以增强用户对 bag 播放过程的控制。
`Pull Request 931 <https://github.com/ros2/rosbag2/pull/931>`_ 增加了指定播放起始时间戳的能力。通过 `Pull Request 789 <https://github.com/ros2/rosbag2/pull/789>`_，现在还可以按指定时间间隔延迟开始播放。

此外，``rosbag2`` 还新增了播放过程中的控制方式。
`Pull Request 847 <https://github.com/ros2/rosbag2/pull/847>`_ 为终端播放增加了键盘控制功能，可以暂停、恢复播放以及播放下一条消息。通过 `Pull Request 905 <https://github.com/ros2/rosbag2/pull/905>`_ 和 `904 <https://github.com/ros2/rosbag2/pull/904>`_，还可以从暂停状态开始播放，方便用户启动播放后逐条检查消息，例如调试流水线时。
`Pull Request 836 <https://github.com/ros2/rosbag2/pull/836>`_ 增加了在 bag 中定位的接口，允许用户在播放期间移动到 bag 中的不同位置。

最后，`Pull Request 851 <https://github.com/ros2/rosbag2/pull/851>`_ 为录制功能增加了快照模式。该模式适用于事件记录：录制开始后先将数据填充到缓冲区，但只有在调用服务后才开始将数据写入磁盘。

突发模式播放
"""""""""""""""""""

实时播放 bag 数据是 bag 文件最常见的用途，但有时也需要尽可能快地读取 bag 中的数据。
通过 `Pull Request 977 <https://github.com/ros2/rosbag2/pull/977>`_，``rosbag2`` 新增了从 bag 中“突发”读取数据的能力。
在突发模式下，数据会以尽可能快的速度播放。这对于机器学习等应用很有用。

零拷贝播放
""""""""""""""""""

默认情况下，如果可以使用 loaned message，播放时就会以借用消息的方式发布消息。这有助于减少数据复制，因此在传输大数据时收益更明显。
`Pull Request 981 <https://github.com/ros2/rosbag2/pull/981>`_ 为播放功能新增了 ``--disable-loan-message`` 选项。

等待确认
""""""""""""""""""""""""""

该新选项会等待所有订阅者确认已发布的全部消息，或者等待指定的超时时间（单位为毫秒）到期后再终止播放。对于短时间内发送大尺寸消息的场景尤其有用。
此选项仅在发布者的 QoS 配置为 RELIABLE 时有效。
`Pull Request 951 <https://github.com/ros2/rosbag2/pull/951>`_ 为播放功能新增了 ``--wait-for-all-acked`` 选项。

Bag 编辑
"""""""""""

``rosbag2`` 正在逐步支持 bag 编辑，例如删除某个话题的所有消息，或将多个 bag 合并为一个 bag。
`Pull Request 921 <https://github.com/ros2/rosbag2/pull/921>`_ 新增了 bag 重写功能和 ``ros2 bag convert`` 子命令。

其他变更
"""""""""""""

`Pull Request 925 <https://github.com/ros2/rosbag2/pull/925>`_ 使 ``rosbag2`` 在录制时忽略“叶子话题”（没有发布者的话题）。这些话题将不再自动添加到 bag 中。

已知问题
------------

* 在 `Ubuntu 22.04 Jammy 主机上安装 ROS 2 <../../humble/Installation/Ubuntu-Install-Debians.html>`__ 时，安装 ROS 2 软件包之前必须先更新系统。
  尤其需要确保 ``systemd`` 和 ``udev`` 已更新到可用的最新版本，否则安装依赖 ``libudev1`` 的 ``ros-humble-desktop`` 时，可能导致系统关键软件包被卸载。
  详情请参阅 `ros2/ros2#1272 <https://github.com/ros2/ros2/issues/1272>`_ 和 `Launchpad #1974196 <https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1974196>`_。

* 当 ROS 2 apt 软件仓库可用时，Ubuntu 中的 ROS 1 软件包将无法安装。更多信息请参阅 :doc:`Ubuntu Jammy 上的 ros1_bridge <../How-To-Guides/Using-ros1_bridge-Jammy-upstream>` 文档。

* 一些主流 Linux 发行版开始修改 Python，使其将软件包安装到 ``/usr/local``，这会破坏 ``ament_package`` 的部分功能以及使用 ``colcon`` 的构建过程。
  尤其是在 Ubuntu Jammy 上通过 pip 安装 ``setuptools`` 时，会出现这一问题，因此不建议这样做。
  目前已有一个`建议解决方案 <https://github.com/colcon/colcon-core/pull/512>`_，但在广泛发布之前仍需进一步测试。

* 按大小或持续时间拆分的 ROS 2 bag 无法正确播放，目前只会播放最后录制的 bag。
  建议避免按大小或持续时间拆分 bag。
  详情请参阅 `ros2/rosbag2#966 <https://github.com/ros2/rosbag2/issues/966>`__。

发行时间线
----------------

    2022 年 3 月 21 日，星期一 - Alpha 阶段 + RMW 冻结
        对 ROS Base [1]_ 软件包进行初步测试和稳定化，并冻结 RMW 提供方软件包的 API 和功能。

    2022 年 4 月 4 日，星期一 - 冻结
        冻结 Rolling Ridley 中 ROS Base [1]_ 软件包的 API 和功能。
        此后只应发布缺陷修复版本。
        新软件包仍可独立发布。

    2022 年 4 月 18 日，星期一 - 分支
        从 Rolling Ridley 创建分支。
        重新开放 ``rosdistro``，接受面向 Rolling 的 ROS Base [1]_ 软件包 PR。
        Humble 开发从 ``ros-rolling-*`` 软件包切换到 ``ros-humble-*`` 软件包。

    2022 年 4 月 25 日，星期一 - Beta 阶段
        提供更新后的 ROS Desktop [2]_ 软件包。
        开始邀请社区进行全面测试。

    2022 年 5 月 16 日，星期一 - 发布候选版本（Release Candidate）
        构建发布候选软件包。
        提供更新后的 ROS Desktop [2]_ 软件包。

    2022 年 5 月 19 日，星期四 - 发行版冻结
        冻结 rosdistro。
        ``rosdistro`` 仓库中面向 Humble 的 PR 将不再合并（发行公告发布后重新开放）。

    2022 年 5 月 23 日，星期一 - 正式发布
        发布发行公告。
        重新开放 ``rosdistro`` 中面向 Humble 的 PR。

.. [1] ``ros_base`` 变体的说明参见 `REP 2001（ros-base） <https://reps.openrobotics.org/rep-2001/#ros-base>`_。
.. [2] ``desktop`` 变体的说明参见 `REP 2001（desktop-variants） <https://reps.openrobotics.org/rep-2001/#desktop-variants>`_。

平台交付方式
^^^^^^^^^^^^

平台支持表中的标记含义如下：

* ``[d]``：为提交到 rosdistro 的功能包提供发行版专用软件包，例如 Debian 或 RPM 软件包。
* ``[a]``：为该平台提供单个二进制归档包，其中包含 Humble ROS 2 仓库文件中列出的全部软件包。
* ``[s]``：支持从源码编译。

中间件实现支持
^^^^^^^^^^^^^^

下表列出 Humble 支持的 DDS/RMW 实现。实际支持等级还受目标平台支持等级约束。例如，某个中间件实现在 Tier 1 平台上属于 Tier 1，但在 Tier 2 平台上最多只能获得 Tier 2 支持。

.. list-table::
   :header-rows: 1

   * - RMW 库
     - 提供方
     - 支持等级
     - 平台
     - 架构
   * - ``rmw_fastrtps_cpp``（默认实现）
     - eProsima Fast-DDS
     - Tier 1
     - 所有平台
     - 所有架构
   * - ``rmw_cyclonedds_cpp``
     - Eclipse Cyclone DDS
     - Tier 1
     - 所有平台
     - 所有架构
   * - ``rmw_connextdds``
     - RTI Connext
     - Tier 1
     - Ubuntu、Windows、macOS
     - 除 arm64 外的所有架构
   * - ``rmw_fastrtps_dynamic_cpp``
     - eProsima Fast-DDS
     - Tier 2
     - 所有平台
     - 所有架构
   * - ``rmw_gurumdds_cpp``
     - GurumNetworks GurumDDS
     - Tier 3
     - Ubuntu、Windows
     - 除 arm32 外的所有架构

最低语言标准
^^^^^^^^^^^^

* C++17
* Python 3.6

依赖项版本要求
^^^^^^^^^^^^^^

以下版本信息来自 Humble 发布时的目标平台依赖基线。带星号的版本表示存在平台或发行版特定说明；OpenEmbedded/Yocto 一列中以斜杠分隔的版本分别对应不同配置。

.. list-table::
   :header-rows: 1

   * - 依赖项
     - Ubuntu 22.04
     - Windows 10
     - RHEL 8
     - Ubuntu 20.04
     - macOS
     - Debian 11
     - OpenEmbedded / Yocto
   * - CMake
     - 3.22.1
     - 3.22.0
     - 3.20.2
     - 3.16.3
     - 3.14.4
     - 3.18.4
     - 3.22.3 / 3.16.5
   * - EmPY
     - 3.3.4
     - 3.3.2
     -
     -
     -
     -
     -
   * - Gazebo Classic
     - 11.x.x*
     - N/A
     - N/A
     - 11.0.0*
     - 11.x.x
     - 11.x.x*
     - N/A
   * - Gazebo（Ignition）
     - Fortress*
     - N/A
     - N/A
     - Fortress*
     - Fortress*
     - Fortress*
     - N/A
   * - NumPy
     - 1.21.5
     - 1.18.4
     - 1.14.3
     - 1.17.4
     - 1.18.4
     - 1.19.5
     - N/A
   * - Ogre
     - 1.12.1*
     -
     -
     -
     -
     -
     - N/A
   * - OpenCV
     - 4.5.4
     - 3.4.6*
     - 3.4.6
     - 4.2.0
     - 4.2.0
     - 4.5.1
     - 4.1.0 / 3.2.0
   * - OpenSSL
     - 1.1.1l
     - 1.1.1l
     - 1.1.1k
     - 1.1.1d
     - 1.1.1f
     - 1.1.1i
     - 1.1.1d / 1.1.1b
   * - Python
     - 3.10.4
     - 3.8.3
     - 3.6.8
     - 3.8.0
     - 3.8.2
     - 3.9.1
     - 3.8.2 / 3.7.5
   * - Qt
     - 5.15.3
     - 5.12.12
     - 5.15.2
     - 5.12.5
     - 5.12.3
     - 5.15.2
     - 5.14.1 / 5.12.5
   * - PCL（仅 Linux）
     - 1.12.1
     - N/A
     - 1.11.1
     - 1.10.0
     - N/A
     - 1.11.1
     - 1.10.0

补丁版本 1（2022-11-23）
------------------------

ros2topic
^^^^^^^^^

``ros2 topic pub`` 新增 ``now`` 关键字，可将 ``builtin_interfaces.msg.Time`` 字段设置为当前时间；同时支持使用 ``auto`` 关键字自动生成 ``std_msgs.msg.Header``。该行为与 ROS 1 的 ``rostopic`` 保持一致。

相关变更：`ros2/ros2cli#751 <https://github.com/ros2/ros2cli/pull/751>`_。

本次发行版的新功能
------------------

ament_cmake_gen_version_h
^^^^^^^^^^^^^^^^^^^^^^^^^

新增 CMake 函数，用于生成包含功能包版本信息的 C/C++ 头文件。详情参阅 `ament/ament_cmake#377 <https://github.com/ament/ament_cmake/pull/377>`_。

launch
^^^^^^

* **组动作中的环境变量作用域：** 支持在 GroupAction 中限定环境变量的作用域，避免环境设置意外影响组外的节点。
* **launch_pytest：** 增强对目标动作的匹配能力，允许使用可调用对象匹配目标动作。
* **Python 表达式：** 在求值 Python 表达式时可以访问 ``math`` 模块。
* **布尔替换：** 新增布尔值替换能力。
* **新动作：** launch 框架增加了新的启动动作。

launch_ros
^^^^^^^^^^

* **向节点动作传递 ROS 参数：** 改进向 Node 启动动作传递 ROS 参数的方式。
* **可组合节点前端支持：** 启动文件前端增加对可组合节点的支持。
* **参数替换：** 支持参数值替换。
* **新动作：** 增加新的 ROS 启动动作。

SROS2
^^^^^

安全 enclave 增加对证书吊销列表（Certificate Revocation Lists，CRL）的支持。

Content Filtered Topics
^^^^^^^^^^^^^^^^^^^^^^^

新增内容过滤话题支持，可依据过滤表达式限制订阅者接收的数据。

ros2cli
^^^^^^^

* ``ros2 launch`` 新增 ``--launch-prefix`` 参数。
* ``ros2 topic echo`` 新增 ``--flow-style`` 参数。
* ``ros2 topic echo`` 支持根据消息内容过滤数据。

rviz2
^^^^^

* 支持为任意三角形列表应用纹理。
* 支持可视化质量属性，包括惯性信息。
* 支持在 RViz 中可视化 YUV 图像。
* 支持渲染尺寸大于 100 米的对象。

自 Galactic 以来的变更
----------------------

common_interfaces
^^^^^^^^^^^^^^^^^

* Marker 消息支持纹理和嵌入式网格。
* ``SolidPrimitive`` 新增 ``PRISM`` 类型。

rmw
^^^

``struct`` 类型名称后缀由 ``_t`` 改为 ``_s``。

rmw_connextdds
^^^^^^^^^^^^^^

默认使用 Connext 6。

rcl
^^^

* ``struct`` 类型名称后缀由 ``_t`` 改为 ``_s``。
* 新增 ``ROS_DISABLE_LOANED_MESSAGES`` 环境变量。

rclcpp
^^^^^^

* **发布者和订阅者支持类型适配（Type Adaptation）：** 允许发布者和订阅者在 ROS 消息类型与用户自定义类型之间进行适配。
* **异步客户端请求返回类型调整：** ``Client::async_send_request(request)`` 的返回类型由 ``std::shared_future`` 改为 ``std::future``。
* **发布者新增 ``wait_for_all_acked``：** 可等待所有订阅者确认已接收发布的消息。
* **移除节点接口中的 ``get_callback_groups``：** ``NodeBase`` 和 ``Node`` 类移除了该方法。
* **Waitable 接口调整：** ``Waitable::add_to_wait_set`` 的返回类型由 ``bool`` 改为 ``void``。派生类应在无法添加等待集元素时直接处理错误，必要时抛出异常。
* **GuardCondition 接口调整：** ``NodeBaseInterface`` 的 ``get_notify_guard_condition`` 现在返回 ``rclcpp::GuardCondition`` 引用。
* **Clock 新增休眠方法：** 新增 ``sleep_until`` 和 ``sleep_for``，允许线程依据指定时钟休眠；当 ``Context`` 关闭时，两者都会提前唤醒。

rclcpp_lifecycle
^^^^^^^^^^^^^^^^

生命周期发布者的激活（activate）和停用（deactivate）转换现在会自动触发。此前，用户需要重写 ``LifecycleNode::on_activate()`` 和 ``LifecycleNode::on_deactivate()``，并手动调用 ``LifecyclePublisher`` 中对应的方法。现在 ``LifecycleNode`` 提供了默认实现，会自动完成这些操作。可参考 `lifecycle_talker 示例 <https://github.com/ros2/demos/tree/humble/lifecycle>`_。

rclpy
^^^^^

* **托管节点：** rclpy 增加生命周期节点支持。完整示例参见 `lifecycle_py <https://github.com/ros2/demos/tree/humble/lifecycle_py>`_。
* **发布者新增 ``wait_for_all_acked``：** 与 rclcpp 中的对应功能类似。
* **Clock 新增 ``sleep_until`` 和 ``sleep_for``：** 允许线程依据指定时钟休眠；当 ``Context`` 关闭时会提前唤醒。相关变更：`ros2/rclpy#858 <https://github.com/ros2/rclpy/pull/858>`_、`ros2/rclpy#864 <https://github.com/ros2/rclpy/pull/864>`_。

ros1_bridge
^^^^^^^^^^^

由于 Ubuntu Jammy 及后续版本没有官方 ROS 1 发行版，``ros1_bridge`` 现在兼容 Ubuntu 软件仓库提供的 ROS 1 软件包。详情参阅 :doc:`在 Ubuntu Jammy 上使用 ros1_bridge <../How-To-Guides/Using-ros1_bridge-Jammy-upstream>`。

ros2cli
^^^^^^^

* **默认关闭输出缓冲：** 所有 ``ros2`` 命令现在默认采用行缓冲。此前，类似 ``ros2 topic echo /chatter | grep "Hello"`` 的命令可能要等到输出缓冲区填满后才显示数据。现在只要输出换行，数据就会立即显示。如需恢复 Python 默认缓冲行为，可使用 ``--use-python-default-buffering``。详情参阅 `ros2cli#595 <https://github.com/ros2/ros2cli/issues/595>`_ 和 `ros2cli#659 <https://github.com/ros2/ros2cli/pull/659>`_。
* **一次性发布等待匹配订阅者：** 使用 ``--times``、``--once`` 或 ``-1`` 时，``ros2 topic pub`` 会在发现一个匹配订阅者后才开始发布，避免订阅者尚未发现时丢失最初消息。可通过 ``-w/--wait-matching-subscriptions`` 指定等待的订阅者数量。例如：

.. code-block:: console

   $ ros2 topic pub -1 -w 3 /chatter std_msgs/msg/String "{data: 'foo'}"

  上述命令会等待三个匹配订阅者后再开始发布。单独使用 ``-w`` 也有效，但与 ``--times/--once/-1`` 组合时默认等待一个订阅者，否则默认值为零。
* **``ros2 param dump`` 默认输出变化：** ``--print`` 和 ``--output-dir`` 选项已弃用。默认情况下，参数会输出到标准输出；如需保存到文件，可使用重定向：

.. code-block:: console

   $ ros2 param dump /my_node_name > my_node_name.yaml

* **``ros2 param set`` 支持更多 YAML 语法：** 现在可以使用 YAML 转义形式 ``!!str off``，确保 ``off`` 等值按字符串处理，而不是被 YAML 解释为布尔值。详情参阅 `ros2cli#684 <https://github.com/ros2/ros2cli/pull/684>`_。
* **``ros2 pkg create`` 自动生成 LICENSE：** 如果使用 ``--license`` 指定已知许可证，命令会在功能包根目录自动生成 LICENSE 文件。可运行 ``ros2 pkg create --license ? <package_name>`` 查看已知许可证列表。详情参阅 `ros2cli#650 <https://github.com/ros2/ros2cli/pull/650>`_。

robot_state_publisher
^^^^^^^^^^^^^^^^^^^^^

* **新增 ``frame_prefix`` 参数：** 该字符串会添加到 ``robot_state_publisher`` 发布的所有坐标系名称前面。类似 ROS 1 ``tf`` 库中的 ``tf_prefix``，可用于以不同坐标系名称多次发布同一机器人描述。相关变更：`robot_state_publisher#159 <https://github.com/ros/robot_state_publisher/pull/159>`_。
* **移除已弃用的 ``use_tf_static`` 参数：** 静态变换现在始终发布到 ``/tf_static`` 话题，并使用 ``transient_local`` QoS。这是原有默认行为，也是 ``tf2_ros::TransformListener`` 预期的行为。若代码依赖 ``robot_state_publisher`` 周期性向 ``/tf`` 发布静态变换，则需要改为使用 ``transient_local`` 订阅 ``/tf_static``。

rosidl_cmake
^^^^^^^^^^^^

``rosidl_target_interfaces()`` CMake 函数已弃用，调用时会产生 CMake 警告。如果需要在生成消息、服务或动作的同一 ROS 功能包中使用这些接口，应改用 ``rosidl_get_typesupport_target()`` 获取 typesupport target，再通过 ``target_link_libraries()`` 建立依赖。详情参阅 `rosidl#606 <https://github.com/ros2/rosidl/pull/606>`_ 和 `demos#529 <https://github.com/ros2/demos/pull/529>`_。

rviz2
^^^^^

* 提高了 3 字节像素格式的处理效率：`rviz#743 <https://github.com/ros2/rviz/pull/743>`_。
* 惯性计算改用 Ignition Math，而不再使用 Ogre 数学库：`rviz#751 <https://github.com/ros2/rviz/pull/751>`_。

geometry2
^^^^^^^^^

* **弃用 ``TF2Error::NO_ERROR`` 等枚举值：** ``NO_ERROR`` 与 Windows 宏发生名称冲突，因此新增带 ``TF2`` 前缀的枚举值。旧枚举仍可使用，但已弃用，使用时会产生弃用警告。应将代码更新为带 ``TF2`` 前缀的新枚举值。详情参阅 `geometry2#349 <https://github.com/ros2/geometry2/pull/349>`_。
* **静态变换发布器命令行参数更直观：** ``static_transform_publisher`` 改用命名参数。除 ``--frame-id`` 和 ``--child-frame-id`` 外，其他参数均为可选。例如，原先需要提供完整位置和四元数参数的命令，现在可以简化为 ``ros2 run tf2_ros static_transform_publisher --frame-id foo --child-frame-id bar``；只修改 x 平移量时可使用 ``--x 1.5``。旧式位置参数在 Humble 中仍可使用，但已弃用，后续发行版将移除。详情参阅 `geometry2#392 <https://github.com/ros2/geometry2/pull/392>`_。
* **TransformListener 的 spin 线程不再执行节点回调：** ``tf2_ros::TransformListener`` 不再对传入节点对象执行 spin，而是创建回调组来执行其内部实体的回调。如果创建监听器时设置 ``spin_thread=true``，不能再依赖该线程执行用户自己的回调；必须对节点调用 ``spin``（例如 ``rclcpp::spin``），或将节点添加到自己的执行器。相关变更：`geometry2#442 <https://github.com/ros2/geometry2/pull/442>`_。

rosbag2
^^^^^^^

* **播放和录制控制增强：** 支持指定播放起始时间（`rosbag2#931 <https://github.com/ros2/rosbag2/pull/931>`_）、延迟开始播放（`rosbag2#789 <https://github.com/ros2/rosbag2/pull/789>`_）、在终端中暂停/恢复/播放下一条消息（`rosbag2#847 <https://github.com/ros2/rosbag2/pull/847>`_），以及以暂停状态启动播放（`rosbag2#905 <https://github.com/ros2/rosbag2/pull/905>`_、`rosbag2#904 <https://github.com/ros2/rosbag2/pull/904>`_）。此外还增加了在播放过程中定位 bag 文件位置的接口（`rosbag2#836 <https://github.com/ros2/rosbag2/pull/836>`_）。
* **快照录制模式：** 新增适用于事件记录的 snapshot 模式。录制开始后先填充缓冲区，只有在调用服务后才真正写入磁盘。详情参阅 `rosbag2#851 <https://github.com/ros2/rosbag2/pull/851>`_。
* **突发模式播放：** 除实时播放外，现在可以尽可能快地播放 bag 中的数据，适用于机器学习等需要快速处理数据的场景。详情参阅 `rosbag2#977 <https://github.com/ros2/rosbag2/pull/977>`_。
* **零拷贝播放：** 默认情况下，如果可以使用 loaned message，播放时会以 loaned message 形式发布，以减少大消息传输时的数据复制。新增 ``--disable-loan-message`` 选项用于禁用该行为。详情参阅 `rosbag2#981 <https://github.com/ros2/rosbag2/pull/981>`_。
* **等待确认：** 新增 ``--wait-for-all-acked`` 选项，在播放结束前等待所有订阅者确认已接收消息，或等待超时。该选项仅在发布者 QoS 为 RELIABLE 时有效，特别适用于短时间发送大量大尺寸消息的场景。详情参阅 `rosbag2#951 <https://github.com/ros2/rosbag2/pull/951>`_。
* **Bag 编辑：** 新增 bag 重写能力和 ``ros2 bag convert`` 命令，为删除指定话题消息、合并多个 bag 等编辑操作奠定基础。详情参阅 `rosbag2#921 <https://github.com/ros2/rosbag2/pull/921>`_。
* **其他变化：** 录制时忽略没有发布者的叶子话题，不再自动将这些话题加入 bag。详情参阅 `rosbag2#925 <https://github.com/ros2/rosbag2/pull/925>`_。

已知问题
--------

* **Ubuntu 22.04 安装注意事项：** 在 Ubuntu 22.04 Jammy 主机上安装 ROS 2 前，应先更新系统，尤其要确保 ``systemd`` 和 ``udev`` 已更新到可用的最新版本。否则，安装依赖 ``libudev1`` 的 ``ros-humble-desktop`` 时，可能导致系统关键软件包被移除。详情参阅 `ros2#1272 <https://github.com/ros2/ros2/issues/1272>`_ 和 `Launchpad #1974196 <https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1974196>`_。
* **ROS 1 软件包安装限制：** 当 ROS 2 apt 仓库可用时，Ubuntu 中的 ROS 1 软件包可能无法安装。详情参阅 :doc:`Ubuntu Jammy 上的 ros1_bridge 指南 <../How-To-Guides/Using-ros1_bridge-Jammy-upstream>`。
* **Python 软件包安装路径问题：** 部分 Linux 发行版开始修改 Python，使软件包安装到 ``/usr/local``，这会破坏 ``ament_package`` 的部分功能以及 ``colcon`` 构建。特别是在 Ubuntu Jammy 上通过 pip 安装 ``setuptools`` 时可能出现该问题，因此不建议这样做。当前已有 `拟议解决方案 <https://github.com/colcon/colcon-core/pull/512>`_，但在广泛发布前仍需进一步测试。
* **分割 bag 播放问题：** 按大小或持续时间分割的 ROS 2 bag 不能正确播放，当前只会播放最后录制的 bag。建议避免按大小或持续时间拆分 bag。详情参阅 `rosbag2#966 <https://github.com/ros2/rosbag2/issues/966>`_。

发行时间线
----------

* **2022 年 3 月 21 日，星期一：Alpha + RMW 冻结。** 对 ROS Base 软件包进行初步测试和稳定化，并冻结 RMW 提供方软件包的 API 和功能。
* **2022 年 4 月 4 日，星期一：冻结。** 冻结 Rolling Ridley 中 ROS Base 软件包的 API 和功能。此后只应发布缺陷修复；新功能包仍可独立发布。
* **2022 年 4 月 18 日，星期一：分支。** 从 Rolling Ridley 创建 Humble 分支；重新开放 rosdistro 中 ROS Base 软件包面向 Rolling 的 PR。Humble 开发从 ``ros-rolling-*`` 软件包切换到 ``ros-humble-*`` 软件包。
* **2022 年 4 月 25 日，星期一：Beta。** 提供更新后的 ROS Desktop 软件包，并开始征集广泛测试。
* **2022 年 5 月 16 日，星期一：Release Candidate。** 构建候选发布软件包，并提供更新后的 ROS Desktop 软件包。
* **2022 年 5 月 19 日，星期四：发行版冻结。** 冻结 rosdistro；在 ROS 2 正式发布公告之前，不再合并面向 Humble 的 rosdistro PR。
* **2022 年 5 月 23 日，星期一：正式发布（General Availability）。** 发布公告，并重新开放 rosdistro 中面向 Humble 的 PR。

.. [1] ``ros_base`` 变体参见 `REP 2001（ros-base） <https://reps.openrobotics.org/rep-2001/#ros-base>`_。
.. [2] ``desktop`` 变体参见 `REP 2001（desktop-variants） <https://reps.openrobotics.org/rep-2001/#desktop-variants>`_。
