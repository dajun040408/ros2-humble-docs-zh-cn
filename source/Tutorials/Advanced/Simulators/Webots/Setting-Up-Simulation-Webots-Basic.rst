.. redirect-from::

    Tutorials/Simulators/Webots/Setting-up-a-Robot-Simulation-Webots
    Tutorials/Advanced/Simulators/Webots

搭建机器人仿真（基础）
======================

**目标：** 搭建机器人仿真，并通过 ROS 2 控制机器人。

**教程级别：** 高级

**预计时间：** 30 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

本教程将使用 Webots 机器人模拟器，搭建并运行一个简单的 ROS 2 仿真场景。

``webots_ros2`` 软件包提供 ROS 2 与 Webots 之间的接口。该软件包包含多个子软件包，本教程只使用 ``webots_ros2_driver`` 子软件包，通过 Python 或 C++ 插件控制仿真机器人。其他子软件包提供不同机器人的演示，例如 TurtleBot3。相关内容请参阅 `Webots ROS 2 示例 <https://github.com/cyberbotics/webots_ros2/wiki/Examples>`_。

前置条件
--------

建议先了解初级教程中介绍的 ROS 基本概念，特别是 :doc:`turtlesim <../../../Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim>`、:doc:`话题 <../../../Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics>`、:doc:`工作空间 <../../../Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace>`、:doc:`创建功能包 <../../../Beginner-Client-Libraries/Creating-Your-First-ROS2-Package>` 和 :doc:`创建启动文件 <../../../Intermediate/Launch/Creating-Launch-Files>` 教程。

.. tabs::

    .. group-tab:: Linux

        本教程中的 Linux 和 ROS 命令可以在标准 Linux 终端中运行。请参阅 :doc:`Ubuntu 安装说明 <./Installation-Ubuntu>`，了解如何在 Linux 上安装 ``webots_ros2``。

    .. group-tab:: Windows

        本教程中的 Linux 和 ROS 命令必须在 WSL（Windows Subsystem for Linux，适用于 Linux 的 Windows 子系统）环境中运行。请参阅 :doc:`Windows 安装说明 <./Installation-Windows>`，了解如何在 Windows 上安装 ``webots_ros2``。

    .. group-tab:: macOS

        本教程中的 Linux 和 ROS 命令必须在预先配置的 Linux 虚拟机（VM）中运行。请参阅 :doc:`macOS 安装说明 <./Installation-MacOS>`，了解如何在 macOS 上安装 ``webots_ros2``。

本教程兼容 ``webots_ros2`` 2023.1.0 和 Webots R2023b，以及后续版本。

任务
----

1. 创建功能包结构
^^^^^^^^^^^^^^^^^

首先，在自定义 ROS 2 功能包中组织代码。从 ROS 2 工作空间的 ``src`` 目录创建名为 ``my_package`` 的新功能包。将终端当前目录切换到 ``ros2_ws/src``，然后执行以下命令：

.. tabs::

    .. group-tab:: Python

        .. code-block:: console

            $ ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name my_robot_driver my_package --dependencies rclpy geometry_msgs webots_ros2_driver

        ``--node-name my_robot_driver`` 选项会在 ``my_package`` 子目录中创建一个名为 ``my_robot_driver.py`` 的 Python 插件模板，稍后需要修改该文件。

        ``--dependencies rclpy geometry_msgs webots_ros2_driver`` 选项会将 ``my_robot_driver.py`` 插件所需的依赖项添加到 ``package.xml`` 文件中。

        在 ``my_package`` 目录中创建 ``launch`` 和 ``worlds`` 文件夹：

        .. code-block:: console

            $ cd my_package
            $ mkdir launch
            $ mkdir worlds

        最终目录结构如下：

        .. code-block:: text

            src/
            └── my_package/
                ├── launch/
                ├── my_package/
                │   ├── __init__.py
                │   └── my_robot_driver.py
                ├── resource/
                │   └── my_package
                ├── test/
                │   ├── test_copyright.py
                │   ├── test_flake8.py
                │   └── test_pep257.py
                ├── worlds/
                ├── package.xml
                ├── setup.cfg
                └── setup.py

    .. group-tab:: C++

        .. code-block:: console

            $ ros2 pkg create --build-type ament_cmake --license Apache-2.0 --node-name MyRobotDriver my_package --dependencies rclcpp geometry_msgs webots_ros2_driver pluginlib

        ``--node-name MyRobotDriver`` 选项会在 ``my_package/src`` 子目录中创建名为 ``MyRobotDriver.cpp`` 的 C++ 插件模板，稍后需要修改该文件。

        ``--dependencies rclcpp geometry_msgs webots_ros2_driver pluginlib`` 选项会将 ``MyRobotDriver`` 插件所需的依赖项添加到 ``package.xml`` 文件中。

        在 ``my_package`` 目录中创建 ``launch``、``worlds`` 和 ``resource`` 文件夹：

        .. code-block:: console

            $ cd my_package
            $ mkdir launch
            $ mkdir worlds
            $ mkdir resource

        还需要创建两个文件：``MyRobotDriver`` 的头文件，以及 pluginlib 插件描述文件 ``my_robot_driver.xml``。

        .. code-block:: console

            $ touch my_robot_driver.xml
            $ mkdir -p include/my_package
            $ touch include/my_package/MyRobotDriver.hpp

        最终目录结构如下：

        .. code-block:: text

            src/
            └── my_package/
                ├── include/
                │   └── my_package/
                │       └── MyRobotDriver.hpp
                ├── launch/
                ├── resource/
                ├── src/
                │   └── MyRobotDriver.cpp
                ├── worlds/
                ├── CMakeLists.txt
                ├── my_robot_driver.xml
                └── package.xml

