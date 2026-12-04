.. redirect-from::

    Discovery-Server
    Tutorials/Discovery-Server/Discovery-Server

使用 Fast DDS Discovery Server 作为发现协议
===========================================

**目标：** 学习如何使用 Fast DDS Discovery Server 发现 ROS 2 节点。

**教程级别：** 高级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

从 ROS 2 Eloquent Elusor 开始，**Fast DDS Discovery Server** 提供了一种集中式动态发现机制，用来替代 DDS 默认采用的分布式发现机制。本教程介绍如何使用 Fast DDS Discovery Server 运行 ROS 2 示例。

如需了解可用的发现配置，请参阅 `Fast DDS 发现机制文档 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/discovery.html>`_，或阅读 `Fast DDS Discovery Server 专项文档 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/discovery_server.html#discovery-server>`_。

DDS 标准定义的 `Simple Discovery Protocol <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/simple.html>`_ 是标准发现协议，但在某些场景下存在已知缺点：

* **扩展性不足：** 随着节点数量增加，节点之间交换的数据包数量会显著增长。
* **依赖组播：** 需要网络具备 multicast（组播）能力，在 Wi-Fi 等场景中可能无法可靠工作。

**Fast DDS Discovery Server** 提供客户端-服务器架构，允许节点通过中间服务器相互发现。每个节点都作为一个*发现客户端*，将自身信息发送给一个或多个*发现服务器*，并从服务器接收其他节点的发现信息。这种方式能够减少发现相关的网络流量，同时不再要求网络具备组播能力。

.. image:: figures/ds_explanation.svg
   :align: center

这些发现服务器可以独立运行、相互复制，或彼此连接，从而在网络中提供冗余能力，避免单点故障。

Fast DDS Discovery Server v2
----------------------------

ROS 2 Foxy Fitzroy（2020 年 12 月）引入了 Fast DDS Discovery Server 的第二个版本。该版本增加了过滤功能，可以进一步减少发现消息的数量。服务器会根据不同节点发布和订阅的话题，判断两个节点是否需要通信；如果它们之间不存在通信可能，就可以不让它们相互发现。

下图展示了发现消息数量的减少：

.. image:: figures/ds1vs2.svg
   :align: center

这种架构能够显著减少服务器与客户端之间交换的消息数量。下图展示了 `RMF Clinic 演示 <https://github.com/open-rmf/rmf_demos#Clinic-World>`_ 在发现阶段的网络流量减少情况：

.. image:: figures/discovery_server_v2_performance.svg
   :align: center

要使用这一功能，可以通过 `Participant XML 配置 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/discovery_server.html#discovery-server>`_ 配置发现服务器。也可以使用 ``fastdds`` `命令行工具 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastddscli/cli/cli.html#discovery>`_ 和 `环境变量 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/env_vars/env_vars.html>`_ 进行配置，本教程采用后一种方式。有关发现服务器配置的详细说明，请参阅 `Fast DDS Discovery Server 文档 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/discovery_server.html#discovery-server>`_。

前置条件
--------

本教程假设你已经安装 ROS 2 Foxy 或更新版本，参阅 :doc:`安装说明 <../../../Installation>`。如果安装的 ROS 2 版本低于 Foxy，则无法使用 ``fastdds`` 工具。此时可以更新软件仓库以使用其他版本的 Fast DDS，或者通过 `Fast DDS XML QoS 配置 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/discovery/discovery_server.html#discovery-server>`_ 配置发现服务器。

运行本教程
----------

``talker-listener`` ROS 2 示例会创建一个 ``talker`` 节点，每秒发布一条“hello world”消息，以及一个接收这些消息的 ``listener`` 节点。

:doc:`加载 ROS 2 环境 <../../Beginner-CLI-Tools/Configuring-ROS2-Environment>` 后，即可使用命令行工具 ``fastdds``。该工具提供 `discovery 命令 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastddscli/cli/cli.html#discovery>`_，可用于启动发现服务器。服务器会管理连接到它的节点的发现过程。

