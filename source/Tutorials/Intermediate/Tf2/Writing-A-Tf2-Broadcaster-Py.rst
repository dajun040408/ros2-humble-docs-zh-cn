.. redirect-from::

    Tutorials/Tf2/Writing-A-Tf2-Broadcaster-Py

编写广播器（Python）
====================

**目标：** 学习如何将机器人的状态广播到 tf2。

**教程级别：** 中级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

接下来的两个教程将编写代码，重现 :doc:`tf2 入门教程 <./Introduction-To-Tf2>` 中的演示。之后的教程将介绍更高级的 tf2 功能，包括在变换查询中使用超时以及时间旅行。

前置条件
--------

本教程假设你已经掌握 ROS 2 基础知识，并完成 :doc:`tf2 入门教程 <./Introduction-To-Tf2>` 和 :doc:`tf2 静态广播器教程（Python） <./Writing-A-Tf2-Static-Broadcaster-Py>`。本教程将继续使用上一个教程创建的 ``learning_tf2_py`` 功能包。

此前的教程还介绍了如何 :doc:`创建工作空间 <../../Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>` 和 :doc:`创建功能包 <../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>`。

任务
----

1. 编写广播器节点
^^^^^^^^^^^^^^^^^

首先创建源文件。进入上一个教程创建的 ``learning_tf2_py`` 功能包，在 ``src/learning_tf2_py/learning_tf2_py`` 目录中下载广播器示例代码。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ wget https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/turtle_tf2_broadcaster.py

   .. group-tab:: macOS

      .. code-block:: console

         $ wget https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/turtle_tf2_broadcaster.py

   .. group-tab:: Windows

      在 Windows 命令提示符中运行：

      .. code-block:: console

         $ curl -sk https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/turtle_tf2_broadcaster.py -o turtle_tf2_broadcaster.py

      或者在 PowerShell 中运行：

      .. code-block:: console

         $ curl https://raw.githubusercontent.com/ros/geometry_tutorials/{DISTRO}/turtle_tf2_py/turtle_tf2_py/turtle_tf2_broadcaster.py -o turtle_tf2_broadcaster.py

使用你喜欢的文本编辑器打开 ``turtle_tf2_broadcaster.py``。

.. code-block:: python

   import math

   from geometry_msgs.msg import TransformStamped

   import numpy as np

   import rclpy
   from rclpy.node import Node

   from tf2_ros import TransformBroadcaster

   from turtlesim.msg import Pose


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


   class FramePublisher(Node):

       def __init__(self):
           super().__init__('turtle_tf2_frame_publisher')

           # 声明并获取 turtlename 参数
           self.turtlename = self.declare_parameter(
               'turtlename', 'turtle').get_parameter_value().string_value

           # 初始化变换广播器
           self.tf_broadcaster = TransformBroadcaster(self)

           # 订阅 turtle{1}{2}/pose 话题，并在每条消息到达时
           # 调用 handle_turtle_pose 回调函数
           self.subscription = self.create_subscription(
               Pose,
               f'/{self.turtlename}/pose',
               self.handle_turtle_pose,
               1)
           self.subscription  # 防止未使用变量警告


       def handle_turtle_pose(self, msg):
           t = TransformStamped()

           # 读取消息内容，并赋值给对应的 tf 变量
           t.header.stamp = self.get_clock().now().to_msg()
           t.header.frame_id = 'world'
           t.child_frame_id = self.turtlename

           # 海龟只在二维平面中运动，因此从消息中获取 x、y 平移坐标，
           # 并将 z 坐标设置为 0
           t.transform.translation.x = msg.x
           t.transform.translation.y = msg.y
           t.transform.translation.z = 0.0

           # 海龟只能绕一个轴旋转，因此将 x、y 方向旋转设为 0，
           # 并从消息中获取绕 z 轴的旋转角度
           q = quaternion_from_euler(0, 0, msg.theta)
           t.transform.rotation.x = q[0]
           t.transform.rotation.y = q[1]
           t.transform.rotation.z = q[2]
           t.transform.rotation.w = q[3]

           # 发布变换
           self.tf_broadcaster.sendTransform(t)


   def main():
       rclpy.init()
       node = FramePublisher()
       try:
           rclpy.spin(node)
       except KeyboardInterrupt:
           pass

       rclpy.shutdown()


1.1 理解代码
~~~~~~~~~~~~

下面分析与将海龟位姿发布到 tf2 相关的代码。

首先，定义并获取一个名为 ``turtlename`` 的参数，用于指定海龟名称，例如 ``turtle1`` 或 ``turtle2``。

