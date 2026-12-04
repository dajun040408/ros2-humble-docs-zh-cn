.. redirect-from::

    Tutorials/Security/Introducing-ros2-security

.. _sros2:
.. _ROS-2-Security-Tutorials:

配置安全机制
============

**目标：** 使用 sros2 配置 ROS 2 安全机制。

**教程级别：** 高级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

sros2 软件包提供了在 DDS-Security 基础上使用 ROS 2 的工具和说明。安全功能已经在 Linux、macOS、Windows 等平台以及 C++、Python 等语言环境中进行测试。SROS2 的设计目标是支持任何安全中间件，但并非所有中间件都是开源的，实际支持情况也取决于所使用的 ROS 发行版。

安装
----

通常，按照 :doc:`ROS 2 安装指南 <../../../Installation>` 和 :doc:`环境配置指南 <../../Beginner-CLI-Tools/Configuring-ROS2-Environment>` 完成安装后，即可使用安全功能。如果计划从源码安装，需要安装 OpenSSL 1.0.2g 或更高版本。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ sudo apt update
      $ sudo apt install libssl-dev

  .. group-tab:: macOS

    .. code-block:: console

      $ brew install openssl
      $ export DYLD_LIBRARY_PATH=$(brew --prefix openssl)/lib:$DYLD_LIBRARY_PATH
      $ export OPENSSL_ROOT_DIR=$(brew --prefix openssl)

  .. group-tab:: Windows

    请按照 :ref:`Windows 安装前置依赖 <windows-install-binary-installing-prerequisites>` 安装 OpenSSL。

Fast DDS 需要额外的 CMake 标志来构建安全插件：

.. code-block:: console

  $ colcon build --symlink-install --cmake-args -DSECURITY=ON --packages-select fastrtps rmw_fastrtps_cpp rmw_fastrtps_dynamic_cpp rmw_fastrtps_shared_cpp

选择其他中间件
^^^^^^^^^^^^^^

如果不使用默认中间件实现，请先 :doc:`切换 RMW 实现 <../../../Installation/RMW-Implementations/>`。ROS 2 允许在运行时切换 RMW 实现。有关不同中间件实现的使用方法，请参阅 `多个 RMW 实现使用指南 <../../../How-To-Guides/Working-with-multiple-RMW-implementations>`__。不同供应商之间不支持安全通信。

运行演示
--------

创建用于保存安全文件的目录：

.. code-block:: console

  $ mkdir ~/sros2_demo
  $ cd ~/sros2_demo
  $ ros2 security create_keystore demo_keystore

为 talker 和 listener 节点创建密钥和证书：

.. code-block:: console

  $ ros2 security create_enclave demo_keystore /talker_listener/talker
  $ ros2 security create_enclave demo_keystore /talker_listener/listener

如果 Windows 上出现 unable to write 'random state'，请设置环境变量：

.. code-block:: console

  $ set RANDFILE=C:\dev\ros2\sros2_demo\.rnd

配置环境变量，使中间件能够定位加密材料并启用安全机制。有关变量说明，请参阅 `ROS 2 DDS-Security 集成设计文档 <https://design.ros2.org/articles/ros2_dds_security.html>`__。

.. code-block:: console

  $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
  $ export ROS_SECURITY_ENABLE=true
  $ export ROS_SECURITY_STRATEGY=Enforce

Windows 环境请使用 set 命令设置相同变量，并将密钥库路径改为 Windows 路径。每个用于演示的终端都必须设置这些变量。

启动 talker 节点：

.. code-block:: console

  $ ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker

在另一个终端中启动 listener 节点：

.. code-block:: console

  $ ros2 run demo_nodes_py listener --ros-args --enclave /talker_listener/listener

现在，两个节点将通过身份验证和加密进行通信。可以使用 tcpdump 或 Wireshark 检查网络数据包，验证消息是否已加密。可以任意切换使用 C++（demo_nodes_cpp）或 Python（demo_nodes_py）软件包。
使用 ros2cli 访问安全网络
-------------------------