.. important::

   每次打开新终端时，都不要忘记 :doc:`加载 ROS 2 环境 <../../Beginner-CLI-Tools/Configuring-ROS2-Environment>`。

启动发现服务器
^^^^^^^^^^^^^^

首先启动一个发现服务器，服务器 ID 为 0，端口为 11811（默认端口），并监听所有可用网络接口。

打开一个新终端并运行：

.. code-block:: console

   $ fastdds discovery --server-id 0

启动 listener 节点
^^^^^^^^^^^^^^^^^^^

运行 listener 示例，使其监听 ``/chatter`` 话题。

在新终端中，将环境变量 ``ROS_DISCOVERY_SERVER`` 设置为发现服务器地址。（不要忘记在每个新终端中加载 ROS 2 环境。）

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER=127.0.0.1:11811

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER=127.0.0.1:11811

启动 listener 节点。使用参数 ``--remap __node:=listener_discovery_server`` 修改本教程中节点的名称：

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener_discovery_server

这将创建一个 ROS 2 节点。该节点会自动创建发现服务器客户端，并连接到前面启动的服务器，通过服务器执行发现，而不是使用组播。

启动 talker 节点
^^^^^^^^^^^^^^^^

打开另一个新终端，像前面一样设置 ``ROS_DISCOVERY_SERVER`` 环境变量，使节点启动时创建发现客户端。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER=127.0.0.1:11811

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER=127.0.0.1:11811

然后运行 talker 节点：

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker_discovery_server

现在应该可以看到 talker 发布“hello world”消息，而 listener 能够接收到这些消息。

演示 Discovery Server 的运行效果
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

到目前为止，还无法直观看出该示例与标准 talker-listener 示例之间的区别。为了清楚地展示这一点，可以再运行一个没有连接发现服务器的节点。

在新终端中启动另一个 listener（默认监听 ``/chatter`` 话题），并检查它是否连接到了已经运行的 talker：

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=simple_listener

新的 listener 节点不应该收到前面发现服务器 talker 发布的“hello world”消息。

最后，为了验证系统正常运行，可以使用默认的 DDS 分布式发现机制（Simple Discovery Protocol）启动另一个 talker：

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=simple_talker

现在应该可以看到 ``simple_listener`` 接收到 ``simple_talker`` 发布的“hello world”消息，但不会接收到 ``talker_discovery_server`` 发布的消息。

使用可视化工具 ``rqt_graph``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

可以使用 ``rqt_graph`` 工具验证节点及其结构。注意：如果希望通过 Discovery Server 协议查看 ``listener_discovery_server`` 和 ``talker_discovery_server`` 节点，必须在启动 ``rqt_graph`` 之前设置 ``ROS_DISCOVERY_SERVER`` 环境变量。

高级用法
--------

以下部分将介绍 Discovery Server 的不同功能，帮助你构建具有网络冗余能力的发现服务器架构。

服务器冗余
^^^^^^^^^^

通过 ``fastdds`` 工具可以创建多个发现服务器。发现客户端（ROS 节点）可以根据需要连接到任意数量的服务器。这样就能建立具有冗余能力的网络，即使部分服务器或节点意外关闭，系统仍然可以工作。下图展示了一种简单的服务器冗余架构：

.. image:: figures/ds_redundancy_example.svg
   :align: center

在多个终端中分别运行以下命令，建立与冗余服务器的通信：

.. code-block:: console

   $ fastdds discovery --server-id 0 --udp-address 127.0.0.1 --udp-port 11811

.. code-block:: console

   $ fastdds discovery --server-id 1 --udp-address 127.0.0.1 --udp-port 11888

