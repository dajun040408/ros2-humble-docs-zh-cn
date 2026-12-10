.. redirect-from::

  Guides/Installation-Troubleshooting
  Troubleshooting/Installation-Troubleshooting

安装故障排查
============

安装故障排查方法按照适用的平台分类。

.. contents:: 平台
   :depth: 2
   :local:

通用问题
--------

以下故障排查方法适用于所有平台。

启用组播
^^^^^^^^

要通过 DDS 成功通信，所使用的网络接口必须启用组播。根据以往经验，在 Ubuntu 或 macOS 上使用回环网络适配器时，组播功能不一定默认启用。请参阅 `原始 Issue <https://github.com/ros2/ros2/issues/552>`__ 或 `ros-answers 讨论 <https://answers.ros.org/question/300370/ros2-talker-cannot-communicate-with-listener/>`__。

可以使用 ROS 2 工具验证当前配置是否允许组播。

终端 1：

.. code-block:: console

   $ ros2 multicast receive

终端 2：

.. code-block:: console

   $ ros2 multicast send

如果第一个命令没有返回类似以下内容的响应：

.. code-block:: bash

   Received from xx.xxx.xxx.xx:43751: 'Hello World!'

可以使用 ``ifconfig`` 检查网络接口是否启用了组播标志：在 flags 部分查找 ``MULTICAST``。

.. code-block:: bash

   eno1: flags=4163<...,MULTICAST>
      ...

系统中存在库文件，但导入仍然失败
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

有时，``rclpy`` 会因为找不到预期的 C 扩展库而导入失败。此时，请将目录中实际存在的库文件与错误信息中提到的文件进行比较。

如果存在名称相似的文件（例如具有相同的 ``_rclpy.`` 前缀和 ``.so`` 后缀，但 Python 版本或体系结构不同），说明当前使用的 Python 解释器与构建该 C 扩展时使用的解释器不同。请确保使用构建二进制扩展时所使用的同一个 Python 解释器。

例如，操作系统更新后可能出现这种不匹配。此时，重新构建工作空间或许可以解决问题。

.. _linux-troubleshooting:

Linux
-----

编译器内部错误
^^^^^^^^^^^^^^

如果在 Raspberry Pi 等内存受限的平台上编译时遇到 ICE（Internal Compiler Error，编译器内部错误），可以尝试使用单线程构建。执行构建命令时，在前面添加 ``MAKEFLAGS=-j1``。

内存不足
^^^^^^^^

当前形式的 ``ros1_bridge`` 编译需要 4 GB 可用内存。如果没有这么多可用内存，建议在该目录中创建 ``COLCON_IGNORE`` 文件，跳过该功能包的编译。

多个主机相互干扰
^^^^^^^^^^^^^^^^

如果同一网络中运行多个 ROS 2 实例，可能会产生相互干扰。可以将环境变量 ``ROS_DOMAIN_ID`` 设置为不同的整数以避免这种情况。该变量默认值为 0，用于定义系统的 DDS Domain ID。

加载 setup.bash 时出现异常
^^^^^^^^^^^^^^^^^^^^^^^^^^

.. only relevant to Eloquent and Foxy

如果从源码构建后，在加载环境时遇到异常，可以尝试升级 ``colcon`` 相关软件包：

.. code-block:: console

   $ colcon version-check  # 检查是否有可用的新版本
   $ sudo apt install python3-colcon* --only-upgrade  # 将已安装的 colcon 软件包升级到最新版本

混用 conda 和 apt 导致 Python 冲突
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在使用 ROS 2 时，混合使用通过 ``apt`` 安装的软件包和通过 ``conda`` 安装的软件包可能无法正常工作。如果使用 ROS 2 官方 apt 二进制包，请确保 ``PATH`` 环境变量中没有 conda 路径。可能需要检查 ``.bashrc``，找到相关配置并将其注释掉。

