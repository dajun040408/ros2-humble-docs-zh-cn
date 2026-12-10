.. redirect-from::

    Tutorials/Ros2bag/Recording-A-Bag-From-Your-Own-Node-Python

.. _ROS2BagOwnNodePython:

从节点录制 bag（Python）
====================================

**Goal:** Record data from your own Python node to a bag.

**Tutorial level:** Advanced

**Time:** 20 minutes

.. contents:: Contents
   :depth: 2
   :local:

背景
----------

``rosbag2`` 不仅提供 ``ros2 bag`` 命令行工具。
它还提供 Python API，使你能够在自己的源代码中读取和写入 bag。
借助该 API，你可以订阅某个话题，并在对接收的数据执行其他处理的同时，将数据保存到 bag 中。
例如，你可以同时保存话题原始数据及其处理结果，而不必为了录制处理结果，专门再通过话题发送一次数据。
由于 bag 可以记录任意数据，因此也可以保存来自话题以外来源的数据，例如用于训练集的合成数据。
例如，这种方式适合快速生成包含大量样本、且回放时间跨度较长的 bag。

前置条件
-------------

常规 ROS 2 安装环境中应已安装 ``rosbag2`` 软件包。

如果在 Linux 上通过 deb 软件包安装 ROS 2，通常会默认安装该软件包。
如果尚未安装，可以运行以下命令：

.. code-block:: console

  $ sudo apt install ros-{DISTRO}-rosbag2

本教程将介绍 ROS 2 bag 的使用方法，包括如何通过终端操作。
建议先完成 :doc:`ROS 2 bag 基础教程 <../Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data>`。

任务
-----

1. 创建功能包
^^^^^^^^^^^^^^^^^^

打开一个新终端，并 :doc:`加载 ROS 2 安装环境 <../Beginner-CLI-Tools/Configuring-ROS2-Environment>`，以便使用 ``ros2`` 命令。

按照 :ref:`这些说明 <new-directory>` 创建名为 ``ros2_ws`` 的新工作空间。

进入 ``ros2_ws/src`` 目录并创建一个新功能包：

.. code-block:: console

  $ ros2 pkg create --build-type ament_python --license Apache-2.0 bag_recorder_nodes_py --dependencies rclpy rosbag2_py example_interfaces std_msgs

终端会输出提示信息，确认功能包 ``bag_recorder_nodes_py`` 及其所需文件和目录已创建。
``--dependencies`` 参数会自动将必要的依赖项写入 ``package.xml``。
本例中，功能包会使用 ``rosbag2_py`` 和 ``rclpy`` 软件包。
此外，消息定义还需要依赖 ``example_interfaces`` 软件包。

1.1 更新 ``package.xml`` 和 ``setup.py``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

由于创建功能包时使用了 ``--dependencies`` 选项，因此无需手动向 ``package.xml`` 添加依赖项。
不过，仍需确保在 ``package.xml`` 中填写描述、维护者姓名和邮箱，以及许可证信息。

.. code-block:: xml

  <description>Python bag writing tutorial</description>
  <maintainer email="you@email.com">Your Name</maintainer>
  <license>Apache License 2.0</license>

还需要在 ``setup.py`` 文件中填写相同的信息。

.. code-block:: Python

   maintainer='Your Name',
   maintainer_email='you@email.com',
   description='Python bag writing tutorial',
   license='Apache License 2.0',

2. 编写 Python 节点
^^^^^^^^^^^^^^^^^^^^^^^

在 ``ros2_ws/src/bag_recorder_nodes_py/bag_recorder_nodes_py`` 目录中创建 ``simple_bag_recorder.py`` 文件，并将以下代码粘贴进去。

.. code-block:: Python

   import rclpy
   from rclpy.node import Node
   from rclpy.serialization import serialize_message
   from std_msgs.msg import String

   import rosbag2_py

   class SimpleBagRecorder(Node):
       def __init__(self):
           super().__init__('simple_bag_recorder')
           self.writer = rosbag2_py.SequentialWriter()

           storage_options = rosbag2_py.StorageOptions(
               uri='my_bag',
               storage_id='sqlite3')
           converter_options = rosbag2_py.ConverterOptions('', '')
           self.writer.open(storage_options, converter_options)

           topic_info = rosbag2_py.TopicMetadata(
               name='chatter',
               type='std_msgs/msg/String',
               serialization_format='cdr')
           self.writer.create_topic(topic_info)

           self.subscription = self.create_subscription(
               String,
               'chatter',
               self.topic_callback,
               10)
           self.subscription

       def topic_callback(self, msg):
           self.writer.write(
               'chatter',
               serialize_message(msg),
               self.get_clock().now().nanoseconds)


   def main(args=None):
       rclpy.init(args=args)
       sbr = SimpleBagRecorder()
       rclpy.spin(sbr)
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

