Webots 安装（macOS）
====================

**目标：** 在 macOS 上安装 ``webots_ros2`` 并运行仿真示例。

**教程级别：** 高级

**预计时间：** 10 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

``webots_ros2`` 软件包提供 ROS 2 与 Webots 之间的接口。它包含多个子软件包，其中 ``webots_ros2_driver`` 可以启动 Webots 并与其通信。其他子软件包主要提供使用该接口的不同实现示例。本教程将介绍如何安装该软件包，并学习如何运行其中一个示例。

前置条件
--------

建议先了解初级教程中介绍的 ROS 基本概念，特别是 :doc:`创建工作空间 <../../../Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>` 和 :doc:`创建第一个 ROS 2 功能包 <../../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>`。

必须在 macOS 主机上原生安装 Webots，才能按照下面介绍的方式在虚拟机中使用 ``webots_ros2``。可以遵循 `官方安装流程 <https://cyberbotics.com/doc/guide/installation-procedure>`_，也可以 `从源码构建 <https://github.com/cyberbotics/webots/wiki/macOS-installation/>`_。

任务
----

在 macOS 上，使用 UTM 虚拟机运行 Linux 版 ROS 2，通常比在 macOS 上原生安装 ROS 2 具有更好的使用体验。Webots 则应原生安装在 macOS 上，并与运行在虚拟机（VM）中的 ROS 节点通信。

这种方案可以让 Webots 使用 macOS 主机的原生 3D 硬件加速，而 ROS 2（包括 RViz）则运行在 Linux 虚拟机中。虚拟机通过 TCP 连接主机，以便启动 Webots；共享文件夹则用于将虚拟机中的世界文件和其他资源传递到运行 Webots 的 macOS 主机。

以下步骤介绍如何创建虚拟机，并在其中安装已发布的 ``webots_ros2`` 软件包。也可以选择从源码安装。在 :ref:`预配置镜像 <webots-macos-preconfigured-images>` 一节中，还提供了 Webots R2023a 起各版本的预配置镜像。

1. 创建虚拟机镜像
^^^^^^^^^^^^^^^^^

在 macOS 电脑上安装 UTM，可以从 `UTM 官方网站 <https://mac.getutm.app/>`_ 获取安装程序。

根据 ROS 2 发行版下载对应的 Ubuntu ISO 镜像：

* Humble 和 Rolling：`Ubuntu 22.04 <https://cdimage.ubuntu.com/jammy/daily-live/current/>`_。
* Foxy：`Ubuntu 20.04 <https://cdimage.ubuntu.com/focal/daily-live/pending/>`_。

请确保下载的镜像与 CPU 架构相匹配。

在 UTM 软件中执行以下操作：

* 创建新的虚拟机镜像，并选择 ``Virtualize``（虚拟化）选项。
* 在 ``Boot ISO Image`` 字段中选择刚才下载的 ISO 镜像。
* 硬件设置保持默认值，包括禁用硬件加速。
* 在 ``Shared Directory``（共享目录）页面中，选择一个文件夹，用于 ``webots_ros2`` 在主机和虚拟机之间传递所有 Webots 资源。本例选择 ``/Users/username/shared``。
* 其余参数保持默认值。
* 启动虚拟机。注意：每次启动虚拟机时，都可以重新选择共享文件夹。
* 首次启动虚拟机时，安装 Ubuntu 并为账户选择用户名。本例使用 ``ubuntu``。
* Ubuntu 安装完成后，关闭虚拟机，从 CD/DVD 字段中移除 ISO 镜像，然后重新启动虚拟机。

2. 配置虚拟机
^^^^^^^^^^^^^

本节将在虚拟机中安装 ROS 2，并配置共享文件夹。以下所有命令都需要在虚拟机内部执行。

* 在已启动的虚拟机中打开终端，并按照 :doc:`Ubuntu deb 安装指南 <../../../../Installation/Ubuntu-Install-Debs>` 安装所需的 ROS 2 发行版。

* 在虚拟机中创建一个目录，用作共享文件夹。本例使用 ``/home/ubuntu/shared``：

  .. code-block:: console

      $ mkdir /home/ubuntu/shared

* 执行以下命令，将该目录挂载到主机共享目录。若你的共享目录路径不同，请相应修改命令：

  .. code-block:: console

      $ sudo mount -t 9p -o trans=virtio share /home/ubuntu/shared -oversion=9p2000.L

* 如果希望虚拟机启动时自动挂载该目录，可以将以下内容添加到 ``/etc/fstab``。如果共享目录路径不同，请相应修改：

  .. code-block:: text

      share     /home/ubuntu/shared     9p      trans=virtio,version=9p2000.L,rw,_netdev,nofail 0       0

* 必须始终设置环境变量 ``WEBOTS_SHARED_FOLDER``，否则该软件包无法在虚拟机中正常工作。该变量用于告诉 ``webots_ros2`` 主机和虚拟机之间共享文件夹的位置。

  变量值的格式为 ``<主机共享目录>:<虚拟机共享目录>``，其中前半部分是主机上的共享目录路径，后半部分是虚拟机中同一共享目录的路径。

  本例中设置为：

  .. code-block:: console

      $ export WEBOTS_SHARED_FOLDER=/Users/username/shared:/home/ubuntu/shared

  可以将该命令添加到 ``~/.bashrc`` 文件中，使每次打开新终端时自动设置该环境变量。