2. 设置仿真世界
^^^^^^^^^^^^^^^

需要准备一个包含机器人的世界文件，才能启动仿真。:download:`下载本教程使用的世界文件 <Code/my_world.wbt>`，并将其放入 ``my_package/worlds/`` 目录。

该世界文件实际上是一个比较简单的文本文件，可以使用文本编辑器查看。文件 ``my_world.wbt`` 中已经包含了一个简单机器人。

.. note::

    如果希望学习如何在 Webots 中创建自己的机器人模型，可以参阅 `四轮机器人教程 <https://cyberbotics.com/doc/guide/tutorial-6-4-wheels-robot>`_。

3. 编辑 ``my_robot_driver`` 插件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``webots_ros2_driver`` 子软件包会自动为大多数传感器创建 ROS 2 接口。有关现有设备接口以及如何配置它们的更多信息，请参阅本教程的第二部分：:doc:`Webots 高级仿真教程 <./Setting-Up-Simulation-Webots-Advanced>`。

本任务将通过创建自定义插件扩展该接口。这个自定义插件相当于一个 ROS 节点形式的机器人控制器。你可以通过它访问 `Webots Robot API <https://cyberbotics.com/doc/reference/robot?tab-language=python>`_，并创建自己的话题和服务来控制机器人。

.. note::

    本教程旨在通过尽可能少的依赖项展示一个基础示例。实际上，也可以不使用这个插件，而改用 ``webots_ros2`` 的另一个子软件包 ``webots_ros2_control``。不过，这会引入新的依赖项。该子软件包能够与 ``ros2_control`` 软件包建立接口，从而简化差速轮式机器人的控制。