2.1 理解代码
~~~~~~~~~~~~~~~~~~~~

文件顶部的 ``import`` 语句对应功能包依赖项。
注意，这里导入了 ``rosbag2_py`` 软件包，以使用操作 bag 文件所需的函数和数据结构。

在类的构造函数中，首先创建用于写入 bag 的 writer 对象。
这里创建的是 ``SequentialWriter``，它会按照消息接收的顺序将消息写入 bag。
`rosbag2 <https://github.com/ros2/rosbag2/tree/{REPOS_FILE_BRANCH}/rosbag2_cpp/include/rosbag2_cpp/writers>`__ 中还可能提供具有其他行为的 writer。

.. code-block:: Python

   self.writer = rosbag2_py.SequentialWriter()

创建 writer 对象后，就可以使用它打开 bag。
这里指定要创建的 bag 的 URI 和存储格式（``sqlite3``），其他选项保持默认值。
本例使用默认转换选项，不执行格式转换，而是按照消息接收时的序列化格式存储消息。

.. code-block:: Python

   storage_options = rosbag2_py.StorageOptions(
       uri='my_bag',
       storage_id='sqlite3')
   converter_options = rosbag2_py.ConverterOptions('', '')
   self.writer.open(storage_options, converter_options)

接下来，需要告知 writer 要存储哪些话题。
具体做法是创建 ``TopicMetadata`` 对象，并将其注册到 writer。
该对象指定话题名称、话题数据类型以及所使用的序列化格式。

.. code-block:: Python

   topic_info = rosbag2_py.TopicMetadata(
       name='chatter',
       type='std_msgs/msg/String',
       serialization_format='cdr')
   self.writer.create_topic(topic_info)

writer 配置完成后，创建订阅并为其指定回调函数，以便记录传入的数据。
数据将在回调函数中写入 bag。

.. code-block:: Python

   self.subscription = self.create_subscription(
       String,
       'chatter',
       self.topic_callback,
       10)
   self.subscription

回调函数接收到的是尚未序列化的消息（这是 ``rclpy`` API 的标准行为），随后将消息传递给 writer，同时指定消息所属的话题以及要记录的时间戳。
但是，writer 要求写入 bag 的消息必须经过序列化。
因此，需要先对数据进行序列化，再传递给 writer。
所以这里调用 ``serialize_message()``，并将其返回结果传递给 writer，而不是直接传递原始消息。

.. code-block:: Python

   def topic_callback(self, msg):
       self.writer.write(
           'chatter',
           serialize_message(msg),
           self.get_clock().now().nanoseconds)

文件最后定义了 ``main`` 函数，用于创建节点实例并启动 ROS 处理流程。

.. code-block:: Python

   def main(args=None):
       rclpy.init(args=args)
       sbr = SimpleBagRecorder()
       rclpy.spin(sbr)
       rclpy.shutdown()

2.2 添加入口点
~~~~~~~~~~~~~~~~~~~

打开 ``bag_recorder_nodes_py`` 功能包中的 ``setup.py`` 文件，为该可执行程序添加入口点。

.. code-block:: Python

   entry_points={
       'console_scripts': [
           'simple_bag_recorder = bag_recorder_nodes_py.simple_bag_recorder:main',
       ],
   },


3. 构建并运行
^^^^^^^^^^^^^^^

返回工作空间根目录 ``ros2_ws``，构建新功能包。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: macOS

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: Windows

    .. code-block:: console

      $ colcon build --merge-install --packages-select bag_recorder_nodes_py

打开一个新终端，进入 ``ros2_ws`` 并加载设置文件。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: macOS

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: Windows

    .. code-block:: console

      $ call install/setup.bat

现在运行节点：

.. code-block:: console

   $ ros2 run bag_recorder_nodes_py simple_bag_recorder

打开第二个终端，运行 ``talker`` 示例节点。

.. code-block:: console

   $ ros2 run demo_nodes_py talker

该节点会开始在 ``chatter`` 话题上发布数据。
bag 录制节点接收到这些数据后，会将其写入 ``my_bag``。
如果 ``my_bag`` 目录已经存在，运行 ``simple_bag_recorder`` 节点之前必须先删除该目录。
这是因为 ``rosbag2`` 默认不会覆盖已有的 bag，因此目标目录必须不存在。

停止这两个节点。
然后，在一个终端中启动 ``listener`` 示例节点。

.. code-block:: console

   $ ros2 run demo_nodes_py listener

在另一个终端中，使用 ``ros2 bag`` 回放节点录制的 bag。

.. code-block:: console

   $ ros2 bag play my_bag

你会看到 ``listener`` 节点接收到来自 bag 的消息。

如果希望再次运行 bag 录制节点，需要先删除 ``my_bag`` 目录。

4. 从节点录制合成数据
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

