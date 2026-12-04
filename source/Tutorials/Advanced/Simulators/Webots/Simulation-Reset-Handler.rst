配置仿真重置处理器
==================

**目标：** 为机器人仿真添加重置处理器，在按下 Webots 重置按钮时重新启动节点。

**教程级别：** 高级

**预计时间：** 10 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

本教程介绍如何在 Webots 机器人仿真中实现重置处理器。

Webots 重置按钮会将世界恢复到初始状态，并重新启动控制器。这种方式可以快速重置仿真，但在 ROS 2 环境中，机器人控制器不会自动重新启动，导致仿真停止。

重置处理器允许你在 Webots 重置按钮被按下时重新启动指定节点或执行其他操作。这对于需要重置仿真状态，或在不完全重启整个 ROS 系统的情况下重新启动特定组件的场景很有用。

前置条件
--------

开始本教程前，请确保已经具备以下条件：

* 了解 :doc:`初级教程 <../../../../Tutorials>` 中介绍的 ROS 2 节点和话题。
* 了解 Webots、ROS 2 及其接口软件包。
* 熟悉 :doc:`基础 Webots 仿真 <./Setting-Up-Simulation-Webots-Basic>`。

简单场景的重置处理器（仅控制器）
--------------------------------

在功能包的启动文件中添加 ``respawn`` 参数：

.. code-block:: python

   def generate_launch_description():
       robot_driver = WebotsController(
           robot_name='my_robot',
           parameters=[
               {'robot_description': robot_description_path}
           ],

           # 每次重置仿真时，自动重新启动控制器
           respawn=True
       )

       # 启动 Webots
       webots = WebotsLauncher(world=PathJoinSubstitution([package_dir, 'worlds', world]))

       return LaunchDescription([
           webots,
           robot_driver
       ])

重置时，Webots 会终止所有驱动节点。因此，需要将驱动节点的 ``respawn`` 属性设置为 ``True``，以确保重置后驱动节点能够重新启动并正常运行。

多个节点的重置处理器（无需关闭系统）
------------------------------------

如果还有其他节点需要与驱动节点一起启动（例如 ``ros2_control`` 节点），可以使用 ``OnProcessExit`` 事件处理器：

.. code-block:: python

   def get_ros2_control_spawners(*args):
       # 在此声明仿真重置时需要重新启动的所有节点
       ros_control_node = Node(
           package='controller_manager',
           executable='spawner',
           arguments=['diffdrive_controller']
       )
       return [
           ros_control_node
       ]

   def generate_launch_description():
       robot_driver = WebotsController(
           robot_name='my_robot',
           parameters=[
               {'robot_description': robot_description_path}
           ],

           # 每次重置仿真时，自动重新启动控制器
           respawn=True
       )

       # 启动 Webots
       webots = WebotsLauncher(world=PathJoinSubstitution([package_dir, 'worlds', world]))

       # 注册重置处理器：当 robot_driver 退出时重新启动相关节点
       reset_handler = launch.actions.RegisterEventHandler(
           event_handler=launch.event_handlers.OnProcessExit(
               target_action=robot_driver,
               on_exit=get_ros2_control_spawners,
           )
       )

       return LaunchDescription([
           webots,
           robot_driver,
           reset_handler
       ] + get_ros2_control_spawners())

不能在 ``ros2_control`` 节点上使用 ``respawn`` 属性，因为 spawner 会在启动阶段结束，而不是在仿真重置时退出。

因此，应当像 ``get_ros2_control_spawners`` 这样，通过一个函数声明需要启动的节点列表。执行启动文件时，该列表中的节点会与其他节点一起启动。

通过 ``reset_handler``，还可以将这个函数注册为一个 Action：当 ``robot_driver`` 节点退出时，就执行该函数。Webots 界面触发仿真重置时，驱动节点会退出，因此该事件处理器会重新启动 ``ros2_control`` 节点。

同时，``robot_driver`` 节点仍然设置了 ``respawn=True``，因此它也会与 ``ros2_control`` 节点一起重新启动。

需要关闭节点的重置处理器
------------------------

使用当前 ROS 2 launch API，无法直接在需要先关闭节点再重新启动的启动文件中完成自动重置，例如包含 Nav2 或 RViz 的场景。

原因是 ROS 2 目前不允许通过一个启动文件关闭指定的单个节点。虽然有一种可行方案，但需要在按下 Webots 重置按钮后，手动重新启动节点。

首先，需要使用一个独立的启动文件启动 Webots，该启动文件中不能包含其他节点：

.. code-block:: python

   def generate_launch_description():
       # 启动 Webots
       webots = WebotsLauncher(world=PathJoinSubstitution([package_dir, 'worlds', world]))

       return LaunchDescription([
           webots
       ])

第二个启动文件必须由另一个进程启动。该启动文件包含所有其他节点，包括机器人控制器/插件、Navigation2 节点、RViz、状态发布器等。

.. code-block:: python

   def generate_launch_description():
       robot_driver = WebotsController(
           robot_name='my_robot',
           parameters=[
               {'robot_description': robot_description_path}
           ]
       )

       ros_control_node = Node(
           package='controller_manager',
           executable='spawner',
           arguments=['diffdrive_controller']
       )

       nav2_node = IncludeLaunchDescription(
           PythonLaunchDescriptionSource(os.path.join(
               get_package_share_directory('nav2_bringup'), 'launch', 'bringup_launch.py')),
           launch_arguments=[
               ('map', nav2_map),
               ('params_file', nav2_params),
           ],
       )

       rviz = Node(
           package='rviz2',
           executable='rviz2',
           output='screen'
       )

       # 注册处理器：当 robot_driver 退出时，关闭所有节点
       shutdown_handler = launch.actions.RegisterEventHandler(
           event_handler=launch.event_handlers.OnProcessExit(
               target_action=robot_driver,
               on_exit=[launch.actions.EmitEvent(event=launch.events.Shutdown())],
           )
       )

       return LaunchDescription([
           robot_driver,
           ros_control_node,
           nav2_node,
           rviz,
           shutdown_handler
       ])

第二个启动文件中包含一个事件处理器：当驱动节点退出时（仿真重置时就会发生这种情况），触发关闭事件。

按下 Webots 重置按钮后，需要从命令行手动重新启动第二个启动文件。

总结
----

本教程介绍了如何在 Webots 机器人仿真中实现重置处理器。重置处理器可以在按下 Webots 重置按钮时重新启动指定节点或执行其他操作。

你了解了针对不同仿真复杂程度和节点需求的几种处理方式：仅使用 ``respawn`` 重新启动驱动节点；通过 ``OnProcessExit`` 重新启动相关节点；以及在必须先关闭其他节点的场景中，使用独立启动文件并在重置后手动重新启动。