.. important::

   **理解服务器 ID 与环境变量位置的对应关系**

   ``ROS_DISCOVERY_SERVER`` 环境变量使用分号分隔的列表，每个位置对应一个服务器 ID。服务器 ID 由该分号分隔列表中的索引位置决定（从 0 开始），而不是由服务器启动的先后顺序决定。

   * ``--server-id 0``：第一个位置，不需要前导分号。
   * ``--server-id 1``：第二个位置，需要一个前导分号。
   * ``--server-id 2``：第三个位置，需要两个前导分号。

   示例：

   * ID 为 0：``ROS_DISCOVERY_SERVER="127.0.0.1:11811"``
   * ID 为 1：``ROS_DISCOVERY_SERVER=";127.0.0.1:11888"``
   * ID 为 2：``ROS_DISCOVERY_SERVER=";;127.0.0.1:11999"``
   * 同时连接 ID 为 0 和 1 的服务器：``ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"``

   如果服务器 ID 与环境变量中的位置不匹配，客户端将无法连接到服务器。

在 Linux 或 Windows 终端中设置环境变量：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

启动 talker：

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker

在另一个终端中设置相同的环境变量，然后启动 listener：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener

现在，即使其中一台服务器发生故障，系统仍然具有发现能力，节点也能够继续发现彼此。

备用服务器
^^^^^^^^^^

Fast DDS Discovery Server 支持创建具有备份功能的服务器。服务器关闭后，可以利用备份数据恢复此前保存的状态。

.. image:: figures/ds_backup_example.svg
   :align: center

在不同终端中运行以下命令，建立与备份服务器的通信：

.. code-block:: console

   $ fastdds discovery --server-id 0 --udp-address 127.0.0.1 --udp-port 11811 --backup

在 Linux 或 Windows 终端中设置发现服务器地址：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

启动 talker：

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker

然后在另一个终端中设置相同的环境变量并启动 listener：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener

发现服务器的工作目录（即启动服务器时所在的目录）中会创建多个备份文件。其中两个 SQLite 文件和两个 JSON 文件包含重新启动服务器并恢复故障服务器状态所需的信息。这样可以避免重新执行发现过程，也不会丢失已有信息。

发现分区
^^^^^^^^

可以将发现服务器通信划分为不同的虚拟分区。也就是说，只有当两个端点之间存在共享的发现服务器，或存在由多个发现服务器组成的连接网络时，它们才能发现彼此。

下面通过两个互相独立的服务器演示这一功能。架构如下图所示：

.. image:: figures/ds_partition_example.svg
   :align: center

在该架构中，``Listener 1`` 会连接 ``Talker 1`` 和 ``Talker 2``，因为它们共享 ``Server 1``。``Listener 2`` 会连接 ``Talker 1``，因为它们共享 ``Server 2``。但是，``Listener 2`` 不会收到 ``Talker 2`` 的消息，因为两者没有共享发现服务器，也不存在通过冗余服务器间接连接的发现服务器网络。

首先启动第一个服务器，监听 localhost 的默认端口 11811：

.. code-block:: console

   $ fastdds discovery --server-id 0 --udp-address 127.0.0.1 --udp-port 11811

在另一个终端中启动第二个服务器，监听 localhost 的另一个端口 11888：

.. code-block:: console

   $ fastdds discovery --server-id 1 --udp-address 127.0.0.1 --udp-port 11888

现在在不同终端中运行各个节点。使用 ``ROS_DISCOVERY_SERVER`` 环境变量决定每个节点连接到哪台服务器。注意，服务器 ID 必须与 `环境变量中的位置相匹配 <https://fast-dds.docs.eprosima.com/en/v2.1.0/fastdds/env_vars/env_vars.html>`_。

启动同时连接两台服务器的 talker_1：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker_1

启动同时连接两台服务器的 listener_1：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811;127.0.0.1:11888"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener_1

启动只连接 Server 1 的 talker_2：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker_2

启动只连接 Server 2 的 listener_2。注意 ID 为 1 的服务器对应环境变量列表中的第二个位置，因此值前面需要一个分号：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER=";127.0.0.1:11888"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER=";127.0.0.1:11888"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener_2

此时应该可以看到：``Listener 1`` 能够接收两个 talker 节点发布的消息；而 ``Listener 2`` 与 ``Talker 2`` 处于不同分区，因此无法接收它发布的消息。

.. note::

   两个端点（ROS 节点）一旦发现彼此，就不再需要它们之间持续存在发现服务器网络，也能够相互接收消息。