3. 安装 ``webots_ros2``
^^^^^^^^^^^^^^^^^^^^^^^

可以安装官方发布的 ``webots_ros2`` 软件包，也可以从 `GitHub 源码仓库 <https://github.com/cyberbotics/webots_ros2>`_ 安装最新版本。

.. tabs::

    .. group-tab:: 安装已发布的 ``webots_ros2`` 软件包

        在虚拟机终端中运行：

        .. code-block:: console

            $ sudo apt-get install ros-{DISTRO}-webots-ros2

    .. group-tab:: 从源码安装 ``webots_ros2``

        安装 Git：

        .. code-block:: console

            $ sudo apt-get install git

        创建 ROS 2 工作空间及其 ``src`` 目录：

        .. code-block:: console

            $ mkdir -p ~/ros2_ws/src

        加载 ROS 2 环境：

        .. code-block:: console

            $ source /opt/ros/{DISTRO}/setup.bash

        从 GitHub 获取源码：

        .. code-block:: console

            $ cd ~/ros2_ws
            $ git clone --recurse-submodules https://github.com/cyberbotics/webots_ros2.git src/webots_ros2

        安装软件包依赖：

        .. code-block:: console

            $ sudo apt install python3-pip python3-rosdep python3-colcon-common-extensions
            $ sudo rosdep init && rosdep update
            $ rosdep install --from-paths src --ignore-src --rosdistro {DISTRO}

        使用 ``colcon`` 构建软件包：

        .. code-block:: console

            $ colcon build

        加载该工作空间环境：

        .. code-block:: console

            $ source install/local_setup.bash

4. 启动 ``webots_ros2_universal_robot`` 示例
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如前面所述，该软件包使用共享文件夹，使虚拟机中的 ROS 2 能够与主机上的 Webots 通信。为了让虚拟机中的 ROS 软件包能够在主机上启动 Webots，需要运行一个本地 TCP 仿真服务器。

可以从 `webots-server 仓库 <https://github.com/cyberbotics/webots-server/blob/main/local_simulation_server.py>`_ 下载服务器脚本。

在主机（不是虚拟机）上打开一个新终端，将 Webots 安装目录设置到 ``WEBOTS_HOME`` 环境变量中（例如 ``/Applications/Webots.app``），然后启动服务器：

.. code-block:: console

    $ export WEBOTS_HOME=/Applications/Webots.app
    $ python3 local_simulation_server.py

在虚拟机中打开终端，执行以下命令启动软件包。

如果尚未加载 ROS 2 环境，先执行：

.. code-block:: console

    $ source /opt/ros/{DISTRO}/setup.bash

如果是从源码安装的，还需要加载 ROS 2 工作空间：

.. code-block:: console

    $ cd ~/ros2_ws
    $ source install/local_setup.bash

如果尚未在 ``~/.bashrc`` 中设置 ``WEBOTS_SHARED_FOLDER``，请在此处设置（详情参阅前面的章节）。请根据实际目录位置修改路径：

.. code-block:: console

    $ export WEBOTS_SHARED_FOLDER=/Users/username/shared:/home/ubuntu/shared

使用 ROS 2 launch 命令启动演示软件包，例如 ``webots_ros2_universal_robot``：

.. code-block:: console

    $ ros2 launch webots_ros2_universal_robot multirobot_launch.py

如果 Webots 被关闭，或者 ROS 2 进程被中断，本地服务器会自动等待下一次软件包启动，并清理共享文件夹，以便下一次运行使用。

.. _webots-macos-preconfigured-images:

预配置镜像
----------

如果不希望从头配置虚拟机，可以通过以下链接下载适用于不同 Webots 版本的预配置 UTM 镜像。

其中的 ``webots_ros2`` 是从官方软件仓库安装的发布版本（而不是从源码构建），通常是与对应 Webots 版本兼容的首个版本。你可以下载镜像后升级软件包，或者在需要时从源码安装。

* `Webots R2023a 对应版本 2023.0.2 <https://cyberbotics.com/files/ros2/webots_ros2_2023_0_2.utm.zip>`_（6.6 GB）
* `Webots R2023b 对应版本 2023.1.1 <https://cyberbotics.com/files/ros2/webots_ros2_2023_1_1.utm.zip>`_（8.0 GB）

将下载的镜像添加到 UTM 软件时，还应在下拉菜单中选择主机共享文件夹的路径，然后再启动虚拟机（例如 ``/Users/username/shared``）。

虚拟机启动后，必须始终设置 ``WEBOTS_SHARED_FOLDER`` 环境变量，软件包才能正常工作。该变量用于告诉 ``webots_ros2`` 主机与虚拟机之间共享文件夹的位置。

变量值格式为 ``<主机共享目录>:<虚拟机共享目录>``，前半部分是主机上的共享目录路径，后半部分是虚拟机中同一共享目录的路径。

在预配置镜像中，``WEBOTS_SHARED_FOLDER`` 已经写入 ``~/.bashrc``。你需要修改该变量，使其指向主机上实际使用的共享目录：

.. code-block:: console

    $ export WEBOTS_SHARED_FOLDER=/Users/username/shared:/home/ubuntu/shared