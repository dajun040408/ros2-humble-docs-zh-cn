搭建机器人仿真（进阶）
======================

**目标：** 在机器人仿真中添加避障节点。

**教程级别：** 高级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

本教程将在第一部分 :doc:`基础 Webots 仿真 <./Setting-Up-Simulation-Webots-Basic>` 创建的功能包基础上继续扩展。目标是实现一个 ROS 2 节点，使用机器人的距离传感器检测障碍物并进行避障。本教程重点介绍如何通过 ``webots_ros2_driver`` 接口使用机器人设备。

前置条件
--------

本教程是第一部分的延续，必须先完成 :doc:`基础 Webots 仿真 <./Setting-Up-Simulation-Webots-Basic>`，创建自定义功能包和必要文件。

本教程兼容 ``webots_ros2`` 2023.1.0 和 Webots R2023b，以及后续版本。

任务
----

1. 更新 ``my_robot.urdf``
^^^^^^^^^^^^^^^^^^^^^^^^

如 :doc:`基础教程 <./Setting-Up-Simulation-Webots-Basic>` 所述，``webots_ros2_driver`` 包含多个插件，可以直接将大多数 Webots 设备接入 ROS 2。这些插件可以通过机器人 URDF 文件中的 ``<device>`` 标签加载。标签的 ``reference`` 属性应与 Webots 设备的 ``name`` 参数一致。

现有设备接口及其对应参数列表请参阅 `设备参考页面 <https://github.com/cyberbotics/webots_ros2/wiki/References-Devices>`_。

对于未在 URDF 文件中配置的可用设备，接口会自动创建对应接口，并使用 ROS 参数的默认值，例如 ``update rate``（更新频率）、``topic name``（话题名称）和 ``frame name``（坐标系名称）。

将 ``my_robot.urdf`` 的全部内容替换为以下文件：

.. tabs::

    .. group-tab:: Python

        .. literalinclude:: Code/my_robot_with_sensors_python.urdf
            :language: xml

    .. group-tab:: C++

        .. literalinclude:: Code/my_robot_with_sensors_cpp.urdf
            :language: xml

除了加载自定义插件之外，``webots_ros2_driver`` 还会解析引用 **DistanceSensor** 节点的 ``<device>`` 标签，并使用 ``<ros>`` 标签中的标准参数启用传感器以及设置其话题名称。

2. 创建用于避障的 ROS 节点
^^^^^^^^^^^^^^^^^^^^^^^^^^

.. tabs::

    .. group-tab:: Python

        机器人将使用一个标准 ROS 节点检测墙壁，并发送电机控制命令以避开障碍物。

        在 ``my_package/my_package/`` 目录中创建名为 ``obstacle_avoider.py`` 的文件，并写入以下代码：

        .. literalinclude:: Code/obstacle_avoider.py
            :language: python

        该节点会创建一个用于发布运动命令的发布者，并订阅传感器话题：

        .. literalinclude:: Code/obstacle_avoider.py
            :language: python
            :dedent: 8
            :lines: 14-17

        当左侧传感器收到测量值时，会将其保存到成员变量中：

        .. literalinclude:: Code/obstacle_avoider.py
            :language: python
            :dedent: 4
            :lines: 19-20

        当右侧传感器收到测量值时，节点会向 ``/cmd_vel`` 话题发布一条消息。``command_message`` 至少需要设置 ``linear.x`` 前进速度，以便在没有检测到障碍物时机器人能够继续移动。

        如果两个传感器中的任意一个检测到障碍物，``command_message`` 还会设置 ``angular.z`` 角速度，使机器人向右转动。

        .. literalinclude:: Code/obstacle_avoider.py
            :language: python
            :dedent: 4
            :lines: 22-32

    .. group-tab:: C++

        机器人将使用一个标准 ROS 节点检测墙壁，并发送电机控制命令以避开障碍物。

        在 ``my_package/include/my_package`` 目录中创建名为 ``ObstacleAvoider.hpp`` 的头文件，并写入以下代码：

        .. literalinclude:: Code/ObstacleAvoider.hpp
            :language: cpp

        在 ``my_package/src`` 目录中创建名为 ``ObstacleAvoider.cpp`` 的源文件，并写入以下代码：

        .. include:: ../../../../_internal/Rclcpp-Convenience-Header-Note.rst

        .. literalinclude:: Code/ObstacleAvoider.cpp
            :language: cpp

        该节点会创建一个用于发布运动命令的发布者，并订阅传感器话题：

        .. literalinclude:: Code/ObstacleAvoider.cpp
            :language: cpp
            :lines: 6-16

        当左侧传感器收到测量值时，会将其保存到成员变量中：

        .. literalinclude:: Code/ObstacleAvoider.cpp
            :language: cpp
            :lines: 19-22

        当右侧传感器收到测量值时，节点会向 ``/cmd_vel`` 话题发布一条消息。``command_message`` 至少需要设置 ``linear.x`` 前进速度，以便在没有检测到障碍物时机器人能够继续移动。

        如果两个传感器中的任意一个检测到障碍物，``command_message`` 还会设置 ``angular.z`` 角速度，使机器人向右转动。

        .. literalinclude:: Code/ObstacleAvoider.cpp
            :language: cpp
            :lines: 24-38