大量 Participant 的情况
^^^^^^^^^^^^^^^^^^^^^^^^

当同一主机上运行超过 100 个 DDS Participant（例如同时启动超过 100 个 ROS 2 `Context <http://design.ros2.org/articles/Node_to_Participant_mapping.html>`_）时，Participant 可能无法相互发现，并出现无响应的情况。该问题同时影响 Discovery Server 协议和 Simple Discovery Protocol。

.. note::

   每个 DDS *Participant* 对应一个 ROS 2 *Context*，而不是一个 ROS 2 *Node*。多个节点可以共享同一个 Context，并且每个进程通常默认创建一个 Context。因此，Participant 数量取决于进程（Context）的数量，而不是节点数量。

根本原因是 Fast DDS 的 ``mutation_tries`` 参数，默认值为 ``100``。该参数控制 Fast DDS 为每个 Participant 查找唯一单播监听端口时尝试的次数。当 Participant 数量超过 ``mutation_tries`` 时，端口分配会耗尽，新的 Participant 无法监听传入流量，实际上就无法接收网络数据。

.. warning::

   同一主机、同一 Domain 中的 Participant 数量超过 119 时，其监听端口会与下一个 Domain ID 的端口发生冲突。

要支持更多 Participant，可以通过 ``FASTDDS_DEFAULT_PROFILES_FILE`` 环境变量应用以下 XML 配置，提高 ``mutation_tries`` 的值：

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8" ?>
   <dds xmlns="http://www.eprosima.com">
     <profiles>
       <participant profile_name="participant_profile" is_default_profile="true">
         <rtps>
           <builtin>
             <mutation_tries>1000</mutation_tries>
           </builtin>
         </rtps>
       </participant>
     </profiles>
   </dds>

将该文件保存为例如 ``large_scale_configuration.xml``，并在启动节点之前设置环境变量：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export FASTDDS_DEFAULT_PROFILES_FILE=large_scale_configuration.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ set FASTDDS_DEFAULT_PROFILES_FILE=large_scale_configuration.xml

.. note::

   ``mutation_tries`` 的值至少应设置为计划在同一主机上运行的 Participant 数量。将其设置得高于实际需要不会产生负面影响。该配置必须应用于系统中的**所有 Participant**，但发现服务器除外，因为启动服务器时已经为其配置了专用单播端口。

更多信息请参阅 `Fast DDS Participant 配置文档 <https://fast-dds.docs.eprosima.com/en/latest/fastdds/xml_configuration/xml_configuration.html>`_。

ROS 2 内省
----------

`ROS 2 命令行接口 <https://github.com/ros2/ros2cli>`_ 提供多种内省工具，用于分析 ROS 2 网络的行为。这些工具（例如 ``ros2 bag record``、``ros2 topic list`` 等）有助于理解 ROS 2 网络的运行状态。

这些工具中的大多数会使用 DDS Simple Discovery 与网络中的所有 Participant 交换话题信息。在 Simple Discovery 中，网络中的每个 Participant 都会与其他 Participant 建立发现关系。

但新的 Discovery Server v2 采用网络流量削减机制，会限制彼此没有共享话题的 Participant 之间交换发现数据。这意味着节点只有在某个话题上具有 Writer 或 Reader 时，才会接收该话题的发现数据。

大多数 ROS 2 CLI 工具都需要在网络中创建一个节点（部分工具依赖正在运行的 ROS 2 daemon，另一些工具会创建自己的节点）。因此，使用 Discovery Server v2 时，这些节点可能无法获得网络中的全部信息，导致 CLI 工具功能受限。

Discovery Server v2 允许每个 Participant 以 **Super Client（超级客户端）** 模式运行。Super Client 是一种连接到 Server 的 Client，但它会接收所有可用的发现信息，而不只是自身需要的信息。

因此，可以将 ROS 2 内省工具配置为 Super Client，使其能够发现网络中所有使用 Discovery Server 协议的实体。