.. tabs::

    .. group-tab:: Python

        使用喜欢的编辑器打开 ``my_package/my_package/my_robot_driver.py``，并将其内容替换为以下代码：

        .. literalinclude:: Code/my_robot_driver.py
            :language: python

        可以看到，``MyRobotDriver`` 类实现了三个方法。

        第一个方法 ``init(self, ...)`` 实际上相当于 Python ``__init__(self, ...)`` 构造函数在 ROS 节点插件中的对应实现。``init`` 方法始终接收两个参数：

        * ``webots_node``：包含对 Webots 实例的引用。
        * ``properties``：一个字典，由 URDF 文件中的 XML 标签创建（参阅 :ref:`第 4 步：创建 my_robot.urdf 文件 <webots-basic-create-urdf>`），用于向控制器传递参数。

        仿真实例 ``self.__robot`` 可以用于访问 `Webots Robot API <https://cyberbotics.com/doc/reference/robot?tab-language=python>`_。随后，代码获取两个电机实例，并为它们初始化目标位置和目标速度。最后，创建一个 ROS 节点，并为名为 ``/cmd_vel`` 的 ROS 话题注册回调函数，用于处理 ``Twist`` 消息。

        以下代码片段展示了初始化过程：

        .. literalinclude:: Code/my_robot_driver.py
            :language: python
            :dedent: 4
            :lines: 8-24

        接下来实现私有回调方法 ``__cmd_vel_callback(self, twist)``。每当 ``/cmd_vel`` 话题收到一条 ``Twist`` 消息时，就会调用该方法，并将消息保存到成员变量 ``self.__target_twist`` 中。

        .. literalinclude:: Code/my_robot_driver.py
            :language: python
            :dedent: 4
            :lines: 26-27

        最后，仿真每推进一个时间步，都会调用 ``step(self)`` 方法。调用 ``rclpy.spin_once()`` 是为了让 ROS 节点持续正常运行。

        在每个仿真时间步中，该方法会从 ``self.__target_twist`` 中读取期望的 ``forward_speed``（前进速度）和 ``angular_speed``（角速度）。由于电机使用角速度进行控制，因此还需要将前进速度和角速度转换为左右车轮各自的控制指令。转换过程取决于机器人的结构，尤其是车轮半径以及两个车轮之间的距离。

        .. literalinclude:: Code/my_robot_driver.py
            :language: python
            :dedent: 4
            :lines: 29-39

    .. group-tab:: C++

        使用喜欢的编辑器打开 ``my_package/include/my_package/MyRobotDriver.hpp``，并将其内容替换为以下代码：

        .. literalinclude:: Code/MyRobotDriver.hpp
            :language: cpp

        这里定义了 ``MyRobotDriver`` 类，该类继承自 ``webots_ros2_driver::PluginInterface``。插件需要重写 ``step(...)`` 和 ``init(...)`` 函数。更多实现细节将在 ``MyRobotDriver.cpp`` 文件中介绍。类中还私有声明了一些辅助方法、回调函数和成员变量，供插件内部使用。

        接下来，打开 ``my_package/src/MyRobotDriver.cpp``，并将其内容替换为以下代码：

        .. literalinclude:: Code/MyRobotDriver.cpp
            :language: cpp

        ``MyRobotDriver::init`` 方法会在 ``webots_ros2_driver`` 软件包加载插件后执行。该方法接收两个参数：

        * 指向 ``webots_ros2_driver`` 定义的 ``WebotsNode`` 的指针，通过它可以访问 ROS 2 节点功能。
        * ``parameters``：一个字符串到字符串的无序映射表，由 URDF 文件中的 XML 标签创建（参阅 :ref:`第 4 步：创建 my_robot.urdf 文件 <webots-basic-create-urdf>`），用于向控制器传递参数。本示例中没有使用该参数。

        初始化过程会设置机器人电机、设置电机的位置和速度，并订阅 ``/cmd_vel`` 话题。

        .. literalinclude:: Code/MyRobotDriver.cpp
            :language: cpp
            :lines: 13-29

        接下来是 ``cmdVelCallback()`` 回调函数的实现。每当 ``/cmd_vel`` 话题收到一条 Twist 消息时，都会调用该函数，并将消息保存到成员变量 ``cmd_vel_msg`` 中。

        .. literalinclude:: Code/MyRobotDriver.cpp
            :language: cpp
            :lines: 31-35

        仿真每推进一个时间步，都会调用 ``step()`` 方法。该方法从 ``cmd_vel_msg`` 中读取期望的 ``forward_speed`` 和 ``angular_speed``。由于电机使用角速度进行控制，因此还需要将前进速度和角速度转换为左右车轮各自的控制指令。转换过程取决于机器人的结构，尤其是车轮半径以及两个车轮之间的距离。

        .. literalinclude:: Code/MyRobotDriver.cpp
            :language: cpp
            :lines: 37-50

        文件最后几行结束 ``my_robot_driver`` 命名空间，并使用 ``PLUGINLIB_EXPORT_CLASS`` 宏将 ``MyRobotDriver`` 类导出为插件。这样，Webots ROS 2 驱动程序就可以在运行时加载该插件。

        .. literalinclude:: Code/MyRobotDriver.cpp
            :language: cpp
            :lines: 53-55

        .. note::

            虽然插件使用 C++ 实现，但与 Webots 控制器库交互时必须使用 C API。

.. _webots-basic-create-urdf:

4. 创建 ``my_robot.urdf`` 文件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在需要创建 URDF 文件，用于声明 ``MyRobotDriver`` 插件。这样 ``webots_ros2_driver`` ROS 节点就可以加载插件，并将其连接到目标机器人。

