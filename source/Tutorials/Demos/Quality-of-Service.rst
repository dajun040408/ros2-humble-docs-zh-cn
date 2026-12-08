.. redirect-from::

    Quality-of-Service
    Tutorials/Quality-of-Service

在有损网络中使用 QoS 设置
=========================

.. contents:: 目录
   :depth: 2
   :local:

背景
----

有关 ROS 2 可用 QoS 支持的背景信息，请阅读 :doc:`QoS 设置说明 <../../Concepts/Intermediate/About-Quality-of-Service-Settings>`。

本演示将启动一个发布摄像头图像的节点，以及另一个订阅图像并将其显示在屏幕上的节点。随后，我们将在两个节点之间模拟有损网络连接，展示不同 QoS 设置如何应对网络链路质量下降。

前置条件
--------

本教程假设你已经安装并配置好 :doc:`ROS 2 <../../Installation>`，并且已安装 OpenCV。OpenCV 的安装说明请参阅 `OpenCV 文档 <http://docs.opencv.org/doc/tutorials/introduction/table_of_content_introduction/table_of_content_introduction.html#table-of-content-introduction>`__。此外，还需要 ROS 软件包 ``image_tools``。

.. tabs::

   .. group-tab:: Linux 二进制软件包

      .. code-block:: console

        $ sudo apt-get install ros-{DISTRO}-image-tools

   .. group-tab:: 从源码安装

      克隆 demos 仓库，并使用与你的 ROS 2 安装版本相匹配的分支进行构建：

      .. code-block:: console

        $ git clone https://github.com/ros2/demos.git -b {REPOS_FILE_BRANCH}

运行演示
--------

运行演示之前，请确保计算机已连接可正常工作的摄像头。

安装 ROS 2 后，加载环境设置文件：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

       $ . <path to ROS 2 install space>/setup.bash

  .. group-tab:: macOS

    .. code-block:: console

       $ . <path to ROS 2 install space>/setup.bash

  .. group-tab:: Windows

    .. code-block:: console

       $ call <path to ROS 2 install space>/local_setup.bat

然后运行：

.. code-block:: console

   $ ros2 run image_tools showimage

此时不会发生任何事情。``showimage`` 是一个订阅者节点，正在等待 ``image`` 话题上的发布者。

注意：稍后必须使用 ``Ctrl-C`` 关闭 ``showimage`` 进程，不能只关闭窗口。

在另一个终端中加载安装环境文件，并运行发布者节点：

.. code-block:: console

   $ ros2 run image_tools cam2image
   Publishing image #1
   Publishing image #2
   Publishing image #3

该节点会发布来自摄像头的图像。如果计算机没有连接摄像头，也可以使用命令行选项发布预定义图像。

随后会弹出一个标题为“view”的窗口，显示摄像头画面。第一个窗口中的订阅者终端会输出接收到的图像信息：

.. code-block:: console

   Received image #1
   Received image #2
   Received image #3
   ...

.. note::

   macOS 用户：如果示例无法运行，或者收到类似 ``ddsi_conn_write failed -1`` 的错误，需要增加系统范围的 UDP 数据包大小：

   .. code-block:: console

      $ sudo sysctl -w net.inet.udp.recvspace=209715
      $ sudo sysctl -w net.inet.udp.maxdgram=65500

   这些更改在重新启动系统后不会保留。如果希望设置永久生效，请将以下内容添加到 ``/etc/sysctl.conf``（如果文件不存在，则创建该文件）：

   .. code-block:: bash

      net.inet.udp.recvspace=209715
      net.inet.udp.maxdgram=65500

命令行选项
^^^^^^^^^^

在其中一个终端中，为原始命令添加 ``-h`` 参数：

.. code-block:: console

   $ ros2 run image_tools showimage -h

增加网络流量
^^^^^^^^^^^^

.. warning::

  此演示部分无法在 RTI Connext DDS 上运行。
  在同一主机上运行多个节点时，RTI Connext DDS 实现会同时使用共享内存和 loopback 回环接口。
  降低回环接口的吞吐量不会影响共享内存，因此两个节点之间的流量不会受到影响。

.. note::

   接下来的内容仅适用于 Linux。

   macOS 和 Windows 用户可以分别使用 Xcode 工具套件中的“Network Link Conditioner”和 `Clumsy <http://jagt.github.io/clumsy/index.html>`_ 实现类似效果，但本教程不介绍这两种工具。

我们将使用 Linux 网络流量控制工具 ``tc``（参阅 `手册页 <http://linux.die.net/man/8/tc>`_）：

.. code-block:: console

   $ sudo tc qdisc add dev lo root netem loss 5%

该命令会在本地回环设备上模拟 5% 的数据包丢失。如果使用更高分辨率的图像（例如 ``--ros-args -p width:=640 -p height:=480``），可以尝试较低的数据包丢失率，例如 ``1%``。

接下来启动 ``cam2image`` 和 ``showimage``。很快就会发现，两个程序传输图像的速率似乎都变慢了。这是默认 QoS 设置导致的行为。

在有损网络中强制使用可靠性策略，意味着发布者（本例中的 ``cam2image``）会持续重新发送网络数据包，直到收到消费者（即 ``showimage``）的确认。

现在尝试使用更合适的设置运行这两个程序。首先，使用 ``-p reliability:=best_effort`` 选项启用尽力而为通信。此时发布者只会尝试发送网络数据包，不再等待消费者确认。可以看到，``showimage`` 端会丢弃部分图像帧，因此运行 ``showimage`` 的终端中帧编号不再连续：

.. image:: https://raw.githubusercontent.com/ros2/demos/{REPOS_FILE_BRANCH}/image_tools/doc/qos-best-effort.png
   :target: https://raw.githubusercontent.com/ros2/demos/{REPOS_FILE_BRANCH}/image_tools/doc/qos-best-effort.png
   :alt: 尽力而为模式下的图像传输

完成后，记得删除队列规则：

.. code-block:: console

   $ sudo tc qdisc delete dev lo root netem loss 5%