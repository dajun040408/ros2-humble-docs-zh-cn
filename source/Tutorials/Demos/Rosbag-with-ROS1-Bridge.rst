.. redirect-from::

    Rosbag-with-ROS1-Bridge
    Tutorials/Rosbag-with-ROS1-Bridge

使用 ROS 1 bridge 录制和回放 rosbag 数据
======================================================================

本教程是 *ROS 1 与 ROS 2 之间的通信桥接* 演示的后续内容，相关演示可参阅 `here <https://github.com/ros2/ros1_bridge/blob/master/README.md>`__, 以下内容假设你已经完成该教程。

本示例所需的 ros1_bridge 可以按照以下说明从源码构建： :doc:`source <../../How-To-Guides/Using-ros1_bridge-Jammy-upstream>` for these examples.

下面将介绍一系列补充示例，与前述 *ROS 1 与 ROS 2 之间的通信桥接* 演示末尾的示例类似。

使用 rosbag 和 ROS 1 Bridge 录制话题数据
-------------------------------------------------

在本示例中，我们将使用 ROS 2 自带的 ``cam2image`` 演示程序和一个 Python 脚本，模拟类似 TurtleBot 的简单机器人传感器数据，然后将数据桥接到 ROS 1，并使用 rosbag 进行录制。

首先，在一个新的终端中运行 ROS 1 的 ``roscore``：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ . /opt/ros/kinetic/setup.bash
         $ roscore

   .. group-tab:: macOS

      .. code-block:: console

         $ . ~/ros_catkin_ws/install_isolated/setup.bash
         $ rocore

然后，在另一个终端中使用 ``--bridge-all-topics`` 选项运行 ROS 1 与 ROS 2 的 ``dynamic_bridge``（这样就可以通过 ``rostopic list`` 查看所有话题）：

.. note::

   如果从源码安装了 ros1_bridge，请相应调整 setup 文件的路径：
   ``. <workspace-with-bridge>/install/setup.bash``.

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

        $ . /opt/ros/kinetic/setup.bash
        $ . /opt/ros/ardent/setup.bash
        $ export ROS_MASTER_URI=http://localhost:11311
        $ ros2 run ros1_bridge dynamic_bridge --bridge-all-topics

   .. group-tab:: macOS

      .. code-block:: console

        $ . ~/ros_catkin_ws/install_isolated/setup.bash
        $ . /opt/ros/ardent/setup.bash
        $ export ROS_MASTER_URI=http://localhost:11311
        $ ros2 run ros1_bridge dynamic_bridge --bridge-all-topics


----

现在可以启动用于模拟 TurtleBot 类机器人的 ROS 2 程序。
首先，使用 ``-b`` 选项运行 ``cam2image`` 程序，这样就不需要实际摄像头也能运行。
在另一个终端中执行：

.. code-block:: console

   $ . /opt/ros/ardent/setup.bash
   $ ros2 run image_tools cam2image -- -b

TODO：使用带命名空间的话题名称

接下来，运行一个简单的 Python 脚本，模拟 Kobuki 底盘的 ``odom`` 和 ``imu_data`` 话题。
对于 IMU 数据，更准确的话题名称应为 ``~sensors/imu_data``，但当时 ROS 2 尚未支持命名空间（该功能计划后续提供）。
将以下脚本保存为 ``emulate_kobuki_node.py``：

.. code-block:: python

   #!/usr/bin/env python3

   import sys
   import time

   import rclpy

   from nav_msgs.msg import Odometry
   from sensor_msgs.msg import Imu

   def main():
       rclpy.init(args=sys.argv)

       node = rclpy.create_node('emulate_kobuki_node')

       imu_publisher = node.create_publisher(Imu, 'imu_data')
       odom_publisher = node.create_publisher(Odometry, 'odom')

       imu_msg = Imu()
       odom_msg = Odometry()
       counter = 0
       while True:
           counter += 1
           now = time.time()
           if (counter % 50) == 0:
               odom_msg.header.stamp.sec = int(now)
               odom_msg.header.stamp.nanosec = int(now * 1e9) % 1000000000
               odom_publisher.publish(odom_msg)
           if (counter % 100) == 0:
               imu_msg.header.stamp.sec = int(now)
               imu_msg.header.stamp.nanosec = int(now * 1e9) % 1000000000
               imu_publisher.publish(imu_msg)
               counter = 0
           time.sleep(0.001)


   if __name__ == '__main__':
       sys.exit(main())

