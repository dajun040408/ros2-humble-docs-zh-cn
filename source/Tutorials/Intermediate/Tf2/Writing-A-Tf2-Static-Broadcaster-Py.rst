.. redirect-from::

    Tutorials/Tf2/Writing-A-Tf2-Static-Broadcaster-Py

编写静态广播器（Python）
========================

**目标：** 学习如何将静态坐标系广播到 tf2。

**教程级别：** 中级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

发布静态变换有助于定义机器人底座与传感器或其他固定部件之间的关系。例如，将坐标系建立在激光雷达中心，可以更方便地理解激光扫描测量值。

本教程独立介绍静态变换的基础知识，分为两个部分。第一部分编写代码向 tf2 发布静态变换；第二部分介绍如何使用 ``tf2_ros`` 中的命令行可执行工具 ``static_transform_publisher``。

接下来的两个教程将编写代码，重现 :doc:`tf2 入门教程 <./Introduction-To-Tf2>` 中的演示。之后的教程将介绍更多高级 tf2 功能。

前置条件
--------

此前的教程已经介绍了如何 :doc:`创建工作空间 <../../Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>`` 和 :doc:``创建功能包 <../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>`。

任务
----

1. 创建功能包
^^^^^^^^^^^^^

首先创建本教程及后续教程使用的功能包 ``learning_tf2_py``。该功能包依赖 ``geometry_msgs``、``python3-numpy``、``rclpy``、``tf2_ros_py`` 和 ``turtlesim``。本教程的源代码位于 `static_turtle_tf2_broadcaster.py <https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/static_turtle_tf2_broadcaster.py>`_。

打开一个新终端并 :doc:`加载 ROS 2 环境 <../../Beginner-CLI-Tools/Configuring-ROS2-Environment>``，确保可以使用 ``ros2`` 命令。进入工作空间的 ``src` 目录并创建功能包：

.. code-block:: console

   $ ros2 pkg create --build-type ament_python --license Apache-2.0 -- learning_tf2_py

终端会输出信息，确认 ``learning_tf2_py`` 功能包及其所需文件和目录已经创建。

2. 编写静态广播器节点
^^^^^^^^^^^^^^^^^^^^^

首先创建源文件。在 ``src/learning_tf2_py/learning_tf2_py`` 目录中下载静态广播器示例代码：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ wget https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/static_turtle_tf2_broadcaster.py

   .. group-tab:: macOS

      .. code-block:: console

         $ wget https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/static_turtle_tf2_broadcaster.py

   .. group-tab:: Windows

      在 Windows 命令提示符中运行：

      .. code-block:: console

         $ curl -sk https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/static_turtle_tf2_broadcaster.py -o static_turtle_tf2_broadcaster.py

      或者在 PowerShell 中运行：

      .. code-block:: console

         $ curl https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/static_turtle_tf2_broadcaster.py -o static_turtle_tf2_broadcaster.py

使用你喜欢的文本编辑器打开 ``static_turtle_tf2_broadcaster.py``。下面给出完整实现：

.. code-block:: python

   import math
   import sys

   from geometry_msgs.msg import TransformStamped

   import numpy as np

   import rclpy
   from rclpy.node import Node

   from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster


   def quaternion_from_euler(ai, aj, ak):
       ai /= 2.0
       aj /= 2.0
       ak /= 2.0
       ci = math.cos(ai)
       si = math.sin(ai)
       cj = math.cos(aj)
       sj = math.sin(aj)
       ck = math.cos(ak)
       sk = math.sin(ak)
       cc = ci * ck
       cs = ci * sk
       sc = si * ck
       ss = si * sk

       q = np.empty((4, ))
       q[0] = cj * sc - sj * cs
       q[1] = cj * ss + sj * cc
       q[2] = cj * cs - sj * sc
       q[3] = cj * cc + sj * ss

       return q


   class StaticFramePublisher(Node):
       """
       广播不会发生变化的变换。

       本示例发布从 world 坐标系到静态海龟坐标系的变换。
       变换只在节点启动时发布一次，并且始终保持不变。
       """

       def __init__(self, transformation):
           super().__init__('static_turtle_tf2_broadcaster')

           self.tf_static_broadcaster = StaticTransformBroadcaster(self)

           # 节点启动时只发布一次静态变换
           self.make_transforms(transformation)

       def make_transforms(self, transformation):
           t = TransformStamped()

           t.header.stamp = self.get_clock().now().to_msg()
           t.header.frame_id = 'world'
           t.child_frame_id = transformation[1]

           t.transform.translation.x = float(transformation[2])
           t.transform.translation.y = float(transformation[3])
           t.transform.translation.z = float(transformation[4])
           quat = quaternion_from_euler(
               float(transformation[5]), float(transformation[6]), float(transformation[7]))
           t.transform.rotation.x = quat[0]
           t.transform.rotation.y = quat[1]
           t.transform.rotation.z = quat[2]
           t.transform.rotation.w = quat[3]

           self.tf_static_broadcaster.sendTransform(t)


   def main():
       logger = rclpy.logging.get_logger('logger')

       # 从命令行参数获取变换信息
       if len(sys.argv) != 8:
           logger.info(
               'Invalid number of parameters. Usage: `n'
               '$ ros2 run learning_tf2_py static_turtle_tf2_broadcaster '
               'child_frame_name x y z roll pitch yaw')
           sys.exit(1)

       if sys.argv[1] == 'world':
           logger.info('Your static turtle name cannot be "world"')
           sys.exit(2)

       # 传递参数并初始化节点
       rclpy.init()
       node = StaticFramePublisher(sys.argv)
       try:
           rclpy.spin(node)
       except KeyboardInterrupt:
           pass

       rclpy.shutdown()