在 ``my_package/resource`` 文件夹中创建名为 ``my_robot.urdf`` 的文本文件，并写入以下内容：

.. tabs::

    .. group-tab:: Python

        .. literalinclude:: Code/my_robot_python.urdf
            :language: xml

        ``type`` 属性指定了 Python 类的导入路径，该路径由文件的层级结构决定。``webots_ros2_driver`` 会根据指定的软件包和模块加载对应的类。

    .. group-tab:: C++

        .. literalinclude:: Code/my_robot_cpp.urdf
            :language: xml

        ``type`` 属性指定了要加载的命名空间和类名称。``pluginlib`` 会根据这些信息加载对应的类。

.. note::

    这个简单的 URDF 文件不包含机器人的 link 或 joint 信息，因为本教程不需要这些信息。不过，URDF 文件通常会包含更多内容，详情请参阅 :doc:`URDF 教程 <../../../Intermediate/URDF/URDF-Main>`。

.. note::

    本例中的插件不需要输入参数，但可以通过包含参数名称的 XML 标签传递参数：

    .. tabs::

        .. group-tab:: Python

            .. code-block:: xml

                <plugin type="my_package.my_robot_driver.MyRobotDriver">
                    <parameterName>someValue</parameterName>
                </plugin>

        .. group-tab:: C++

            .. code-block:: xml

                <plugin type="my_robot_driver::MyRobotDriver">
                    <parameterName>someValue</parameterName>
                </plugin>

    这种方式主要用于向现有 Webots 设备插件传递参数，参阅 :doc:`Webots 高级仿真教程 <./Setting-Up-Simulation-Webots-Advanced>`。

5. 创建启动文件
^^^^^^^^^^^^^^^^

接下来创建启动文件，以便通过一条命令启动仿真和 ROS 控制器。

在 ``my_package/launch`` 文件夹中创建名为 ``robot_launch.py`` 的文本文件，内容如下：

.. literalinclude:: Code/robot_launch.py
    :language: python

``WebotsLauncher`` 对象是一个自定义 Action，用于启动 Webots 仿真实例。需要在构造函数中指定模拟器要打开的世界文件：

.. literalinclude:: Code/robot_launch.py
    :language: python
    :dedent: 4
    :lines: 13-15

随后创建与仿真机器人交互的 ROS 节点。该节点名为 ``WebotsController``，位于 ``webots_ros2_driver`` 软件包中。

.. tabs::

    .. group-tab:: Linux

        该节点通过基于 IPC（进程间通信）和共享内存的自定义协议与仿真机器人通信。

    .. group-tab:: Windows

        WSL 中的节点通过 TCP 连接与原生 Windows 系统中的 Webots 仿真器通信。

    .. group-tab:: macOS

        Docker 容器中的节点通过 TCP 连接与原生 macOS 系统中的 Webots 仿真器通信。

在本例中，仿真中只有一个机器人，因此只需要运行一个该节点实例。如果仿真中包含多个机器人，则需要为每个机器人运行一个节点实例。

``robot_name`` 参数用于指定驱动程序需要连接的机器人名称。``robot_description`` 参数保存 URDF 文件的路径，该 URDF 文件中引用了 ``MyRobotDriver`` 插件。可以将 ``WebotsController`` 节点理解为连接控制器插件和目标机器人的接口。

.. literalinclude:: Code/robot_launch.py
    :language: python
    :dedent: 4
    :lines: 17-22

之后，在 ``LaunchDescription`` 构造函数中设置需要启动的两个节点：

.. literalinclude:: Code/robot_launch.py
    :language: python
    :dedent: 4
    :lines: 24-26

最后，还可以添加一个可选部分：当 Webots 终止时（例如通过图形界面关闭 Webots），自动关闭所有节点。

.. literalinclude:: Code/robot_launch.py
    :language: python
    :dedent: 8
    :lines: 27-32

.. note::

    有关 ``WebotsController`` 和 ``WebotsLauncher`` 参数的更多信息，请参阅 `节点参考页面 <https://github.com/cyberbotics/webots_ros2/wiki/References-Nodes>`_。

6. 编辑其他文件
^^^^^^^^^^^^^^^