如果希望使用 ``ros2cli`` 与启用了安全机制的 ROS 2 网络交互，需要通过环境变量 ``ROS_SECURITY_ENCLAVE_OVERRIDE`` 为 CLI 指定一个 enclave。

打开另一个终端，设置以下环境变量：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

       $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
       $ export ROS_SECURITY_ENABLE=true
       $ export ROS_SECURITY_STRATEGY=Enforce
       $ export ROS_SECURITY_ENCLAVE_OVERRIDE=/talker_listener/listener

  .. group-tab:: macOS

    .. code-block:: console

       $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
       $ export ROS_SECURITY_ENABLE=true
       $ export ROS_SECURITY_STRATEGY=Enforce
       $ export ROS_SECURITY_ENCLAVE_OVERRIDE=/talker_listener/listener

  .. group-tab:: Windows

    .. code-block:: console

       $ set ROS_SECURITY_KEYSTORE=%cd%/demo_keystore
       $ set ROS_SECURITY_ENABLE=true
       $ set ROS_SECURITY_STRATEGY=Enforce
       $ set ROS_SECURITY_ENCLAVE_OVERRIDE=/talker_listener/listener

现在可以使用 ``ros2cli`` 与启用了安全机制的 ROS 2 网络交互。

查看节点列表：

.. code-block:: console

   $ ros2 node list --no-daemon --spin-time 3
   [INFO] [1733862009.410918416] [rcl]: Found security directory: /root/ros2_ws/colcon_ws/demo_keystore/enclaves/talker_listener/talker
   /listener
   /talker

查看话题列表：

.. code-block:: console

   $ ros2 topic list --no-daemon --spin-time 3
   [INFO] [1733861998.562163611] [rcl]: Found security directory: /root/ros2_ws/colcon_ws/demo_keystore/enclaves/talker_listener/talker
   /chatter
   /parameter_events
   /rosout

.. note::

   避免使用 ROS 2 Daemon，因为它可能没有配置安全 enclave。另外，安全 ROS 2 网络中的发现过程需要一定时间，因此应为 CLI 命令设置足够长的发现等待时间。

知识测验
--------

以下问题用于检查你对 ROS 2 安全配置行为的理解。

问题 1
^^^^^^

打开另一个终端，但**不要**设置安全相关环境变量，也就是不启用安全机制。然后启动 listener。预期会发生什么？

答案：

listener 能够启动，但不会收到任何消息。因为网络中的所有消息都已经加密，而没有启用安全机制的 listener 无法接收这些消息。

问题 2
^^^^^^

停止 listener，将环境变量 ``ROS_SECURITY_ENABLE`` 设置为 ``true``，然后重新启动 listener。这次预期会有什么结果？

答案：

listener 仍然能够启动，但不会收到消息。虽然已经启用安全机制，但没有正确配置安全环境，因为 ROS 无法定位密钥文件。

由于没有强制执行安全策略，listener 会以非安全模式启动。此时，配置正确的 talker 正在发送加密消息，而 listener 无法对其解密。

问题 3
^^^^^^

停止 listener，并将 ``ROS_SECURITY_STRATEGY`` 设置为 ``Enforce``。这次会发生什么？

答案：

listener 将无法启动。因为安全机制已经启用并且被强制执行，但安全配置仍然不完整，所以系统会抛出错误，而不是允许节点以非安全模式启动。

进一步学习
----------

如果希望进一步了解 ROS 2 安全机制，可以查看 `Secure Turtlebot2 Demo <https://github.com/ros-swg/turtlebot3_demo>`_。

该项目提供了一个可运行且相对完整的 ROS 2 安全机制实现，可以基于它尝试自己的安全场景。也可以通过提交 Pull Request 和 Issue，继续帮助改进 ROS 2 的安全支持。