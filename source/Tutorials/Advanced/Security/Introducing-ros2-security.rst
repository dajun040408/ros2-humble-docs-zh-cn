.. redirect-from::

    Tutorials/Security/Introducing-ros2-security

.. _sros2:
.. _ROS-2-Security-Tutorials:

配置安全机制
============

**目标：** 使用 ``sros2`` 配置 ROS 2 安全机制。

**教程级别：** 高级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

``sros2`` 软件包提供了在 DDS-Security 基础上使用 ROS 2 的工具和说明。安全功能已经在 Linux、macOS、Windows 等平台以及 C++、Python 等语言环境中进行测试。

SROS2 的设计目标是支持任何安全中间件，但并非所有中间件都是开源的，实际支持情况也取决于所使用的 ROS 发行版。

安装
----

通常，按照 :doc:`ROS 2 安装指南 <../../../Installation>` 和 :doc:`环境配置指南 <../../Beginner-CLI-Tools/Configuring-ROS2-Environment>` 完成安装后，即可使用安全功能。如果计划从源码安装或切换中间件实现，需要注意以下事项。

从源码安装
^^^^^^^^^^

从源码安装前，需要安装较新版本的 OpenSSL（1.0.2g 或更高版本）：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ sudo apt update
      $ sudo apt install libssl-dev

  .. group-tab:: macOS

    .. code-block:: console

      $ brew install openssl

    运行 DDS-Security 演示时，需要确保 OpenSSL 位于库搜索路径中。运行以下命令，并考虑将其添加到 ``~/.bash_profile``：

    .. code-block:: console

      $ export DYLD_LIBRARY_PATH=$(brew --prefix openssl)/lib:$DYLD_LIBRARY_PATH
      $ export OPENSSL_ROOT_DIR=$(brew --prefix openssl)

  .. group-tab:: Windows

    如果尚未安装 OpenSSL，请按照 :ref:`Windows 安装前置依赖 <windows-install-binary-installing-prerequisites>` 中的说明进行安装。

Fast DDS 需要额外的 CMake 标志来构建安全插件，因此需要在 colcon 构建命令中传入以下参数：

.. code-block:: console

  $ colcon build --symlink-install --cmake-args -DSECURITY=ON --packages-select fastrtps rmw_fastrtps_cpp rmw_fastrtps_dynamic_cpp rmw_fastrtps_shared_cpp

选择其他中间件
^^^^^^^^^^^^^^

如果不使用默认中间件实现，请先 :doc:`切换 RMW 实现 <../../../Installation/RMW-Implementations/>`。

ROS 2 允许在运行时切换 RMW 实现。有关不同中间件实现的使用方法，请参阅 `多个 RMW 实现使用指南 <../../../How-To-Guides/Working-with-multiple-RMW-implementations>`__。

注意：不同供应商之间不支持安全通信。

运行演示
--------

1. 创建安全文件目录
^^^^^^^^^^^^^^^^^^

首先创建一个目录，用于存放本次演示所需的所有文件：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ mkdir ~/sros2_demo

  .. group-tab:: macOS

    .. code-block:: console

      $ mkdir ~/sros2_demo

  .. group-tab:: Windows

    .. code-block:: console

      $ md C:\dev\ros2\sros2_demo

2. 创建密钥库
^^^^^^^^^^^^^

使用 ``sros2`` 工具创建密钥库。密钥库中的文件将用于为 ROS 2 计算图中的所有参与者启用安全机制。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ cd ~/sros2_demo
      $ ros2 security create_keystore demo_keystore

  .. group-tab:: macOS

    .. code-block:: console

      $ cd ~/sros2_demo
      $ ros2 security create_keystore demo_keystore

  .. group-tab:: Windows

    .. code-block:: console

      $ cd sros2_demo
      $ ros2 security create_keystore demo_keystore

3. 生成密钥和证书
^^^^^^^^^^^^^^^^^

创建密钥库后，需要为每个启用安全机制的节点创建密钥和证书。本演示涉及 ``talker`` 和 ``listener`` 两个节点。

此命令使用 ``create_enclave`` 功能，下一篇教程将对此进行更详细的介绍。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ ros2 security create_enclave demo_keystore /talker_listener/talker
      $ ros2 security create_enclave demo_keystore /talker_listener/listener

  .. group-tab:: macOS

    .. code-block:: console

      $ ros2 security create_enclave demo_keystore /talker_listener/talker
      $ ros2 security create_enclave demo_keystore /talker_listener/listener

  .. group-tab:: Windows

    .. code-block:: console

      $ ros2 security create_enclave demo_keystore /talker_listener/talker
      $ ros2 security create_enclave demo_keystore /talker_listener/listener