.. note::

   本节使用 *Participant* 表示 DDS 实体。每个 DDS *Participant* 对应一个 ROS 2 *Context*，后者是 ROS 2 对 DDS 的抽象。`Node <ROS2Nodes>` 是依赖 DDS 通信接口（``DataWriter`` 和 ``DataReader``）的 ROS 2 实体。一个 Participant 可以包含多个 ROS 2 Node。更多信息请参阅 `Node to Participant 映射设计文档 <http://design.ros2.org/articles/Node_to_Participant_mapping.html>`_。

与 Daemon 相关的工具
^^^^^^^^^^^^^^^^^^^^

ROS 2 Daemon 被多个 ROS 2 CLI 内省工具使用。它会创建自己的 Participant，并向网络图中添加一个 ROS 2 Node，以便接收发送给它的所有数据。

为了让使用 Discovery Server 机制时的 ROS 2 CLI 正常工作，需要将 ROS 2 Daemon 配置为 **Super Client**。本节将说明如何让 ROS 2 CLI 使用以 Super Client 模式运行的 ROS 2 Daemon。这样 Daemon 就可以发现完整的节点图，并接收所有话题和端点信息。

为此，需要使用 Fast DDS XML 配置文件配置 ROS 2 Daemon 和 CLI 工具。将以下 XML 配置文件保存到当前工作目录，文件名为 ``super_client_configuration_file.xml``。该文件会将使用它创建的每个 Participant 配置为 Super Client：

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8" ?>
   <dds>
     <profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
       <participant profile_name="super_client_profile" is_default_profile="true">
         <rtps>
           <builtin>
             <discovery_config>
               <discoveryProtocol>SUPER_CLIENT</discoveryProtocol>
               <discoveryServersList>
                 <RemoteServer prefix="44.53.00.5f.45.50.52.4f.53.49.4d.41">
                   <metatrafficUnicastLocatorList>
                     <locator>
                       <udpv4>
                         <address>127.0.0.1</address>
                         <port>11811</port>
                       </udpv4>
                     </locator>
                   </metatrafficUnicastLocatorList>
                 </RemoteServer>
               </discoveryServersList>
             </discovery_config>
           </builtin>
         </rtps>
       </participant>
     </profiles>
   </dds>

.. note::

   ``RemoteServer`` 标签中的 ``prefix`` 属性值应根据命令行中传入的服务器 ID 更新（参阅 `Fast DDS CLI 文档 <https://fast-dds.docs.eprosima.com/en/latest/fastddscli/cli/cli.html#discovery>`_）。上面的 XML 片段对应的服务器 ID 为 0。

首先，使用 `Fast DDS CLI <https://fast-dds.docs.eprosima.com/en/latest/fastddscli/cli/cli.html#discovery>`_ 启动 ID 为 0 的 Discovery Server：

.. code-block:: console

   $ fastdds discovery -i 0 -l 127.0.0.1 -p 11811

运行一个 talker 和一个 listener，使它们通过服务器相互发现。注意，``ROS_DISCOVERY_SERVER`` 的配置必须与 ``super_client_configuration_file.xml`` 中的服务器地址一致。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener

在另一个终端中设置相同环境变量，并启动 talker：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker

然后，使用 Super Client 配置启动 ROS 2 Daemon（记得在每个新终端中加载 ROS 2 安装环境）：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ set FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

.. code-block:: console

   $ ros2 daemon stop
   $ ros2 daemon start
   $ ros2 topic list
   $ ros2 node info /talker
   $ ros2 topic info /chatter
   $ ros2 topic echo /chatter

也可以使用 ROS 2 工具 ``rqt_graph`` 查看节点图（可能需要点击刷新按钮）：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ set FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

.. code-block:: console

   $ ros2 run rqt_graph rqt_graph

不使用 Daemon 的工具
^^^^^^^^^^^^^^^^^^^^

部分 ROS 2 CLI 工具不使用 ROS 2 Daemon。为了让这些工具连接 Discovery Server 并接收所需的全部话题信息，需要将它们配置为连接到 Server 的 **Super Client**。

沿用前面的配置，构建一个包含 talker 和 listener 的简单系统。首先启动 Server：