.. code-block:: python

   self.turtlename = self.declare_parameter(
       'turtlename', 'turtle').get_parameter_value().string_value

随后，节点订阅 ``/{self.turtlename}/pose`` 话题，并在每条消息到达时执行 ``handle_turtle_pose`` 函数。

.. code-block:: python

   self.subscription = self.create_subscription(
       Pose,
       f'/{self.turtlename}/pose',
       self.handle_turtle_pose,
       1)

接下来，创建一个 ``TransformStamped`` 对象，并为其设置适当的元数据：

1. 为要发布的变换设置时间戳。本例调用 ``self.get_clock().now()`` 获取当前时间，该时间由当前节点使用的时钟提供。
2. 设置所创建变换关系中的父坐标系名称，本例为 ``world``。
3. 设置子坐标系名称，本例使用海龟自身的名称。

海龟位姿消息的处理函数会广播海龟的平移和旋转信息，将其作为从 ``world`` 坐标系到 ``turtleX`` 坐标系的变换发布。

.. code-block:: python

   t = TransformStamped()

   # 读取消息内容，并赋值给对应的 tf 变量
   t.header.stamp = self.get_clock().now().to_msg()
   t.header.frame_id = 'world'
   t.child_frame_id = self.turtlename

然后，将二维海龟位姿信息复制到三维变换中。海龟只在二维平面中运动，因此平移的 z 坐标设置为 0。

.. code-block:: python

   # 海龟只在二维平面中运动，因此从消息中获取 x、y 平移坐标，
   # 并将 z 坐标设置为 0
   t.transform.translation.x = msg.x
   t.transform.translation.y = msg.y
   t.transform.translation.z = 0.0

出于同样的原因，海龟只能绕一个轴旋转。因此，x、y 方向的旋转分量为 0，绕 z 轴的旋转角度从位姿消息中获取，并通过欧拉角转换为四元数。

.. code-block:: python

   q = quaternion_from_euler(0, 0, msg.theta)
   t.transform.rotation.x = q[0]
   t.transform.rotation.y = q[1]
   t.transform.rotation.z = q[2]
   t.transform.rotation.w = q[3]

最后，将构造好的变换传递给 ``TransformBroadcaster`` 的 ``sendTransform()`` 方法，由该方法负责广播变换。

.. code-block:: python

   # 发布变换
   self.tf_broadcaster.sendTransform(t)

1.2 添加入口点
~~~~~~~~~~~~~~

为了让 ``ros2 run`` 命令能够运行节点，必须在 ``src/learning_tf2_py`` 目录中的 ``setup.py`` 文件里添加入口点。

在 ``console_scripts`` 对应的列表中添加以下一行：

.. code-block:: python

   'turtle_tf2_broadcaster = learning_tf2_py.turtle_tf2_broadcaster:main',

2. 编写启动文件
^^^^^^^^^^^^^^^

现在为本演示创建启动文件。在 ``src/learning_tf2_py`` 目录中创建 ``launch`` 文件夹，然后使用文本编辑器在其中创建 ``turtle_tf2_demo_launch`` 文件。文件扩展名可以是 ``.py``、``.xml`` 或 ``.yaml``。

.. tabs::

   .. group-tab:: XML

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.xml
         :language: xml
         :name: turtle_tf2_demo_launch.xml

   .. group-tab:: YAML

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.yaml
         :language: yaml
         :name: turtle_tf2_demo_launch.yaml

   .. group-tab:: Python

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.py
         :language: python
         :name: turtle_tf2_demo_launch.py

2.1 理解启动文件
~~~~~~~~~~~~~~~~

下面分析启动文件的结构。不同格式的启动文件有各自的组织方式。

.. tabs::

   .. group-tab:: XML

      XML 启动文件以 XML 声明和根元素 ``<launch>`` 开始。

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.xml
         :language: xml
         :lines: 1-2

   .. group-tab:: YAML

      YAML 启动文件以 YAML 版本声明和 ``launch:`` 键开始。

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.yaml
         :language: yaml
         :lines: 1-3

   .. group-tab:: Python

      Python 启动文件首先需要从 ``launch`` 和 ``launch_ros`` 包导入所需模块。``launch`` 是通用启动框架，并非 ROS 2 专用；``launch_ros`` 则提供 ROS 2 专用功能，例如本例导入的节点描述。

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.py
         :language: python
         :lines: 1-2

随后，启动文件会启动 turtlesim 仿真节点，并使用 ``turtle_tf2_broadcaster`` 节点将 ``turtle1`` 的状态广播到 tf2。