2.1 理解代码
~~~~~~~~~~~~

下面分析与向 tf2 发布静态海龟位姿相关的代码。首先导入所需软件包。``geometry_msgs`` 中的 ``TransformStamped`` 为将要发布到变换树中的消息提供数据结构。

.. code-block:: python

   from geometry_msgs.msg import TransformStamped

随后导入 ``rclpy``，以便使用其 ``Node`` 类。

.. code-block:: python

   import rclpy
   from rclpy.node import Node

``tf2_ros`` 软件包提供 ``StaticTransformBroadcaster``，用于简化静态变换的发布。要使用它，需要从 ``tf2_ros`` 模块导入该类。

.. code-block:: python

   from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster

``StaticFramePublisher`` 类的构造函数将节点初始化为 ``static_turtle_tf2_broadcaster``。随后创建 ``StaticTransformBroadcaster``，并在节点启动时发布一次静态变换。

.. code-block:: python

   self.tf_static_broadcaster = StaticTransformBroadcaster(self)
   self.make_transforms(transformation)

接下来创建 ``TransformStamped`` 对象。填入具体变换值之前，需要先设置元数据：

1. 为要发布的变换设置时间戳，本例使用当前时间 ``self.get_clock().now()``。
2. 设置所创建关系中的父坐标系名称，本例为 ``world``。
3. 设置该关系中的子坐标系名称，本例从命令行参数中读取。

.. code-block:: python

   t = TransformStamped()

   t.header.stamp = self.get_clock().now().to_msg()
   t.header.frame_id = 'world'
   t.child_frame_id = transformation[1]

随后填写海龟的六自由度位姿，即三维平移和三维旋转。前三个参数分别是 x、y、z 平移量；后三个参数分别是绕 x、y、z 轴的 roll、pitch、yaw 角度。代码先将字符串转换为浮点数，再调用 ``quaternion_from_euler()`` 将欧拉角转换为四元数。

.. code-block:: python

   t.transform.translation.x = float(transformation[2])
   t.transform.translation.y = float(transformation[3])
   t.transform.translation.z = float(transformation[4])
   quat = quaternion_from_euler(
       float(transformation[5]), float(transformation[6]), float(transformation[7]))
   t.transform.rotation.x = quat[0]
   t.transform.rotation.y = quat[1]
   t.transform.rotation.z = quat[2]
   t.transform.rotation.w = quat[3]

最后调用 ``sendTransform()`` 发布静态变换。

.. code-block:: python

   self.tf_static_broadcaster.sendTransform(t)

2.2 更新 package.xml
~~~~~~~~~~~~~~~~~~~~

返回上一级目录，即 ``src/learning_tf2_py``，找到自动创建的 ``setup.py``、``setup.cfg`` 和 ``package.xml`` 文件。

使用文本编辑器打开 ``package.xml``。如 :doc:`创建功能包教程 <../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>` 所述，填写 ``<description>``、``<maintainer>`` 和 ``<license>`` 标签：

.. code-block:: xml

   <description>Learning tf2 with rclpy</description>
   <maintainer email="you@email.com">Your Name</maintainer>
   <license>Apache License 2.0</license>

然后添加与节点导入语句对应的依赖：

.. code-block:: xml

   <exec_depend>geometry_msgs</exec_depend>
   <exec_depend>python3-numpy</exec_depend>
   <exec_depend>rclpy</exec_depend>
   <exec_depend>tf2_ros_py</exec_depend>
   <exec_depend>turtlesim</exec_depend>

这会声明代码运行时所需的 ``geometry_msgs``、``python3-numpy``、``rclpy``、``tf2_ros_py`` 和 ``turtlesim`` 依赖。完成后保存文件。

2.3 添加入口点
~~~~~~~~~~~~~~

为了让 ``ros2 run`` 命令能够运行节点，需要在 ``src/learning_tf2_py`` 目录中的 ``setup.py`` 文件里添加入口点。