bag 不仅可以记录通过话题接收的数据，也可以记录任意数据。
在自己的节点中生成并保存合成数据，是直接写入 bag 的常见应用场景。
本节将介绍如何编写一个生成数据并将其保存到 bag 的节点。
这里将演示两种实现方式。
第一种方式使用带定时器的节点；如果数据由节点外部产生，例如直接从摄像头等硬件读取数据，就适合采用这种方式。
第二种方式不使用节点；如果不需要 ROS 基础设施提供的任何功能，就可以采用这种方式。

4.1 编写 Python 节点
~~~~~~~~~~~~~~~~~~~~~~~

在 ``ros2_ws/src/bag_recorder_nodes_py/bag_recorder_nodes_py`` 目录中创建 ``data_generator_node.py`` 文件，并将以下代码粘贴进去。

.. code-block:: Python

   import rclpy
   from rclpy.node import Node
   from rclpy.serialization import serialize_message
   from example_interfaces.msg import Int32

   import rosbag2_py

   class DataGeneratorNode(Node):
       def __init__(self):
           super().__init__('data_generator_node')
           self.data = Int32()
           self.data.data = 0
           self.writer = rosbag2_py.SequentialWriter()

           storage_options = rosbag2_py.StorageOptions(
               uri='timed_synthetic_bag',
               storage_id='sqlite3')
           converter_options = rosbag2_py.ConverterOptions('', '')
           self.writer.open(storage_options, converter_options)

           topic_info = rosbag2_py.TopicMetadata(
               name='synthetic',
               type='example_interfaces/msg/Int32',
               serialization_format='cdr')
           self.writer.create_topic(topic_info)

           self.timer = self.create_timer(1, self.timer_callback)

       def timer_callback(self):
           self.writer.write(
               'synthetic',
               serialize_message(self.data),
               self.get_clock().now().nanoseconds)
           self.data.data += 1


   def main(args=None):
       rclpy.init(args=args)
       dgn = DataGeneratorNode()
       rclpy.spin(dgn)
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

4.2 理解代码
~~~~~~~~~~~~~~~~~~~~

这段代码的大部分内容与第一个示例相同。
下面介绍其中的重要区别。

首先，bag 的名称发生了变化。

.. code-block:: Python

   storage_options = rosbag2_py.StorageOptions(
       uri='timed_synthetic_bag',
       storage_id='sqlite3')

话题名称和存储的数据类型也发生了变化。

.. code-block:: Python

   topic_info = rosbag2_py.TopicMetadata(
       name='synthetic',
       type='example_interfaces/msg/Int32',
       serialization_format='cdr')
   self.writer.create_topic(topic_info)

该节点不再订阅话题，而是使用定时器。
定时器每隔一秒触发一次，并在触发时调用指定的成员函数。

.. code-block:: Python

   self.timer = self.create_timer(1, self.timer_callback)

在定时器回调中，生成（或通过其他方式获取，例如从连接硬件的串口读取）需要存入 bag 的数据。
与前一个示例一样，数据此时尚未序列化，因此传递给 writer 之前必须先进行序列化。

.. code-block:: Python

   self.writer.write(
       'synthetic',
       serialize_message(self.data),
       self.get_clock().now().nanoseconds)

4.3 添加可执行入口
~~~~~~~~~~~~~~~~~~

打开 ``bag_recorder_nodes_py`` 功能包中的 ``setup.py`` 文件，为该可执行程序添加入口点。

.. code-block:: Python

   entry_points={
       'console_scripts': [
           'simple_bag_recorder = bag_recorder_nodes_py.simple_bag_recorder:main',
           'data_generator_node = bag_recorder_nodes_py.data_generator_node:main',
       ],
   },

4.4 构建并运行
~~~~~~~~~~~~~~~~~

返回工作空间根目录 ``ros2_ws``，构建功能包。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: macOS

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: Windows

    .. code-block:: console

      $ colcon build --merge-install --packages-select bag_recorder_nodes_py

打开一个新终端，进入 ``ros2_ws`` 并加载设置文件。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: macOS

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: Windows

    .. code-block:: console

      $ call install/setup.bat

如果 ``timed_synthetic_bag`` 目录已经存在，运行节点之前必须先删除该目录。

现在运行节点：

.. code-block:: console

   $ ros2 run bag_recorder_nodes_py data_generator_node

等待约 30 秒，然后按 :kbd:`Ctrl-C` 终止节点。
接下来回放创建的 bag。

.. code-block:: console

   $ ros2 bag play timed_synthetic_bag

打开第二个终端，使用 echo 查看 ``/synthetic`` 话题。

.. code-block:: console

   $ ros2 topic echo /synthetic

你会看到生成并存储在 bag 中的数据以每秒一条的速率输出到终端。