另一方面，在 Windows 上，ROS 2 官方安装流程通过 ``pixi`` 包管理器使用 ``conda`` 软件包。这种方式可以正常工作，因为没有混用不同的包管理器。

ROS 2 也可能存在由 conda 构建的软件包（例如社区维护的 `RoboStack <https://robostack.github.io/>`_ 项目提供的软件包），但 ROS 2 官方不提供 conda 软件包。

防火墙阻止组播
^^^^^^^^^^^^^^

如果前面的组播测试失败，可能需要更新防火墙配置，以允许组播流量。可以使用 `ufw <https://help.ubuntu.com/community/UFW>`__ 配置：

.. code-block:: console

   $ sudo ufw allow in proto udp to 224.0.0.0/4
   $ sudo ufw allow in proto udp from 224.0.0.0/4

.. _macOS-troubleshooting:

macOS
-----

使用 ``pyenv`` 时发生段错误
^^^^^^^^^^^^^^^^^^^^^^^^^^

``pyenv`` 似乎默认使用 ``.a`` 文件构建 Python，但这会导致 ``rclpy`` 出现问题。因此，在 macOS 上使用 ``pyenv`` 时，建议启用 Frameworks 支持来构建 Python：

https://github.com/pyenv/pyenv/wiki#how-to-build-cpython-with-framework-support-on-os-x

库未加载：找不到映像
^^^^^^^^^^^^^^^^^^^^

如果在运行测试或节点时遇到运行时库加载问题，例如出现以下错误：

.. code-block:: bash

   ImportError: dlopen(.../ros2_<distro>/ros2-osx/lib/python3.7/site-packages/rclpy/_rclpy.cpython-37m-darwin.so, 2): Library not loaded: @rpath/librcl_interfaces__rosidl_typesupport_c.dylib
     Referenced from: .../ros2_<distro>/ros2-osx/lib/python3.7/site-packages/rclpy/_rclpy.cpython-37m-darwin.so
     Reason: image not found

那么，你可能启用了系统完整性保护（System Integrity Protection，SIP）。请按照 `Apple 提供的说明 <https://developer.apple.com/library/content/documentation/Security/Conceptual/System_Integrity_Protection_Guide/ConfiguringSystemIntegrityProtection/ConfiguringSystemIntegrityProtection.html>`__ 禁用 SIP。

Qt 构建错误：``unknown type name 'Q_ENUM'``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如果看到与 Qt 有关的构建错误，例如：

.. code-block:: bash

   In file included from /usr/local/opt/qt/lib/QtGui.framework/Headers/qguiapplication.h:46:
   /usr/local/opt/qt/lib/QtGui.framework/Headers/qinputmethod.h:87:5: error:
         unknown type name 'Q_ENUM'
       Q_ENUM(Action)
       ^

你可能使用的是 Qt 4，而不是 Qt 5。请参阅 https://github.com/ros2/ros2/issues/441。

通过 Homebrew 安装 OpenCV（以及 libjpeg、libtiff 和 libpng）后出现缺失符号
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如果安装了 OpenCV，可能会遇到以下错误：

.. code-block:: bash

   dyld: Symbol not found: __cg_jpeg_resync_to_restart
     Referenced from: /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
     Expected in: /usr/local/lib/libJPEG.dylib
    in /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
   /bin/sh: line 1: 25274 Trace/BPT trap: 5       /usr/local/bin/cmake

此时，需要执行以下命令进行构建：

.. code-block:: console

   $ brew unlink libpng libtiff libjpeg

但这会导致 OpenCV 无法正常工作，因此还需要更新 OpenCV：