.. code-block:: console

   $ fastdds discovery -i 0 -l 127.0.0.1 -p 11811

然后在不同终端中运行 talker 和 listener。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp listener --ros-args --remap __node:=listener

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export ROS_DISCOVERY_SERVER="127.0.0.1:11811"

   .. group-tab:: Windows

      .. code-block:: console

         $ set ROS_DISCOVERY_SERVER="127.0.0.1:11811"

.. code-block:: console

   $ ros2 run demo_nodes_cpp talker --ros-args --remap __node:=talker

随后使用新的配置和 ``--no-daemon`` 选项继续运行 ROS 2 CLI。新创建的节点会连接现有 Server，并能够获取所有话题信息。由于 ROS 2 工具会通过 ``FASTRTPS_DEFAULT_PROFILES_FILE`` 配置，因此不需要导出 ``ROS_DISCOVERY_SERVER``。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ export FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

   .. group-tab:: Windows

      .. code-block:: console

         $ set FASTRTPS_DEFAULT_PROFILES_FILE=super_client_configuration_file.xml

.. code-block:: console

   $ ros2 topic list --no-daemon
   $ ros2 node info /talker --no-daemon --spin-time 2

比较 Fast DDS Discovery Server 与 Simple Discovery Protocol
------------------------------------------------------------

为了比较使用 Simple Discovery Protocol（DDS 默认的分布式发现机制）和 Discovery Server 时节点的运行情况，教程提供了两个脚本：它们会启动一个 talker 和多个 listener，并分析运行期间的网络流量。该实验要求系统安装 ``tshark``。

.. note::

   这些脚本仅支持 Linux，并且需要发现服务器关闭相关功能；该功能仅在高于 ROS 2 Foxy 所提供版本的 Fast DDS 中可用。要使用此功能，需要使用 Fast DDS v2.1.0 或更高版本编译 ROS 2。

这些脚本用于高级用途，其具体实现留给读者自行研究：

* :download:`Bash 网络流量生成脚本 <scripts/generate_discovery_packages.bash>`
* :download:`Python 3 图表生成脚本 <scripts/discovery_packets.py>`
* :download:`XML 配置文件 <scripts/no_intraprocess_configuration.xml>`

运行 Bash 脚本时，将 ROS 2 的 ``setup.bash`` 文件路径作为参数传入。脚本会生成 Simple Discovery 的流量跟踪数据。再运行一次脚本，并将第二个参数设置为 ``SERVER``，即可生成使用 Discovery Server 时的跟踪数据。

.. note::

   根据 ``tcpdump`` 的配置，该脚本可能需要 ``sudo`` 权限，才能读取网络设备上的流量。

完成两次运行后，执行 Python 脚本生成类似下图的图表：

.. code-block:: console

   $ export FASTRTPS_DEFAULT_PROFILES_FILE="no_intraprocess_configuration.xml"
   $ sudo bash generate_discovery_packages.bash ~/ros2/install/local_setup.bash
   $ sudo bash generate_discovery_packages.bash ~/ros2/install/local_setup.bash SERVER
   $ python3 discovery_packets.py

.. image:: figures/discovery_packets.svg
   :align: center

该图表是某次特定实验的结果。读者可以自行运行脚本并生成结果进行比较。可以明显看出，使用发现服务时网络流量有所减少。

流量减少的原因在于：不再要求每个节点向网络中的所有其他节点广播自身信息，并等待每个节点的响应。在大型架构中，这种交互会产生大量流量。节点数量越多，该方法带来的流量减少效果越明显，因此这种架构比 Simple Discovery Protocol 更具扩展性。

新的 Fast DDS Discovery Server v2 从 Fast DDS v2.0.2 开始提供，并取代旧版发现服务器。在新版本中，彼此没有共享话题的节点将自动不会相互发现，从而省去连接这些节点及其端点所需的全部发现数据。上面的实验没有展示这一情况，但即便如此，仍然可以看到网络流量大幅减少，这主要得益于 ROS 2 节点内部基础设施话题所产生的发现流量也被降低。