5. 从可执行程序录制合成数据
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在，你已经了解如何将话题以外来源的数据写入 bag，接下来学习如何通过一个非节点可执行程序生成并录制合成数据。
这种方式的优点是代码更简单，并且能够快速生成大量数据。

5.1 编写 Python 可执行程序
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ``ros2_ws/src/bag_recorder_nodes_py/bag_recorder_nodes_py`` 目录中创建 ``data_generator_executable.py`` 文件，并将以下代码粘贴进去。

.. code-block:: Python

   from rclpy.clock import Clock
   from rclpy.duration import Duration
   from rclpy.serialization import serialize_message
   from example_interfaces.msg import Int32

   import rosbag2_py


   def main(args=None):
       writer = rosbag2_py.SequentialWriter()

       storage_options = rosbag2_py.StorageOptions(
           uri='big_synthetic_bag',
           storage_id='sqlite3')
       converter_options = rosbag2_py.ConverterOptions('', '')
       writer.open(storage_options, converter_options)

       topic_info = rosbag2_py.TopicMetadata(
           name='synthetic',
           type='example_interfaces/msg/Int32',
           serialization_format='cdr')
       writer.create_topic(topic_info)

       time_stamp = Clock().now()
       for ii in range(0, 100):
           data = Int32()
           data.data = ii
           writer.write(
               'synthetic',
               serialize_message(data),
               time_stamp.nanoseconds)
           time_stamp += Duration(seconds=1)

   if __name__ == '__main__':
       main()

5.2 理解代码
~~~~~~~~~~~~~~~~~~~~

对比本示例和前一个示例，可以发现两者并没有太大区别。
唯一显著的区别是：这里使用 ``for`` 循环驱动数据生成，而不是使用定时器。

还需要注意，现在由程序为数据生成时间戳，而不是为每条样本都使用当前系统时间。
时间戳可以设置为应用所需的任意值。
bag 回放时会按照这些时间戳指定的速率播放数据，因此可以通过时间戳控制样本的默认回放速度。
还要注意，尽管每条样本之间的时间间隔为一秒，该可执行程序并不需要每生成一条样本就等待一秒。
这样就可以在远短于实际回放所需的时间内，生成覆盖较长时间跨度的大量数据。

.. code-block:: Python

   time_stamp = Clock().now()
   for ii in range(0, 100):
       data = Int32()
       data.data = ii
       writer.write(
           'synthetic',
           serialize_message(data),
           time_stamp.nanoseconds)
       time_stamp += Duration(seconds=1)

5.3 添加可执行入口
~~~~~~~~~~~~~~~~~~

打开 ``bag_recorder_nodes_py`` 功能包中的 ``setup.py`` 文件，为该可执行程序添加入口点。

.. code-block:: Python

   entry_points={
       'console_scripts': [
           'simple_bag_recorder = bag_recorder_nodes_py.simple_bag_recorder:main',
           'data_generator_node = bag_recorder_nodes_py.data_generator_node:main',
           'data_generator_executable = bag_recorder_nodes_py.data_generator_executable:main',
       ],
   },

5.4 构建并运行
~~~~~~~~~~~~~~~~~

返回工作空间根目录 ``ros2_ws``，构建功能包。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: macOS

    .. code-block:: console

      $ colcon build --packages-select bag_recorder_nodes_py

  .. group-tab:: Windows

    .. code-block:: console

      $ colcon build --merge-install --packages-select bag_recorder_nodes_py

打开一个终端，进入 ``ros2_ws`` 并加载设置文件。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: macOS

    .. code-block:: console

      $ source install/setup.bash

  .. group-tab:: Windows

    .. code-block:: console

      $ call install/setup.bat

如果 ``big_synthetic_bag`` 目录已经存在，运行可执行程序之前必须先删除该目录。

现在运行该可执行程序：

.. code-block:: console

   $ ros2 run bag_recorder_nodes_py data_generator_executable

注意，该可执行程序运行后会很快结束。

现在回放创建的 bag。

.. code-block:: console

   $ ros2 bag play big_synthetic_bag

打开第二个终端，使用 echo 查看 ``/synthetic`` 话题。

.. code-block:: console

   $ ros2 topic echo /synthetic

你会看到生成并存储在 bag 中的数据以每秒一条的速率输出到终端。
尽管 bag 的生成速度很快，回放时仍会按照时间戳指定的速率播放。

总结
-------

你创建了一个节点，用于将其从话题接收到的数据录制到 bag 中。
你使用该节点完成了 bag 录制，并通过回放 bag 验证数据已成功录制。
这种方法还可以将话题接收数据之外的其他数据一并录制到 bag 中，例如对接收数据进行处理后得到的结果。
随后，你又创建了一个节点和一个可执行程序，用于生成合成数据并将其存储到 bag 中。
后两种方法尤其适合生成合成数据，例如用于构建训练集。
