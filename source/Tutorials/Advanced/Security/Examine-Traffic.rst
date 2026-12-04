.. redirect-from::

    Tutorials/Security/Examine-Traffic

.. _Examine-Traffic:

检查网络流量
============

**目标：** 捕获并检查原始 ROS 2 网络流量。

**教程级别：** 高级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

概述
----

ROS 2 通信安全的核心目标是保护节点之间的通信。前面的教程已经启用了安全机制，但如何实际确认网络流量是否已加密？本教程将捕获实时网络流量，展示加密和未加密流量之间的区别。

.. note::

  rmw_fastrtps_cpp 默认使用共享内存传输，以提升同一主机上端点之间的传输性能。安全 enclave 仍然会生效，数据也仍然会加密，但由于数据不会经过网络接口，因此无法捕获实时网络流量。

  如果使用 rmw_fastrtps_cpp，需要让发布者和订阅者运行在不同主机上，或者通过启用 UDP 传输和 Fast-DDS XML 配置禁用共享内存传输。参考：https://fast-dds.docs.eprosima.com/en/latest/fastdds/transport/udp/udp.html#enabling-udp-transport 和 https://github.com/ros2/rmw_fastrtps#full-qos-configuration。

前置条件
--------

本指南仅适用于 Linux，并假设已经 :doc:`安装 ROS 2 <../../../Installation>`。

运行演示
--------

安装 tcpdump
^^^^^^^^^^^^

首先在新终端窗口中安装 tcpdump。这是一个用于捕获和显示网络流量的命令行工具。本教程使用 tcpdump 命令进行说明，也可以使用 Wireshark 等图形化工具捕获和分析流量。

.. code-block:: console

  $ sudo apt update
  $ sudo apt install tcpdump

通过多个 ssh 会话在同一台机器上运行以下命令。

启动 talker 和 listener
^^^^^^^^^^^^^^^^^^^^^^^

分别在两个终端中启动 talker 和 listener。此时不设置安全环境变量，因此这些会话未启用安全功能。

终端 1：

.. code-block:: console

  $ unset ROS_SECURITY_ENABLE
  $ ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker

终端 2：

.. code-block:: console

  $ unset ROS_SECURITY_ENABLE
  $ ros2 run demo_nodes_cpp listener --ros-args --enclave /talker_listener/listener

显示未加密的发现数据包
^^^^^^^^^^^^^^^^^^^^^^

talker 和 listener 运行后，打开另一个终端，启动 tcpdump 查看网络流量。读取原始网络流量属于特权操作，因此需要使用 sudo。

下面的命令使用 -X 打印数据包内容，使用 -i 监听所有网络接口，并且只捕获 UDP 7400 端口的流量。

.. code-block:: console

  $ sudo tcpdump -X -i any udp port 7400

这是一个发现数据报，表示 talker 正在查找订阅者。数据包中可以看到节点名称和 enclave 名称都是以明文传输的。还应该看到 listener 节点发送的类似发现数据报。

典型发现数据包的其他特征：

* 目标地址为 239.255.0.1，这是一个组播 IP 地址；ROS 2 默认使用组播流量进行发现。
* 根据 DDS-RTPS 规范，UDP 目标端口为 7400。
* 数据包包含 RTPS 标记，该标记同样由 DDS-RTPS 规范定义。规范地址：https://www.omg.org/spec/DDSI-RTPS/About-DDSI-RTPS/。

显示未加密的数据包
^^^^^^^^^^^^^^^^^^

使用 tcpdump 捕获非发现类 RTPS 数据包，可以过滤 UDP 7400 以上的端口：

.. code-block:: console

  $ sudo tcpdump -i any -X udp portrange 7401-7500

可以看到消息内容 Hello World: 2135 以明文发送。源地址和目标地址均为 localhost，因为两个节点运行在同一台机器上，并通过 localhost 接口发现了彼此。

启用加密
^^^^^^^^

停止 talker 和 listener 节点。设置安全环境变量后重新启动两个节点，以启用加密。

终端 1：

.. code-block:: console

  $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
  $ export ROS_SECURITY_ENABLE=true
  $ export ROS_SECURITY_STRATEGY=Enforce
  $ ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker

终端 2：

.. code-block:: console

  $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
  $ export ROS_SECURITY_ENABLE=true
  $ export ROS_SECURITY_STRATEGY=Enforce
  $ ros2 run demo_nodes_cpp listener --ros-args --enclave /talker_listener/listener

显示已加密的发现数据包
^^^^^^^^^^^^^^^^^^^^^^

再次运行前面使用的 tcpdump 命令，检查启用加密后的发现流量。典型发现数据包会明显更大，并包含可用于在 ROS 节点之间建立加密连接的信息。其中实际上包含启用安全功能时创建的部分安全配置文件。

更多背景请参阅论文 Network Reconnaissance and Vulnerability Excavation of Secure DDS Systems：https://arxiv.org/abs/1908.05310。

显示已加密的数据包
^^^^^^^^^^^^^^^^^^

现在使用 tcpdump 捕获数据包：

.. code-block:: console

  $ sudo tcpdump -i any -X udp portrange 7401-7500

该 RTPS 数据包中的数据已经全部加密。除了数据包本身，还应该看到包含节点名称和 enclave 名称的其他数据包。这些数据包支持参数和服务等 ROS 功能。可以通过安全策略控制这些数据包的加密选项。
数据包内容示例
--------------

