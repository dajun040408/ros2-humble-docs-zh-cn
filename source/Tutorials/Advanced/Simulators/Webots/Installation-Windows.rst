Windows 安装 Webots ROS 2 接口
===============================

**目标：** 安装 ``webots_ros2`` 软件包，并在 Windows 上运行仿真示例。

**教程级别：** 高级

**预计时间：** 10 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

``webots_ros2`` 软件包提供 ROS 2 与 Webots 之间的接口。它包含多个子软件包，其中 ``webots_ros2_driver`` 允许 ROS 节点与 Webots 通信。其他子软件包主要是示例，展示如何通过该接口实现不同功能。本教程将介绍软件包安装和示例运行。

前置条件
--------

建议先了解初级教程中介绍的 ROS 基本概念。特别是 :doc:`创建工作空间 <../../../Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>` 和 :doc:`创建第一个 ROS 2 功能包 <../../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>`。

使用 ``webots_ros2`` 软件包前，需要安装 Webots。可以按照 `官方安装流程 <https://cyberbotics.com/doc/guide/installation-procedure>`_ 操作，也可以 `从源码构建 <https://github.com/cyberbotics/webots/wiki/Windows-installation/>`_。

也可以让 ``webots_ros2`` 自动下载 Webots。当启动软件包中的示例且系统未找到 Webots 安装时，会出现自动安装选项。

Webots 的多个安装版本
^^^^^^^^^^^^^^^^^^^^^

如果安装了多个 Webots 版本，ROS 2 会按以下顺序查找 Webots：

#. 如果设置了 ``ROS2_WEBOTS_HOME`` 环境变量，则使用该目录中的 Webots，不考虑其版本。
#. 如果未设置上一项，但设置了 ``WEBOTS_HOME`` 环境变量，则使用该目录中的 Webots，同样不考虑其版本。
#. 如果前两项均未设置，则在兼容版本的默认安装路径 ``C:\Program Files\Webots`` 中查找。
#. 如果仍然找不到 Webots，``webots_ros2`` 会显示窗口，并提供自动安装最新兼容版本的选项。

任务
----

1. 安装 WSL2
^^^^^^^^^^^^

在 Windows 上，与原生 Windows 安装相比，WSL（Windows Subsystem for Linux，适用于 Linux 的 Windows 子系统）可以改善 ROS 2 的使用体验，因为 ROS 2 将运行在 Linux 平台上。

按照 `Microsoft 官方教程 <https://learn.microsoft.com/en-us/windows/wsl/install>`_ 安装与当前 ROS 发行版兼容的 Ubuntu，并升级到 WSL2。

2. 在 WSL 中安装 ROS 2
^^^^^^^^^^^^^^^^^^^^^^

按照 :doc:`Ubuntu deb 安装指南 <../../../../Installation/Ubuntu-Install-Debs>`，在 Ubuntu WSL 环境中安装 ROS 2。

3. 安装 ``webots_ros2``
^^^^^^^^^^^^^^^^^^^^^^^

可以安装官方发布的 ``webots_ros2`` 软件包，也可以从 `GitHub 源码仓库 <https://github.com/cyberbotics/webots_ros2>`_ 安装最新版本。

以下命令必须在 WSL 环境中执行。

.. tabs::

    .. group-tab:: 安装已发布的 ``webots_ros2`` 软件包

        在终端中运行：

        .. code-block:: console

            $ sudo apt-get install ros-{DISTRO}-webots-ros2

    .. group-tab:: 从源码安装 ``webots_ros2``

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

目前 WSL 尚不支持硬件加速。因此，Webots 应安装并运行在 Windows 主机上，而 ROS 相关部分则运行在 WSL 中。

以下命令必须在 WSL 环境中执行。

如果尚未加载 ROS 2 环境，先执行：

.. code-block:: console

    $ source /opt/ros/{DISTRO}/setup.bash

设置 ``WEBOTS_HOME`` 环境变量，可以指定要启动的 Webots 安装目录（例如 ``C:\Program Files\Webots``）。使用挂载点 ``/mnt`` 引用 Windows 原生文件系统中的路径：

.. code-block:: console

    $ export WEBOTS_HOME=/mnt/c/Program\ Files/Webots

如果是从源码安装的，还需要加载 ROS 2 工作空间：

.. code-block:: console

    $ cd ~/ros2_ws
    $ source install/local_setup.bash

使用 ROS 2 launch 命令启动演示软件包，例如 ``webots_ros2_universal_robot``：

.. code-block:: console

    $ ros2 launch webots_ros2_universal_robot multirobot_launch.py

5. RViz 故障排查
^^^^^^^^^^^^^^^^

在较新版本的 WSL2 中，RViz 通常可以直接运行。

可以通过运行任何使用 RViz 的示例来检查其是否正常工作，例如：

.. code-block:: console

    $ sudo apt install ros-{DISTRO}-slam-toolbox
    $ ros2 launch webots_ros2_tiago robot_launch.py rviz:=true slam:=true

可以使用以下命令控制 Tiago 机器人：

.. code-block:: console

    $ ros2 run teleop_twist_keyboard teleop_twist_keyboard

在较旧版本的 WSL 中，RViz2 可能无法直接运行，因为系统没有可用的显示服务。要使用 RViz，可以升级 WSL，也可以启用 X11 转发。

.. tabs::

    .. group-tab:: 升级 WSL

        在 Windows 命令行中运行：

        .. code-block:: console

            $ wsl --update

    .. group-tab:: 启用 X11 转发

        对于较旧版本的 WSL，可以按照以下步骤操作：

        #. 安装 `VcXsrv <https://sourceforge.net/projects/vcxsrv/>`_。
        #. 启动 VcXsrv。大多数参数可以保持默认值，但在 ``Extra settings`` 页面中，需要勾选 ``Clipboard``、``Primary Selection`` 和 ``Disable access control``，并取消勾选 ``Native opengl``。
        #. 可以保存当前配置，以便下次启动时使用。
        #. 点击 ``Finish``。此时可以在系统托盘中看到 X11 服务器正在运行。
        #. 在 WSL 环境中导出 ``DISPLAY`` 环境变量。

            .. code-block:: console

                $ export DISPLAY=$(ip route list default | awk '{print $3}'):0

            可以将该命令添加到 ``.bashrc``，使每次启动 WSL 环境时自动设置：

            .. code-block:: console

                $ echo "export DISPLAY=$(ip route list default | awk '{print $3}'):0" >> ~/.bashrc