在 ``console_scripts`` 对应的列表中添加以下一行：

.. code-block:: python

   'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',

3. 构建
^^^^^^^

建议在工作空间根目录运行 ``rosdep``，在构建前检查是否缺少依赖。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ rosdep install -i --from-path src --rosdistro {DISTRO} -y

   .. group-tab:: macOS

      ``rosdep`` 仅在 Linux 上运行，因此需要自行安装 ``geometry_msgs`` 和 ``turtlesim`` 依赖。

   .. group-tab:: Windows

      ``rosdep`` 仅在 Linux 上运行，因此需要自行安装 ``geometry_msgs`` 和 ``turtlesim`` 依赖。

仍在工作空间根目录中，构建新功能包：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ colcon build --packages-select learning_tf2_py

   .. group-tab:: macOS

      .. code-block:: console

         $ colcon build --packages-select learning_tf2_py

   .. group-tab:: Windows

      .. code-block:: console

         $ colcon build --merge-install --packages-select learning_tf2_py

打开一个新终端，进入工作空间根目录并加载环境设置文件。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ . install/setup.bash

   .. group-tab:: macOS

      .. code-block:: console

         $ . install/setup.bash

   .. group-tab:: Windows

      在 Windows 命令提示符中运行：

      .. code-block:: console

         $ call install\setup.bat

      或者在 PowerShell 中运行：

      .. code-block:: console

         $ .\install\setup.ps1

4. 运行
^^^^^^^

运行 ``static_turtle_tf2_broadcaster`` 节点：

.. code-block:: console

   $ ros2 run learning_tf2_py static_turtle_tf2_broadcaster mystaticturtle 0 0 1 0 0 0

该命令会广播 ``mystaticturtle`` 的位姿，使其位于地面上方 1 米处。

可以通过输出 ``tf_static`` 话题检查静态变换是否已经发布：

.. code-block:: console

   $ ros2 topic echo /tf_static

如果一切正常，应看到一条静态变换，其父坐标系为 ``world``，子坐标系为 ``mystaticturtle``，平移量为 ``(0, 0, 1)``，旋转四元数为 ``(0, 0, 0, 1)``。输出示例如下：

.. code-block:: yaml

   transforms:
   - header:
       stamp:
         sec: 1622908754
         nanosec: 208515730
       frame_id: world
     child_frame_id: mystaticturtle
     transform:
       translation:
         x: 0.0
         y: 0.0
         z: 1.0
       rotation:
         x: 0.0
         y: 0.0
         z: 0.0
         w: 1.0

正确发布静态变换的方式
----------------------

本教程旨在展示如何使用 ``StaticTransformBroadcaster`` 发布静态变换。在实际开发中，通常不需要自行编写这段代码，而应使用 ``tf2_ros`` 提供的专用工具。``tf2_ros`` 提供名为 ``static_transform_publisher`` 的可执行程序，既可以作为命令行工具使用，也可以作为节点加入启动文件。

以下命令在 ``world`` 和 ``mystaticturtle`` 坐标系之间发布静态变换，z 轴偏移 1 米且没有旋转。ROS 2 中 roll、pitch、yaw 分别表示绕 x、y、z 轴旋转，单位为弧度。

.. code-block:: console

   $ ros2 run tf2_ros static_transform_publisher --x 0 --y 0 --z 1 --yaw 0 --pitch 0 --roll 0 --frame-id world --child-frame-id mystaticturtle

也可以使用四元数表示旋转，发布相同的静态变换：

.. code-block:: console

   $ ros2 run tf2_ros static_transform_publisher --x 0 --y 0 --z 1 --qx 0 --qy 0 --qz 0 --qw 1 --frame-id world --child-frame-id mystaticturtle

``static_transform_publisher`` 既适合手动命令行调用，也适合在 ``launch`` 文件中设置静态变换。

.. tabs::

   .. group-tab:: XML

      .. literalinclude:: launch/static_transform_publisher_launch.xml
         :language: xml

   .. group-tab:: YAML

      .. literalinclude:: launch/static_transform_publisher_launch.yaml
         :language: yaml

   .. group-tab:: Python

      .. literalinclude:: launch/static_transform_publisher_launch.py
         :language: python

注意，除 ``--frame-id`` 和 ``--child-frame-id`` 外，所有参数都是可选的。如果未指定某个参数，将采用单位变换对应的默认值。

总结
----

本教程介绍了静态变换的用途，例如定义 ``mystaticturtle`` 相对于 ``world`` 坐标系的固定关系。静态变换也有助于理解激光雷达等传感器数据，将数据关联到共同坐标系。最后，我们编写了自己的节点向 tf2 发布静态变换，并学习了如何使用 ``static_transform_publisher`` 可执行程序和启动文件发布所需的静态变换。