3. 更新其他文件
^^^^^^^^^^^^^^^

还需要修改另外两个文件，才能启动新创建的节点。

.. tabs::

    .. group-tab:: Python

        编辑 ``setup.py``，将其中的 ``console_scripts`` 替换为：

        .. literalinclude:: Code/setup_sensor.py
            :language: python
            :dedent: 8
            :lines: 24-27

        这样就会为 ``obstacle_avoider`` 节点添加入口点。

    .. group-tab:: C++

        编辑 ``CMakeLists.txt``，添加 ``obstacle_avoider`` 节点的编译和安装配置：

        .. literalinclude:: Code/CMakeLists_sensor.txt
            :language: cmake

然后打开 ``robot_launch.py``，并将其内容替换为：

.. literalinclude:: Code/robot_launch_sensor.py
    :language: python

这样就会创建一个 ``obstacle_avoider`` 节点，并将其添加到 ``LaunchDescription`` 中。

4. 测试避障代码
^^^^^^^^^^^^^^^

在 ROS 2 工作空间终端中启动仿真：

.. tabs::

    .. group-tab:: Linux

        在 ROS 2 工作空间终端中运行：

        .. code-block:: console

            $ colcon build
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

    .. group-tab:: Windows

        在 WSL 的 ROS 2 工作空间终端中运行：

        .. code-block:: console

            $ colcon build
            $ export WEBOTS_HOME=/mnt/c/Program\ Files/Webots
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

        请确保在 Webots 安装目录路径前使用 ``/mnt`` 前缀，以便从 WSL 访问 Windows 文件系统。

    .. group-tab:: macOS

        在宿主机终端（不是虚拟机终端）中，如果尚未启动本地服务器，请指定 Webots 安装目录（例如 ``/Applications/Webots.app``），并运行以下命令：

        .. code-block:: console

            $ export WEBOTS_HOME=/Applications/Webots.app
            $ python3 local_simulation_server.py

        注意：ROS 2 节点结束后，本地服务器仍会继续运行。每次启动新的仿真时，不需要重新启动该服务器。

        然后在 Linux 虚拟机的 ROS 2 工作空间终端中，构建并启动自定义功能包：

        .. code-block:: console

            $ cd ~/ros2_ws
            $ colcon build
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

机器人应该会向前移动，并在撞到墙壁之前顺时针转向。可以在 Webots 中按 ``Ctrl+F10``，或者打开 ``View`` 菜单，选择 ``Optional Rendering``，再启用 ``Show DistanceSensor Rays``，以显示机器人距离传感器的检测范围。

.. image:: Image/Robot_turning_clockwise.png

总结
----

本教程在基础仿真的基础上增加了一个避障 ROS 2 节点。该节点根据机器人距离传感器的测量值发布速度命令，使机器人能够检测墙壁并改变运动方向。

后续步骤
--------

你可以进一步改进插件，或者创建新的节点来改变机器人的行为。还可以实现一个 reset handler，使仿真通过 Webots 界面重置时，ROS 节点能够自动重新启动：

* :doc:`仿真重置处理器 <./Simulation-Reset-Handler>`。