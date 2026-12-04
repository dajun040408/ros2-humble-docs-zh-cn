搭建机器人仿真（Gazebo）
========================

**目标：** 使用 Gazebo 和 ROS 2 启动仿真。

**教程级别：** 高级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

前置条件
--------

首先需要安装 ROS 2 和 Gazebo。可以选择以下方式：

* 通过 deb 软件包安装。可用版本请参阅`版本对照表 <https://github.com/gazebosim/ros_gz>`_。
* 从源码编译：
  * :doc:`ROS 2 安装说明 <../../../../Installation>`。
  * `Gazebo 安装说明 <https://gazebosim.org/docs>`_。

任务
----

1. 启动仿真
^^^^^^^^^^^

本演示将在 Gazebo 中模拟一台简单的差速驱动机器人。使用 Gazebo 示例中的 `visualize_lidar.sdf <https://github.com/gazebosim/gz-sim/blob/main/examples/worlds/visualize_lidar.sdf>`_ 世界文件。

`ROS REP-2000 <https://reps.openrobotics.org/rep-2000/>`_ 规定了每个 ROS 发行版默认使用的 Gazebo 版本。请确认当前安装的 Gazebo 版本与 ROS 发行版兼容。

在终端中运行：

.. code-block:: console

    $ ign gazebo -v 4 -r visualize_lidar.sdf

.. image:: Image/gazebo_diff_drive.png

仿真运行后，可以使用 ign 命令行工具查看 Gazebo 提供的话题：

.. code-block:: console

    $ ign topic -l
    /clock
    /gazebo/resource_paths
    /gui/camera/pose
    /gui/record_video/stats
    /model/vehicle_blue/odometry
    /model/vehicle_blue/tf
    /stats
    /world/visualize_lidar_world/clock
    /world/visualize_lidar_world/dynamic_pose/info
    /world/visualize_lidar_world/pose/info
    /world/visualize_lidar_world/scene/deletion
    /world/visualize_lidar_world/scene/info
    /world/visualize_lidar_world/state
    /world/visualize_lidar_world/stats

由于尚未启动 ROS 2 节点，运行 ros2 topic list 时不应看到机器人话题：

.. code-block:: console

    $ ros2 topic list
    /parameter_events
    /rosout

2. 配置 ROS 2
^^^^^^^^^^^^^

要让仿真与 ROS 2 通信，需要使用 ros_gz_bridge 软件包。该软件包提供网络桥接，使 ROS 2 与 Gazebo Transport 之间能够交换消息。

安装桥接软件包：

.. code-block:: console

    $ sudo apt-get install ros-{DISTRO}-ros-ign-bridge

现在可以启动 ROS 与 Gazebo 之间的桥接。本例为 /model/vehicle_blue/cmd_vel 话题创建桥接：

.. code-block:: console

    $ source /opt/ros/{DISTRO}/setup.bash
    $ ros2 run ros_gz_bridge parameter_bridge /model/vehicle_blue/cmd_vel@geometry_msgs/msg/Twist]ignition.msgs.Twist

更多详情请参阅`ros_gz_bridge README <https://github.com/gazebosim/ros_gz/tree/ros2/ros_gz_bridge>`_。

桥接启动后，就可以从 ROS 2 向 Gazebo 发送机器人速度命令。
桥接启动后，机器人就可以接收运动命令。有两种方式可以控制机器人：

* 使用 ``ros2 topic pub`` 向话题发送命令。

  .. tabs::

     .. group-tab:: Linux

        .. code-block:: console

           $ ros2 topic pub /model/vehicle_blue/cmd_vel geometry_msgs/Twist "linear: { x: 0.1 }"

* 使用 ``teleop_twist_keyboard`` 功能包。该节点会读取键盘按键，并将其发布为 Twist 消息。安装命令如下：

  .. tabs::

     .. group-tab:: Linux

        .. code-block:: console

           $ sudo apt-get install ros-{DISTRO}-teleop-twist-keyboard

``teleop_twist_keyboard`` 默认向 ``/cmd_vel`` 话题发布 Twist 消息。可以通过 remap 将该话题重映射到桥接使用的话题：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ source /opt/ros/{DISTRO}/setup.bash
         $ ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/model/vehicle_blue/cmd_vel

该节点会读取键盘按键，并将其发布为 Twist 消息。使用美国键盘布局时效果最佳。终端中的按键布局和说明如下：

.. code-block:: text

   移动控制：
      u    i    o
      j    k    l
      m    ,    .

   全向模式（横向移动），按住 Shift：
      U    I    O
      J    K    L
      M    <    >

   t：向上（+z）
   b：向下（-z）
   其他按键：停止

   q/z：最大速度增加/降低 10%
   w/x：仅线速度增加/降低 10%
   e/c：仅角速度增加/降低 10%

   Ctrl+C：退出

   当前速度示例：speed 0.5，turn 1.0

3. 在 ROS 2 中可视化激光雷达数据
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

差速驱动机器人还配备了一个激光雷达。若要将 Gazebo 生成的数据发送到 ROS 2，需要再启动一个桥接。

本例中，激光雷达数据由 Gazebo Transport 的 ``/lidar2`` 话题提供。通过桥接时的 remap，将该数据映射到 ROS 2 的 ``/laser_scan`` 话题：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ source /opt/ros/{DISTRO}/setup.bash
         $ ros2 run ros_gz_bridge parameter_bridge /lidar2@sensor_msgs/msg/LaserScan[ignition.msgs.LaserScan --ros-args -r /lidar2:=/laser_scan

要在 ROS 2 中查看激光雷达数据，可以使用 RViz2：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ source /opt/ros/{DISTRO}/setup.bash
         $ rviz2

然后配置 RViz2 的 ``Fixed Frame``（固定坐标系）：

.. image:: Image/fixed_frame.png

接着点击 Add 按钮，添加用于显示激光雷达数据的 Display：

.. image:: Image/add_lidar.png

现在应该可以在 RViz2 中看到激光雷达数据：

.. image:: Image/rviz2.png

总结
----

本教程介绍了如何使用 Gazebo 启动机器人仿真，如何为执行器和传感器启动桥接，如何可视化传感器数据，以及如何控制差速驱动机器人。