.. code-block:: console

   $ sudo install_name_tool -change /usr/local/lib/libjpeg.8.dylib /usr/local/opt/jpeg/lib/libjpeg.8.dylib /usr/local/lib/libopencv_highgui.2.4.dylib
   $ sudo install_name_tool -change /usr/local/lib/libpng16.16.dylib /usr/local/opt/libpng/lib/libpng16.16.dylib /usr/local/lib/libopencv_highgui.2.4.dylib
   $ sudo install_name_tool -change /usr/local/lib/libtiff.5.dylib /usr/local/opt/libtiff/lib/libtiff.5.dylib /usr/local/lib/libopencv_highgui.2.4.dylib
   $ sudo install_name_tool -change /usr/local/lib/libjpeg.8.dylib /usr/local/opt/jpeg/lib/libjpeg.8.dylib /usr/local/Cellar/libtiff/4.0.4/lib/libtiff.5.dylib

第一条命令用于避免基于系统 ``libjpeg`` 等库构建的程序加载 ``/usr/local/lib`` 中的版本。其余命令用于更新通过 Homebrew 构建的程序，使其能够在不依赖 ``/usr/local/lib`` 中库文件的情况下找到对应版本的 ``libjpeg`` 等库。

xcode-select 错误：``xcodebuild`` 需要 Xcode，但当前活动开发目录是命令行工具目录
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. only relevant to Eloquent and Foxy

如果最近安装了 Xcode，可能会遇到以下错误：

.. code-block:: bash

   Xcode: xcode-select: error: tool 'xcodebuild' requires Xcode,
   but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance

要解决此问题，需要执行以下操作：

1. 确认已安装命令行工具：

.. code-block:: console

   $ xcode-select --install

2. 在终端中接受 Xcode 的许可协议：

.. code-block:: console

   $ sudo xcodebuild -license accept

3. 确保 Xcode 应用位于 ``/Applications`` 目录中，而不是 ``/Users/{user}/Applications``。

4. 使用以下命令，将 ``xcode-select`` 指向 Xcode 应用的 Developer 目录：

.. code-block:: console

   $ sudo xcode-select -s /Applications/Xcode.app/Contents/Developer

rosdep 安装错误：``homebrew: Failed to detect successful installation of [qt5]``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

按照 :doc:`创建工作空间 <../Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>` 教程操作时，可能会遇到 ``rosdep`` 无法安装 Qt5 的错误：

.. code-block:: console

   $ rosdep install -i --from-path src --rosdistro {DISTRO} -y
   executing command [brew install qt5]
   Warning: qt 5.15.0 is already installed and up-to-date
   To reinstall 5.15.0, run `brew reinstall qt`
   ERROR: the following rosdeps failed to install
     homebrew: Failed to detect successful installation of [qt5]

该错误似乎源于一个 `链接问题 <https://github.com/ros-infrastructure/rosdep/issues/490#issuecomment-334959426>`__，可以通过运行以下命令解决：

.. code-block:: console

   $ cd /usr/local/Cellar
   $ sudo ln -s qt qt5

现在再次运行 ``rosdep`` 命令应该可以正常执行：

.. code-block:: console

   $ rosdep install -i --from-path src --rosdistro {DISTRO} -y

命令应返回：

.. code-block:: text

   #All required rosdeps installed successfully

.. _windows-troubleshooting:

Windows
-------

系统中存在库文件，但导入仍然失败
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

有时，``rclpy`` 会因为系统中缺少某些 DLL 而导入失败。请确保已安装 :ref:`Windows 安装说明中“安装先决条件”部分 <windows-install-binary-installing-prerequisites>` 列出的全部依赖项。

如果通过二进制文件安装 ROS 2，可能需要更新依赖项：依赖项版本必须与构建这些二进制文件时使用的版本一致。

如果问题仍然存在，可以使用 `Dependencies <https://github.com/lucasg/Dependencies>`_ 工具确定系统中缺少哪些依赖项。使用该工具加载相应的 ``.pyd`` 文件，它会报告不可用的 ``DLL`` 模块。运行该工具之前，请确保已加载当前工作空间的环境，否则 ROS DLL 文件可能会显示为未解析。根据检查结果安装其他依赖项或调整路径。