以下是未启用安全机制时捕获的发现数据报示例。可以看到，数据包中包含节点名称和 enclave 名称等明文信息：

.. code-block:: text

   20:18:04.400770 IP 8_xterm.46392 > 239.255.0.1.7400: UDP, length 252
     0x0000:  4500 0118 d48b 4000 0111 7399 c0a8 8007  E.....@...s.....
     0x0010:  efff 0001 b538 1ce8 0104 31c6 5254 5053  .....8....1.RTPS
     ...
     0x00c0:  5800 0400 3f0c 3f0c 6200 1c00 1800 0000  X...?.?.b.......
     0x00d0:  2f74 616c 6b65 725f 6c69 7374 656e 6572  /talker_listener
     0x00e0:  2f74 616c 6b65 7200 2c00 2800 2100 0000  /talker.,.(.!...
     0x00f0:  656e 636c 6176 653d 2f74 616c 6b65 725f  enclave=/talker_
     0x0100:  6c69 7374 656e 6572 2f74 616c 6b65 723b  listener/talker;
     0x0110:  0000 0000 0100 0000                      ........

未加密的 RTPS 数据消息也会直接暴露消息正文，例如以下数据包包含明文 ``Hello World: 2135``：

.. code-block:: text

   20:49:17.927303 IP localhost.46392 > localhost.7415: UDP, length 84
     0x0000:  4500 0070 5b53 4000 4011 e127 7f00 0001  E..p[S@.@..'....
     0x0010:  7f00 0001 b538 1cf7 005c fe6f 5254 5053  .....8...\\.oRTPS
     0x0020:  0203 010f 010f 4874 e752 0000 0100 0000  ......Ht.R......
     0x0030:  0901 0800 cdee b760 5bf3 5aed 1505 3000  .......`[.Z...0.
     0x0040:  0000 1000 0000 1204 0000 1203 0000 0000  ................
     0x0050:  5708 0000 0001 0000 1200 0000 4865 6c6c  W...........Hell
     0x0060:  6f20 576f 726c 643a 2032 3133 3500 0000  o.World:.2135...

启用安全机制后，发现数据包会包含身份验证和权限信息，数据包长度也会明显增加。下面是加密发现数据报的示例：

.. code-block:: text

   21:09:07.336617 IP 8_xterm.60409 > 239.255.0.1.7400: UDP, length 596
     0x0000:  4500 0270 c2f6 4000 0111 83d6 c0a8 8007  E..p..@.........
     0x0010:  efff 0001 ebf9 1ce8 025c 331e 5254 5053  .........\\3.RTPS
     0x0020:  0203 010f bbdd 199c 7522 b6cb 699f 74ae  ........u"..i.t.
     ...
     0x00c0:  5800 0400 3f0c ff0f 6200 2000 1a00 0000  X...?...b.......
     0x00d0:  2f74 616c 6b65 725f 6c69 7374 656e 6572  /talker_listener
     0x00e0:  2f6c 6973 7465 6e65 7200 0000 2c00 2800  /listener...,.(.
     0x00f0:  2300 0000 656e 636c 6176 653d 2f74 616c  #...enclave=/tal
     0x0100:  6b65 725f 6c69 7374 656e 6572 2f6c 6973  ker_listener/lis
     0x0110:  7465 6e65 723b 0000 0110 c400 1400 0000  tener;..........
     0x0120:  4444 533a 4175 7468 3a50 4b49 2d44 483a  DDS:Auth:PKI-DH:
     0x0130:  312e 3000 0400 0000 0c00 0000 6464 732e  1.0.........dds.
     ...
     0x0230:  1100 0000 6464 732e 7065 726d 5f63 612e  ....dds.perm_ca.
     0x0240:  616c 676f 0000 0000 0d00 0000 4543 4453  algo........ECDS
     0x0250:  412d 5348 4132 3536 0000 0000 0000 0000  A-SHA256........
     0x0260:  0510 0800 0700 0080 0600 0080 0100 0000  ................

下面是加密后的数据报示例。与未加密数据报不同，消息正文不再以明文形式出现：

.. code-block:: text

   21:18:14.531102 IP localhost.54869 > localhost.7415: UDP, length 328
     0x0000:  4500 0164 bb42 4000 4011 8044 7f00 0001  E..d.B@.@..D....
     0x0010:  7f00 0001 d655 1cf7 0150 ff63 5254 5053  .....U...P.cRTPS
     0x0020:  0203 010f daf7 10ce d977 449b bb33 f04a  .........wD..3.J
     0x0030:  3301 1400 0000 0003 492a 6066 8603 cdb5  3.......I*`f....
     0x0040:  9df6 5da6 8402 2136 0c01 1400 0000 0000  ..]...!6........
     0x0050:  0203 010f daf7 10ce d977 449b bb33 f04a  .........wD..3.J
     ...
     0x0130:  7905 d390 3201 1400 3ae5 0b60 3906 967e  y...2...:..`9..~
     0x0140:  5b17 fd42 de95 54b9 0000 0000 3401 1400  [..B..T.....4...
     0x0150:  42ae f04d 0559 84c5 7116 1c51 91ba 3799  B..M.Y..q..Q..7.
     0x0160:  0000 0000                                ....

这些数据包示例展示了启用安全机制前后的差异：发现数据包会携带用于建立安全连接的认证与权限信息，而 RTPS 数据消息的内容则被加密。