在一个新的 ROS 2 终端中运行该 Python 脚本：

.. code-block:: console

   $ . /opt/ros/ardent/setup.bash
   $ python3 emulate_kobuki_node.py

.. note::

   如果从源码构建 ROS 2，请相应调整 setup 文件的路径： ``<workspace-with-bridge>/install/setup.bash``.

----

现在，所有数据源和动态桥接节点都已运行，可以在新的 ROS 1 终端中查看可用话题：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

       $ . /opt/ros/kinetic/setup.bash
       $ rostopic list
       /image
       /imu_data
       /odom
       /rosout
       /rosout_agg

   .. group-tab:: macOS

      .. code-block:: console

       $ . ~/ros_catkin_ws/install_isolated/setup.bash
       $ rostopic list
       /image
       /imu_data
       /odom
       /rosout
       /rosout_agg

现在可以在同一个终端中使用 ``rosbag record`` 录制这些数据：

.. code-block:: console

   $ rosbag record /image /imu_data /odom

几秒钟后，可以按 ``Ctrl-C`` 终止 ``rosbag`` 命令，再执行 ``ls -lh`` 查看文件大小。输出可能类似于：

.. code-block:: console

   $ ls -lh
   total 0
   -rw-rw-r-- 1 william william  12M Feb 23 16:59 2017-02-23-16-59-47.bag

你的 bag 文件名会有所不同，因为文件名由录制日期和时间生成。

使用 rosbag 和 ROS 1 Bridge 回放话题数据
----------------------------------------------------

现在已经有了 bag 文件，可以使用任意 ROS 1 工具检查它，例如 ``rosbag info <bag file>``, ``rostopic list -b <bag file>``, or ``rqt_bag <bag file>``.
此外，也可以使用 ``rosbag play`` 和 ROS 1 与 ROS 2 的 ``dynamic_bridge``，将 bag 数据回放到 ROS 2 中。

首先关闭上一个教程中打开的所有终端，并停止其中正在运行的程序。

然后，在新的终端中启动 ``roscore``：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

       $ . /opt/ros/kinetic/setup.bash
       $ roscore

   .. group-tab:: macOS

      .. code-block:: console

        $ . ~/ros_catkin_ws/install_isolated/setup.bash
        $ roscore

接着，在另一个终端中运行 ``dynamic_bridge``：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

       $ . /opt/ros/kinetic/setup.bash
       $ . /opt/ros/ardent/setup.bash
       $ export ROS_MASTER_URI=http://localhost:11311
       $ ros2 run ros1_bridge dynamic_bridge --bridge-all-topics

   .. group-tab:: macOS

      .. code-block:: console

       $ . ~/ros_catkin_ws/install_isolated/setup.bash
       $ . /opt/ros/ardent/setup.bash
       $ export ROS_MASTER_URI=http://localhost:11311
       $ ros2 run ros1_bridge dynamic_bridge --bridge-all-topics

然后，在另一个新终端中使用 ``rosbag play`` 回放 bag 数据，并添加 ``--loop`` 选项，这样短 bag 播放结束后会自动循环，无需反复重启：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

        $ . /opt/ros/kinetic/setup.bash
        $ rosbag play --loop path/to/bag_file

   .. group-tab:: macOS

      .. code-block:: console

        $ . ~/ros_catkin_ws/install_isolated/setup.bash
        $ rosbag play --loop path/to/bag_file

.. note::

   请将 ``path/to/bag_file`` 替换为要回放的 bag 文件路径。

----

现在，bag 数据正在回放且桥接节点正在运行，可以在 ROS 2 中查看传输过来的数据。

.. code-block:: console

   $ . /opt/ros/ardent/setup.bash
   $ ros2 topic list
   /clock
   /image
   /imu_data
   /odom
   /parameter_events
   $ ros2 topic echo /odom

还可以使用 ``showimage`` 工具查看从 bag 中回放的图像：

.. code-block:: console

   $ ros2 run image_tools showimage