CMake 设置文件修改时间时出错
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如果安装文件时遇到 CMake 错误 ``file INSTALL cannot set modification time on ...``，很可能是杀毒软件或 Windows Defender 干扰了构建。例如，可以将工作空间路径添加到 Windows Defender 的排除列表，避免其扫描这些文件。

260 个字符的路径长度限制
^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: bash

   The input line is too long.
   The syntax of the command is incorrect.

根据目录层级的不同，从源码构建 ROS 2 或自己的库时可能遇到路径长度限制错误。

要允许使用更深层级的路径：

运行 ``regedit.exe``，导航到 ``Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem``，将 ``LongPathsEnabled`` 设置为 ``0x00000001``（1）。

按下 Windows 键并输入 ``Edit Group Policy``。导航到 Local Computer Policy > Computer Configuration > Administrative Templates > System > Filesystem。右键单击 ``Enable Win32 long paths``，选择 Edit。在对话框中选择 Enabled，然后单击 OK。

关闭并重新打开终端以重置环境，然后再次尝试构建。

CMake 功能包无法找到 asio、tinyxml2、tinyxml 或 eigen
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

我们发现，有时 ``asio``、``tinyxml2`` 等 Chocolatey 软件包不会添加重要的注册表项，导致 CMake 在构建 ROS 2 时无法找到它们。

目前尚未确定根本原因，但卸载这些 Chocolatey 软件包（如果第一次卸载失败，可使用 ``-n`` 参数），然后重新安装，通常可以解决问题。

patch.exe 打开新命令窗口并要求管理员权限
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

即使允许其使用管理员权限，这也会导致需要使用 patch 的功能包构建失败。

* ``choco uninstall patch; colcon build --cmake-clean-cache``：这是 `GNU Patch For Windows 软件包 <https://chocolatey.org/packages/patch>`_ 中的一个错误。如果未安装该软件包，构建过程会改用 Git 附带的 Patch 版本。

无法加载 Fast RTPS 共享库
^^^^^^^^^^^^^^^^^^^^^^^^

.. does not apply to Crystal

Fast RTPS 需要 ``msvcr20.dll``，该文件属于 ``Visual C++ Redistributable Packages for Visual Studio 2013``。虽然 Windows 10 通常默认安装了该组件，但某些类似 Windows 10 的系统版本（例如 Windows Server 2019）可能未预装。如果尚未安装，可以从 `Microsoft 下载页面 <https://www.microsoft.com/en-us/download/details.aspx?id=40784>`_ 获取。

无法创建进程
^^^^^^^^^^^^

如果运行 ROS 二进制程序时出现以下错误：

.. code-block:: text

   | failed to create process.

很可能是因为找不到 Python 解释器。每个可执行文件都会使用对应脚本的 shebang（第一行）指定解释器，因此请确保 Python 位于预期路径下（默认路径为 ``C:\Python38\``）。

二进制安装特有问题
^^^^^^^^^^^^^^^^^^

* 如果示例因缺少 DLL 而无法启动，请确认 OpenCV 等外部依赖项的所有库文件都位于 ``PATH`` 环境变量包含的目录中。
* 如果忘记在终端中调用 ``local_setup.bat``，演示程序很可能会立即崩溃。

在 WSL2 中运行 RViz
^^^^^^^^^^^^^^^^^^

如果使用 `WSL2 <https://learn.microsoft.com/en-us/windows/wsl/install>`__ 在 Windows 上运行 ROS 2，启动 RViz 时可能遇到以下问题：

.. code-block:: console

   $ rviz2
   [INFO] [1695823660.091830699] [rviz2]: Stereo is NOT SUPPORTED
   [INFO] [1695823660.091943524] [rviz2]: OpenGl version: 4.1 (GLSL 4.1)
   D3D12: Removing Device.
   Segmentation fault

一种可能的解决方法是强制 RViz 使用软件渲染：

.. code-block:: console

   $ export LIBGL_ALWAYS_SOFTWARE=true
   $ rviz2
   [INFO] [1695823660.091830699] [rviz2]: Stereo is NOT SUPPORTED