.. tabs::

    .. group-tab:: Python

        启动文件运行之前，需要修改 ``setup.py``，将新添加的文件包含在功能包中。

        打开 ``my_package/setup.py``，并将其内容替换为：

        .. literalinclude:: Code/setup.py
            :language: python

        该文件用于配置功能包，并在 ``data_files`` 变量中添加新文件：``my_world.wbt``、``my_robot.urdf`` 和 ``robot_launch.py``。

    .. group-tab:: C++

        启动文件运行之前，需要修改 ``CMakeLists.txt`` 和 ``my_robot_driver.xml`` 文件：

        * ``CMakeLists.txt`` 定义插件的编译规则。
        * ``my_robot_driver.xml`` 是 pluginlib 查找 Webots ROS 2 插件所必需的描述文件。

        打开 ``my_package/my_robot_driver.xml``，并将其内容替换为：

        .. literalinclude:: Code/my_robot_driver.xml
            :language: xml

        打开 ``my_package/CMakeLists.txt``，并将其内容替换为：

        .. literalinclude:: Code/CMakeLists.txt
            :language: cmake

        ``CMakeLists.txt`` 使用 ``pluginlib_export_plugin_description_file()`` 导出插件配置文件，定义由 ``src/MyRobotDriver.cpp`` 实现的 C++ 插件共享库，并通过 ``ament_target_dependencies()`` 设置头文件和库依赖。

        随后，该文件将共享库以及 ``launch``、``resource`` 和 ``worlds`` 目录安装到 ``share/my_package`` 目录。最后，分别使用 ``ament_export_include_directories()`` 和 ``ament_export_libraries()`` 导出头文件目录和库，并通过 ``ament_package()`` 声明功能包。

7. 测试代码
^^^^^^^^^^^^

.. tabs::

    .. group-tab:: Linux

        在 ROS 2 工作空间终端中运行：

        .. code-block:: console

            $ colcon build
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

        这将启动仿真。如果尚未安装 Webots，首次运行时会自动安装。

    .. group-tab:: Windows

        在 WSL 的 ROS 2 工作空间终端中运行：

        .. code-block:: console

            $ colcon build
            $ export WEBOTS_HOME=/mnt/c/Program\ Files/Webots
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

        请确保在 Webots 安装目录路径前使用 ``/mnt`` 前缀，以便从 WSL 访问 Windows 文件系统。

        这将启动仿真。如果尚未安装 Webots，首次运行时会自动安装。

    .. group-tab:: macOS

        在 macOS 上，需要先在宿主机启动本地服务器，才能从虚拟机启动 Webots。

        可以从 `webots-server 仓库 <https://github.com/cyberbotics/webots-server/blob/main/local_simulation_server.py>`_ 下载本地服务器脚本。

        在宿主机（不是虚拟机）的终端中，指定 Webots 安装目录（例如 ``/Applications/Webots.app``），并使用以下命令启动服务器：

        .. code-block:: console

            $ export WEBOTS_HOME=/Applications/Webots.app
            $ python3 local_simulation_server.py

        然后在 Linux 虚拟机中的 ROS 2 工作空间终端里，构建并启动自定义功能包：

        .. code-block:: console

            $ colcon build
            $ source install/local_setup.bash
            $ ros2 launch my_package robot_launch.py

.. note::

    如果希望手动安装 Webots，可以从 `Webots Releases <https://github.com/cyberbotics/webots/releases/latest>`_ 下载。

然后打开第二个终端，发送运动命令：

.. code-block:: console

    $ ros2 topic pub /cmd_vel geometry_msgs/Twist "linear: { x: 0.1 }"

此时机器人应该开始向前移动。

.. image:: Image/Robot_moving_forward.png

现在，机器人已经能够按照发送的运动命令移动。不过，由于当前没有配置障碍物检测和避障功能，如果持续命令机器人向前移动，它最终会撞上墙壁。

.. image:: Image/Robot_colliding_wall.png

关闭 Webots 窗口，这也应该会关闭由启动文件启动的 ROS 节点。然后在第二个终端中按 ``Ctrl+C``，结束话题发布命令。

总结
----

本教程介绍了如何使用 Webots 搭建机器人仿真，并实现自定义插件来控制机器人的电机。

后续步骤
--------

为了改进仿真，可以使用机器人的传感器检测障碍物并实现避障行为。本教程的第二部分将介绍如何实现此类行为：

* :doc:`Webots 高级仿真教程 <./Setting-Up-Simulation-Webots-Advanced>`。