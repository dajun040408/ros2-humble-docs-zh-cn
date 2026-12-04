使用 Ros2Supervisor 节点
========================

**目标：** 在仿真中启用默认 Supervisor 机器人 ``Ros2Supervisor``。

**教程级别：** 高级

**预计时间：** 10 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

本教程介绍如何启用 ``Ros2Supervisor`` 节点。该节点会扩展 Webots 与 ROS 2 的接口，创建额外的话题和服务，以便与仿真交互。例如，可以录制动画，或在仿真运行时直接通过 ROS 2 接口生成 Webots 节点。本教程将详细介绍当前已经实现的功能以及使用方法。

前置条件
--------

开始本教程前，请确保已经具备以下条件：

* 了解 :doc:`初级教程 <../../../../Tutorials>` 中介绍的 ROS 2 节点和话题。
* 了解 Webots、ROS 2 及其接口软件包。
* 熟悉 :doc:`基础 Webots 仿真 <./Setting-Up-Simulation-Webots-Basic>`。

Ros2Supervisor
--------------

``Ros2Supervisor`` 由两个主要部分组成：

* 添加到仿真世界中的 Webots Robot 节点，其 ``supervisor`` 字段设置为 ``TRUE``。
* 一个 ROS 2 节点，作为外部控制器连接到 Webots Robot，方式类似于自定义机器人插件。

ROS 2 节点作为控制器调用 Supervisor API 函数，以控制或操作仿真世界。用户主要通过服务和话题与该节点交互。

可以在启动 Webots 时，通过 ``WebotsLauncher`` 的 ``ros2_supervisor`` 参数自动创建这些节点：

.. code-block:: python

    webots = WebotsLauncher(
        world=PathJoinSubstitution([package_dir, 'worlds', world]),
        mode=mode,
        ros2_supervisor=True
    )

还必须将 ``webots._supervisor`` 对象包含在启动文件返回的 ``LaunchDescription`` 中：

.. code-block:: python

    return LaunchDescription([
        webots,
        webots._supervisor,

        # Webots 仿真退出后，此操作会关闭所有节点
        launch.actions.RegisterEventHandler(
            event_handler=launch.event_handlers.OnProcessExit(
                target_action=webots,
                on_exit=[
                    launch.actions.EmitEvent(event=launch.events.Shutdown())
                ],
            )
        )
    ])

有关 ``webots_ros2`` 项目启动文件的更多信息，请参阅 :doc:`基础 Webots 仿真 <./Setting-Up-Simulation-Webots-Basic>`。

Clock 话题
----------

``Ros2Supervisor`` 节点负责获取 Webots 仿真时间，并将其发布到 ``/clock`` 话题。

这意味着，如果其他节点将 ``use_sim_time`` 参数设置为 ``true``，就必须启动 ``Ros2Supervisor``。

有关 ``/clock`` 话题的更多信息，请参阅 `ROS Wiki <http://wiki.ros.org/Clock>`_。

导入 Webots 节点
----------------

``Ros2Supervisor`` 节点还允许通过服务，从字符串中生成 Webots 节点。

服务名称为 ``/Ros2Supervisor/spawn_node_from_string``，类型为 ``webots_ros2_msgs/srv/SpawnNodeFromString``。

``SpawnNodeFromString`` 类型接收一个名为 ``data`` 的字符串作为输入，并返回一个 ``success`` 布尔值。

Supervisor 节点会从输入字符串中读取导入节点的名称，并将其添加到内部列表，以便之后可能将其移除（参阅 :ref:`移除导入的 Webots 节点 <webots-supervisor-remove-node>`）。

节点通过 ``importMFNodeFromString(nodeString)`` `API 函数 <https://cyberbotics.com/doc/reference/supervisor?tab-language=python#wb_supervisor_field_import_mf_node_from_string>`_ 导入。

下面的示例将导入一个名为 ``imported_robot`` 的简单 Robot：

.. code-block:: console

    $ ros2 service call /Ros2Supervisor/spawn_node_from_string webots_ros2_msgs/srv/SpawnNodeFromString "data: Robot { name \"imported_robot\" }"

.. note::

    如果尝试在节点字符串中导入某些 PROTO，则必须在 ``.wbt`` 世界文件中将相应 URL 声明为 ``EXTERNPROTO`` 或 ``IMPORTABLE EXTERNPROTO``。

.. _webots-supervisor-remove-node:

移除导入的 Webots 节点
----------------------

通过 ``/Ros2Supervisor/spawn_node_from_string`` 服务导入节点后，也可以将其移除。

具体方法是向名为 ``/Ros2Supervisor/remove_node`` 的话题发布节点名称，该话题的消息类型为 ``std_msgs/msg/String``。

如果该节点确实存在于已导入节点列表中，就会调用 ``remove()`` `API 方法 <https://cyberbotics.com/doc/reference/supervisor?tab-language=python#wb_supervisor_node_remove>`_ 将其移除。

下面的示例展示如何移除名为 ``imported_robot`` 的 Robot：

.. code-block:: console

    $ ros2 topic pub --once /Ros2Supervisor/remove_node std_msgs/msg/String "{data: imported_robot}"

录制动画
--------

``Ros2Supervisor`` 节点还会创建两个额外服务，用于录制 HTML5 动画。

``/Ros2Supervisor/animation_start_recording`` 服务的类型为 ``webots_ros2_msgs/srv/SetString``，用于启动动画录制。

``SetString`` 类型接收一个名为 ``value`` 的字符串作为输入，并返回一个 ``success`` 布尔值。输入的 ``value`` 表示保存动画文件的目录的绝对路径。

下面的示例展示如何开始录制动画：

.. code-block:: console

    $ ros2 service call /Ros2Supervisor/animation_start_recording webots_ros2_msgs/srv/SetString "{value: \"<ABSOLUTE_PATH>/index.html\"}"

``/Ros2Supervisor/animation_stop_recording`` 服务的类型为 ``webots_ros2_msgs/srv/GetBool``，用于停止动画录制。

.. code-block:: console

    $ ros2 service call /Ros2Supervisor/animation_stop_recording webots_ros2_msgs/srv/GetBool "{ask: True}"

总结
----

本教程介绍了如何启用 ``Ros2Supervisor``，以及如何扩展 ROS 2 与 Webots 仿真之间的接口。该节点会创建多个服务和话题，用于与仿真交互并修改仿真内容。

你已经了解如何发布仿真时钟、动态导入和移除 Webots 节点，以及如何录制 HTML5 动画。