如果出现 ``unable to write 'random state'`` 错误，请设置环境变量 ``RANDFILE``：

.. code-block:: console

      $ set RANDFILE=C:\dev\ros2\sros2_demo\.rnd

然后重新运行上面的命令。

4. 配置环境变量
^^^^^^^^^^^^^^^

以下三个环境变量使中间件能够定位加密材料、启用安全机制，并可选择强制执行安全策略。这些变量及其他安全相关环境变量的说明，请参阅 `ROS 2 DDS-Security 集成设计文档 <https://design.ros2.org/articles/ros2_dds_security.html>`_。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
      $ export ROS_SECURITY_ENABLE=true
      $ export ROS_SECURITY_STRATEGY=Enforce

  .. group-tab:: macOS

    .. code-block:: console

      $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
      $ export ROS_SECURITY_ENABLE=true
      $ export ROS_SECURITY_STRATEGY=Enforce

  .. group-tab:: Windows

    .. code-block:: console

      $ set ROS_SECURITY_KEYSTORE=%cd%/demo_keystore
      $ set ROS_SECURITY_ENABLE=true
      $ set ROS_SECURITY_STRATEGY=Enforce

演示中使用的每个终端都必须设置这些变量。为了方便，也可以将它们添加到终端启动环境中。

5. 运行 ``talker/listener`` 演示
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

首先启动 talker 节点：

.. code-block:: console

  $ ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker

在另一个终端中启动 ``listener`` 节点。该终端中的环境变量也必须按照第 4 步正确设置：

.. code-block:: console

  $ ros2 run demo_nodes_py listener --ros-args --enclave /talker_listener/listener

现在，这两个节点将通过身份验证和加密进行通信！如果查看网络数据包内容（例如使用另一篇教程介绍的 ``tcpdump`` 或 ``Wireshark``），就可以看到消息已经加密。

可以根据需要任意切换使用 C++（``demo_nodes_cpp``）或 Python（``demo_nodes_py``）软件包。

这些节点能够通信，是因为我们已经为它们创建了适当的密钥和证书。

在回答下面的问题以及使用 ``ros2cli`` 时，请保持两个节点继续运行。

6. 使用 ``ros2cli`` 访问安全网络
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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

.. code-block:: console

  $ ros2 node list --no-daemon --spin-time 3
  [INFO] [1733862009.410918416] [rcl]: Found security directory: /root/ros2_ws/colcon_ws/demo_keystore/enclaves/talker_listener/talker
  /listener
  /talker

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

.. tabs::

  .. group-tab:: 问题 1

    打开另一个终端，但**不要**设置环境变量，也就是不启用安全机制。然后启动 listener。你预计会发生什么？

  .. group-tab:: 答案 1

    listener 能够启动，但不会收到任何消息。因为网络中的所有消息都已经加密，而没有启用安全机制的 listener 无法接收这些消息。

.. tabs::

  .. group-tab:: 问题 2

    停止 listener，将环境变量 ``ROS_SECURITY_ENABLE`` 设置为 ``true``，然后重新启动 listener。这次预期会有什么结果？

  .. group-tab:: 答案 2

    listener 仍然能够启动，但不会收到消息。虽然已经启用安全机制，但安全配置并不完整，因为 ROS 无法定位密钥文件。

    由于没有强制执行安全策略，listener 会以非安全模式启动。此时，配置正确的 talker 正在发送加密消息，而 listener 无法对其解密。

.. tabs::

  .. group-tab:: 问题 3

    停止 listener，并将 ``ROS_SECURITY_STRATEGY`` 设置为 ``Enforce``。这次会发生什么？

  .. group-tab:: 答案 3

    listener 将无法启动。因为安全机制已经启用并被强制执行，但安全配置仍然不完整，所以系统会抛出错误，而不是允许节点以非安全模式启动。

进一步学习
----------

如果希望进一步了解 ROS 2 安全机制，可以查看 `Secure Turtlebot2 Demo <https://github.com/ros-swg/turtlebot3_demo>`_。

该项目提供了一个可运行且相对完整的 ROS 2 安全机制实现，可以基于它尝试自己的安全场景。也可以通过提交 Pull Request 和 Issue，继续帮助改进 ROS 2 的安全支持。