.. tabs::

   .. group-tab:: XML

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.xml
         :language: xml
         :lines: 3-6

   .. group-tab:: YAML

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.yaml
         :language: yaml
         :lines: 4-9

   .. group-tab:: Python

      .. literalinclude:: launch/py_turtle_tf2_demo_launch.py
         :language: python
         :lines: 5-20

2.2 添加依赖
~~~~~~~~~~~~

返回 ``learning_tf2_py`` 目录，使用文本编辑器打开 ``package.xml``。根据启动文件中的导入语句，添加以下依赖：

.. code-block:: xml

   <exec_depend>launch</exec_depend>
   <exec_depend>launch_ros</exec_depend>

这表示程序运行时需要 ``launch`` 和 ``launch_ros`` 这两个依赖。完成后保存文件。

2.3 更新 setup.py
~~~~~~~~~~~~~~~~~

重新打开 ``setup.py``，添加安装规则，以便安装 ``launch/`` 目录中的启动文件。此时，``data_files`` 字段应包含以下内容：

.. code-block:: python

   data_files=[
       # ...
       (os.path.join('share', package_name, 'launch'), glob('launch/*')),
   ],

还需要在文件顶部添加相应的导入语句：

.. code-block:: python

   import os
   from glob import glob

有关创建启动文件的更多信息，请参阅 :doc:`创建启动文件教程 <../Launch/Creating-Launch-Files>`。

3. 构建
^^^^^^^

在工作空间根目录运行 ``rosdep``，检查是否缺少依赖。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ rosdep install -i --from-path src --rosdistro {DISTRO} -y

   .. group-tab:: macOS

      ``rosdep`` 仅在 Linux 上运行，因此需要自行安装 ``geometry_msgs`` 和 ``turtlesim`` 依赖。

   .. group-tab:: Windows

      ``rosdep`` 仅在 Linux 上运行，因此需要自行安装 ``geometry_msgs`` 和 ``turtlesim`` 依赖。

仍在工作空间根目录中，构建功能包：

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

运行启动文件，启动 turtlesim 仿真节点和 ``turtle_tf2_broadcaster`` 节点。

.. tabs::

   .. group-tab:: XML

      .. code-block:: console

         $ ros2 launch learning_tf2_py turtle_tf2_demo_launch.xml

   .. group-tab:: YAML

      .. code-block:: console

         $ ros2 launch learning_tf2_py turtle_tf2_demo_launch.yaml

   .. group-tab:: Python

      .. code-block:: console

         $ ros2 launch learning_tf2_py turtle_tf2_demo_launch.py

在第二个终端窗口中运行以下命令：

.. code-block:: console

   $ ros2 run turtlesim turtle_teleop_key

此时 turtlesim 仿真已经启动，其中有一只可以控制的海龟。

.. image:: images/turtlesim_broadcast.png

现在使用 ``tf2_echo`` 工具检查海龟位姿是否确实已广播到 tf2：

.. code-block:: console

   $ ros2 run tf2_ros tf2_echo world turtle1

该命令会显示第一只海龟的位姿。确保键盘控制节点所在的终端处于活动状态（而不是仿真器窗口），然后使用方向键移动海龟。控制台输出会包含类似以下内容的时间戳、平移、四元数旋转、RPY 旋转和变换矩阵：

.. code-block:: console

   At time 1714913843.708748879
   - Translation: [4.541, 3.889, 0.000]
   - Rotation: in Quaternion [0.000, 0.000, 0.999, -0.035]
   - Rotation: in RPY (radian) [0.000, -0.000, -3.072]
   - Rotation: in RPY (degree) [0.000, -0.000, -176.013]
   - Matrix:
    -0.998  0.070  0.000  4.541
    -0.070 -0.998  0.000  3.889
     0.000  0.000  1.000  0.000
     0.000  0.000  0.000  1.000

如果使用 ``tf2_echo`` 查询 ``world`` 到 ``turtle2`` 的变换，此时不会看到结果，因为第二只海龟尚未创建。不过，在下一个教程中创建第二只海龟后，``turtle2`` 的位姿也会被广播到 tf2。

总结
----

本教程介绍了如何将机器人的位姿（海龟的位置和方向）广播到 tf2，以及如何使用 ``tf2_echo`` 工具检查变换。若要实际使用广播到 tf2 的变换，请继续学习 :doc:`创建 tf2 监听器教程 <./Writing-A-Tf2-Listener-Py>`。
