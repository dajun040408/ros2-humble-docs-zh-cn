.. _latest-release:

.. _lyrical-release:

Lyrical Luth（代号 ``lyrical``；2026 年 5 月）
============================================

.. toctree::
   :hidden:

   Lyrical-Luth-Complete-Changelog
   lyrical/release-timeline.rst
   lyrical/supported-platforms.rst

*Lyrical Luth* 是 ROS 2 的第十二个发行版。
这是一个长期支持（LTS）版本，支持期限截至 2031 年 5 月。

* `安装 Lyrical Luth <../../lyrical/Get-Started/Installation.html>`_
* :doc:`Lyrical 发行时间线 <lyrical/release-timeline>`
* :doc:`Lyrical 支持的平台 <lyrical/supported-platforms>`

Lyrical 新功能
-----------------------

本节介绍 ROS Lyrical 中的一些重要新功能。
如需查看全部变更，请参阅 :doc:`ROS Lyrical 完整变更日志 <Lyrical-Luth-Complete-Changelog>`。

.. contents:: Table of Contents
   :depth: 1
   :local:

回调组事件执行器（``rclcpp``）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

希望进一步提升执行器性能？
可以试试新的回调组事件执行器（Callback Group Events Executor）。
与其前身 ``EventsExecutor`` 一样，``EventsCBGExecutor`` 使用事件队列处理已就绪的实体。
不过，``EventsCBGExecutor`` 增加了对多个 ROS 时间源和多线程的支持。
与单线程和多线程执行器相比，``EventsCBGExecutor`` 的 CPU 使用量降低了 10% 到 15%。

可以通过实例化 ``rclcpp::executors::EventsCBGExecutor`` 进行体验：

.. code-block:: c++

    #include <rclcpp/rclcpp.hpp>

    // ... class MyNode ...

    int main(int argc, char ** argv)
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<MyNode>();
      rclcpp::executors::EventsCBGExecutor executor;
      executor.add_node(node);
      executor.spin();
      rclcpp::shutdown();
      return 0;
    }

正在使用可组合节点？
使用新增的 ``--executor-type`` 参数，启动一个采用 ``EventsCBGExecutor`` 的组件容器。

.. code-block:: console

    ros2 run rclcpp_components component_container --executor-type events-cbg

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <launch>
      <node_container pkg="rclcpp_components" exec="component_container" name="my_node_container" namespace="" args="--executor-type events-cbg">
        <!-- Your composable nodes here -->
      </node_container>
    </launch>

更多信息请参阅 `ros2/rclcpp#3097 <https://github.com/ros2/rclcpp/pull/3097>`_、`ros2/rclcpp#3134 <https://github.com/ros2/rclcpp/pull/3134>`_ 和 `ros2/rclcpp#3137 <https://github.com/ros2/rclcpp/pull/3137>`_。

参数范围描述符可检查整数数组和双精度数组的取值范围（``rclcpp``）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

你的节点是否包含整数数组或双精度数组参数？
是否需要限制这些数组中元素的取值？
现在，``rclcpp`` 节点可以验证这些数组参数的范围约束。
使用下面的代码，节点只允许将 ``my_integer_array`` 设置为由 2 到 10（含边界）之间的偶数组成的列表。

.. code-block:: c++

    rcl_interfaces::msg::ParameterDescriptor descriptor;
    descriptor.integer_range.resize(1);
    auto & integer_range = descriptor.integer_range.at(0);
    integer_range.from_value = 2;
    integer_range.to_value = 10;
    integer_range.step = 2;
    node->declare_parameter("my_integer_array", std::vector<int64_t>{2, 4, 6, 8, 10}, descriptor);

更多信息请参阅 `ros2/rclcpp#2828 <https://github.com/ros2/rclcpp/pull/2828>`_。

``AsyncNode`` 支持使用 ``asyncio``（``rclpy``）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

希望同时使用 ``asyncio`` 和 ``rclpy``？
可以使用新增的 ``AsyncNode`` 类。
该节点会运行一个 ``asyncio`` 事件循环。
你可以在订阅、服务和定时器回调中，对任意 ``asyncio`` 操作使用 ``await``。
例如，使用 ``await client.call(request)`` 等待服务调用，或使用能够感知仿真时间的 ``await clock.sleep(...)``。
与默认的 ``SingleThreadedExecutor`` 相比，该类的 CPU 使用量显著降低。

.. code-block:: python

    import asyncio
    import rclpy
    from rclpy.experimental import AsyncNode

    class HelloWorldNode(AsyncNode):
        def __init__(self):
            super().__init__('hello_world_node')
            self._timer = self.create_timer(5.0, self._cb)

        async def _cb(self):
            self.get_logger().info('Hello')
            await self.get_clock().sleep(1.0)
            self.get_logger().info('World!')

    async def _main():
        with rclpy.init():
            await HelloWorldNode().run()

    if __name__ == '__main__':
        asyncio.run(_main())

使用 ``rosidl::Buffer`` 发布消息，无需复制数据
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

你是否在 ROS 话题上发布数据，同时还需要在 GPU 等其他位置使用这些数据？
是否厌倦了发布前先将数据从 GPU 复制出来，又在订阅端将数据重新复制回 GPU？
使用 ``rosidl::Buffer`` 发布和订阅 ROS 消息，无需将数据从原有位置搬移出来。

在 C++ 中，所有 ``uint8[]`` 字段现在都使用 ``rosidl::Buffer<uint8_t>`` 类型，而不再使用 ``std::vector<uint8_t>``。
只需在 ROS 消息定义中使用 ``uint8[]`` 字段，并安装合适的 ``rosidl::BufferBackend`` 实现。
请注意，使用 ``rmw_fastrtps_cpp`` 或 ``rmw_zenoh_cpp`` 的发布者和订阅者可以使用此功能。

正在使用自定义硬件加速器或机器学习库？
你也可以从该功能中受益。

在 YAML 参数文件中标注类型
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

是否遇到过 ``rcl`` 将含义不明确的 YAML 参数值解析为错误类型的问题？
在 ROS Lyrical 中，可以使用 YAML 标签明确指定正确的数据类型。

.. code-block:: yaml

  my_node:
    ros__parameters:
      string_param: !!str true
      bool_param: !!bool yes
      int_param: !!int 0
      float_param: !!float 10
      seq_param: !!seq [10, 0, -10]
      map_param: !!map {str: string, bool: true, int: 10, float: 1.1}

更多信息请参阅 `ros2/rcl#1275 <https://github.com/ros2/rcl/pull/1275>`_。

在 launch 文件中设置每条日志消息的严重级别
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ROS Lyrical 现在支持在 launch 文件中为每条日志消息设置严重级别。
这使得调试时可以更容易地从日志文件中查找重要消息，或忽略不重要的消息。

可以使用 ``log`` action 新增的 ``level`` 参数指定日志级别。
也可以使用新增的 ``log_debug``、``log_info``、``log_warning`` 或 ``log_error`` action。

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <launch>
      <log level="INFO" message="Hello world! (log level=INFO)" />
      <log_debug message="Hello world debug!" />
      <log_info message="Hello world!" />
      <log_warning message="Hello world warning!" />
      <log_error message="Hello world error!" />
    </launch>


更多信息请参阅 `ros2/launch#866 <https://github.com/ros2/launch/pull/866>`_。

XML 和 YAML launch 文件新增替换表达式
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

你是否使用 XML 或 YAML launch 文件？
:doc:`替换表达式 <../Tutorials/Intermediate/Launch/Using-Substitutions>` 可以让 launch 文件在启动时计算变量。
现在，launch 前端（用于支持 XML 和 YAML launch 文件的组件）可以使用 ``string-join`` 和 ``path-join`` 替换表达式。

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <launch>
      <log_info message="Check out $(string-join . https://docs ros org)"/>
      <log_info message="Don't forget to source /$(path-join opt ros lyrical $(string-join . setup bash))"/>
    </launch>


更多信息请参阅 `ros2/launch#857 <https://github.com/ros2/launch/pull/857>`_ 和 `ros2/launch#943 <https://github.com/ros2/launch/pull/943>`_。

在运行时选择 ROS 日志后端
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

你是否需要将 ROS 与其他具有独立日志系统的框架一起使用？
ROS 支持替换日志后端，但以前必须从源码重新构建 ``rcl`` 才能实现。
现在可以在运行时切换日志实现！
设置 ``RCL_LOGGING_IMPLEMENTATION`` 环境变量即可切换日志后端。
有效取值包括：

* ``rcl_logging_spdlog``
* ``rcl_logging_noop``
* or your own custom logging implementation!

如果未指定该变量，ROS 默认使用 ``rcl_logging_spdlog``。

更多信息请参阅 `ros2/rcl#1178 <https://github.com/ros2/rcl/issues/1178>`_、`ros2/rcl#1276 <https://github.com/ros2/rcl/pull/1276>`_ 和 `ros2/rcl_logging#135 <https://github.com/ros2/rcl_logging/pull/135>`_。

通过 ROS 服务远程控制 bag 录制
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

希望远程控制 bag 录制？
可以使用 ``rosbag2`` 新增的服务执行以下操作：

* 开始录制：``~/record``
* 停止录制：``~/stop``
* 开始话题发现：``~/start_discovery``
* 停止话题发现：``~/stop_discovery``
* 查询发现状态：``~/is_discovery_running``

.. code-block:: bash

    ros2 bag record --all -o /tmp/my_awesome_bag

    # In another terminal, stop the existing recording
    ros2 service call /rosbag2_recorder/stop rosbag2_interfaces/srv/Stop "{}"
    # Start recording again at a new location
    ros2 service call /rosbag2_recorder/record rosbag2_interfaces/srv/Record "{uri: 'file:///tmp/my_awesome_bag_2'}"


更多信息请参阅 `ros2/rosbag2#2248 <https://github.com/ros2/rosbag2/pull/2248>`_。

使用 Python 控制 bag 回放和录制
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

希望通过程序控制 bag 的回放和录制？
此前，Python 用户只能依赖阻塞式、类似命令行工具的辅助接口。
现在，Python 用户可以通过 API 暂停、恢复、停止、跳转、播放下一条消息、控制 spin，并等待事件。

录制示例：

.. code-block:: python

    import rclpy
    import rosbag2_py

    with rclpy.init():
        # Configure storage and initialize the recorder
        storage_opts = rosbag2_py.StorageOptions(uri='/tmp/my_awesome_bag', storage_id='mcap')
        record_opts = rosbag2_py.RecordOptions()
        record_opts.all_topics = True

        recorder = rosbag2_py.Recorder(storage_opts, record_opts)

        # Start the ROS node spinner and kick off the recording thread
        recorder.start_spin()
        recorder.record()

        # Pause the recording and verify the current state
        recorder.pause()
        print(recorder.is_paused())

        # Terminate recording and shut down the spinner threads
        recorder.stop()
        recorder.stop_spin()

回放示例：

.. code-block:: python

    import rclpy
    import rosbag2_py

    with rclpy.init():
        # Configure storage and initialize the player
        storage_opts = rosbag2_py.StorageOptions(uri='/tmp/my_awesome_bag', storage_id='mcap')
        play_opts = rosbag2_py.PlayOptions()
        play_opts.start_paused = True

        player = rosbag2_py.Player(storage_opts, play_opts)

        # Start the ROS node spinner and kick off the playback thread
        player.start_spin()
        player.play()

        # Verify playback startup and retrieve bag timing metadata
        print(player.wait_for_playback_to_start(1.0))
        print(player.wait_for_playback_to_start_exclusively(1.0))
        print(player.get_starting_time())
        print(player.get_playback_duration())

        # Control the playback state and step through messages manually
        print(player.is_paused())
        print(player.play_next())
        player.resume()
        player.pause()
        player.seek(0)

        # Await playback completion and terminate the worker threads
        print(player.wait_for_playback_to_finish(1.0))
        print(player.wait_for_playback_to_finish_exclusively(1.0))
        player.stop()
        player.stop_spin()

更多信息请参阅 `ros2/rosbag2#2047 <https://github.com/ros2/rosbag2/pull/2047>`_、`ros2/rosbag2#2062 <https://github.com/ros2/rosbag2/pull/2062>`_、`ros2/rosbag2#2061 <https://github.com/ros2/rosbag2/pull/2061>`_ 和 `ros2/rosbag2#2095 <https://github.com/ros2/rosbag2/pull/2095>`_。

限制 bag 文件数量的循环录制
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

机器人磁盘空间有限，但仍需要持续录制数据？
可以试试新增的 ``--max-bag-files`` 选项。
该选项会限制磁盘上保存的 bag 文件数量；创建新的分片文件时，会自动删除最旧的分片文件。

.. code-block:: bash

    # Max bag size: 100MB
    ros2 bag record --all --max-bag-size 100000000 --max-bag-files 5

更多信息请参阅 `ros2/rosbag2#2218 <https://github.com/ros2/rosbag2/pull/2218>`_。

更易识别的 bag 分片文件名
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

是否难以区分不同的 bag 文件？
现在，``rosbag2`` 会为 bag 分片生成更具描述性的名称，便于识别并按时间顺序追踪。

.. code-block:: text

   {counter}_{prefix}_{timestamp}.{extension}

* **counter**：分片索引（从 0 开始的整数，*不补零*）
* **prefix**：取自 bag 目录名称，并移除默认的时间戳后缀。
* **timestamp**：文件创建时的本地时间，格式为 ``YYYY_MM_DD-HH_MM_SS``。
* **extension**：bag 文件扩展名，例如 ``.mcap``、``.db3``。

更多信息请参阅 `ros2/rosbag2#2265 <https://github.com/ros2/rosbag2/pull/2265>`_。

通过 ``rosbag2`` 消息丢失可观测性尽早发现数据丢失
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

假设你已经为机器人构建了一套可靠的数据录制系统，但系统仍然可能出现问题。
你如何*确定*问题确实发生了？
当然是使用 ``rosbag2`` 新增的消息丢失可观测性功能！

现在，``rosbag2`` 会从传输层和录制器内部收集消息丢失统计信息。
它会在 ``events/rosbag2_messages_lost`` 话题上发布各个话题的增量丢失事件。
可以使用 ``--stats_max_publishing_rate`` 控制统计信息的发布频率。

.. code-block:: bash

    # Publish message loss statistics at most 10 Hz
    ros2 bag record --all --stats_max_publishing_rate 10 -o /tmp/my_awesome_bag
    # If all is going well, you should see no output from this command
    ros2 topic echo /events/rosbag2_messages_lost

更多信息请参阅 `ros2/rosbag2#2039 <https://github.com/ros2/rosbag2/pull/2039>`_、`ros2/rosbag2#2144 <https://github.com/ros2/rosbag2/pull/2144>`_ 和 `ros2/rosbag2#2150 <https://github.com/ros2/rosbag2/pull/2150>`_。


支持 ``fish`` Shell
^^^^^^^^^^^^^^^^^^^^^^

你喜欢使用 `fish shell <https://fishshell.com/>`_ 吗？
希望在 ROS 中使用它吗？
现在可以了！
试试新增的 ``setup.fish`` 脚本。

.. code-block:: shell

    source /opt/ros/lyrical/setup.fish

更多信息请参阅 `ros2/ros2cli#1211 <https://github.com/ros2/ros2cli/pull/1211>`_ 和 `ament/ament_package#164 <https://github.com/ament/ament_package/pull/164>`_。
如需在 ``fish`` Shell 中使用 ``colcon``，请查看 `@Sunrisepeak <https://github.com/Sunrisepeak>`_ 提供的 `colcon-fish 软件包 <https://github.com/ros-x/colcon-fish>`_。

使用 ``ros2 param get`` 获取所有节点的参数
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

你是否正在使用仿真时间？
如何确认所有节点都在使用仿真时间？
使用 ``ros2 param get <param name>`` 获取所有节点中某个参数的值。

.. image:: images/ros2_param_get_use_sim_time.gif

更多信息请参阅 `ros2/ros2cli#1174 <https://github.com/ros2/ros2cli/pull/1174>`_。

使用 ``ros2 param`` 在单个节点上批量获取和设置参数
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

希望一次性获取或设置同一节点的多个参数？
使用 ``ros2 param get <node name> <param1> <param2> ...`` 从单个节点获取多个参数值。

.. code-block:: console

    $ ros2 param get /robot_state_publisher frame_prefix ignore_timestamp publish_frequency
    frame_prefix:
      String value is:
    ignore_timestamp:
      Boolean value is: False
    publish_frequency:
      Double value is: 20.0

使用 ``ros2 param set <node name> <param1> <value1> <param2> <value2> ...`` 在单个节点上设置多个参数值。

.. code-block:: console

    $ ros2 param set /robot_state_publisher frame_prefix foo ignore_timestamp True publish_frequency 10.0
    frame_prefix: Set parameter successful
    ignore_timestamp: Set parameter successful
    publish_frequency: Set parameter successful


更多信息请参阅 `ros2/ros2cli#1203 <https://github.com/ros2/ros2cli/pull/1203>`_ 和 `ros2/ros2cli#1204 <https://github.com/ros2/ros2cli/pull/1204>`_。

``ros2 doctor --report`` 现在会报告 Actions、Services 和环境变量
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``ros2 doctor --report`` 现在会包含 Actions、Services 以及 ROS 相关环境变量的信息。
可以将该报告附加到 GitHub Issue 或 AI 提示中，以便更快地排查问题。

.. code-block:: console

    $ ros2 doctor --report

      ACTION LIST
    action                 : none
    action server count    : 0
    action client count    : 0

      ROS ENVIRONMENT
    ROS environment variables        : ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET, ROS_DISTRO=lyrical
    rcutils environment variables    :
    rmw environment variables        :
    # ...

      SERVICE LIST
    service          : /dummy_joint_states/describe_parameters
    service count    : 1
    client count     : 0
    service          : /dummy_joint_states/get_parameter_types
    service count    : 1
    client count     : 0
    # ...


更多信息请参阅 `ros2/ros2cli#1059 <https://github.com/ros2/ros2cli/pull/1059>`_、`ros2/ros2cli#1076 <https://github.com/ros2/ros2cli/pull/1076>`_ 和 `ros2/ros2cli#1045 <https://github.com/ros2/ros2cli/pull/1045>`_。

详细服务信息：``ros2 service info --verbose``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

是否正在排查 ROS 客户端与 ROS 服务之间 QoS 设置不匹配的问题？
可以试试 ``ros2 service info`` 新增的 ``--verbose`` 选项。
与 ``ros2 topic info`` 类似，该选项会输出客户端和服务的详细信息，帮助你排查问题。

.. code-block:: console

    $ ros2 service info --verbose /robot_state_publisher/list_parameters
    Type: rcl_interfaces/srv/ListParameters
    Clients count: 0
    Services count: 1
    Node name: robot_state_publisher
    Node namespace: /
    Service type: rcl_interfaces/srv/ListParameters
    Service type hash: RIHS01_3e6062bfbb27bfb8730d4cef2558221f51a11646d78e7bb30a1e83afac3aad9d
    Endpoint type: SERVER
    Endpoint count: 2
    GIDs:
    - Request Reader : 01.0f.c8.b6.fe.43.b3.44.00.00.00.00.00.00.0e.04
    - Response Writer : 01.0f.c8.b6.fe.43.b3.44.00.00.00.00.00.00.0f.03
    QoS profiles:
    - Request Reader :
          Reliability: RELIABLE
          History (Depth): KEEP_LAST (1000)
          Durability: VOLATILE
          Lifespan: Infinite
          Deadline: Infinite
          Liveliness: AUTOMATIC
          Liveliness lease duration: Infinite
    - Response Writer :
          Reliability: RELIABLE
          History (Depth): KEEP_LAST (1000)
          Durability: VOLATILE
          Lifespan: Infinite
          Deadline: Infinite
          Liveliness: AUTOMATIC
          Liveliness lease duration: Infinite

希望通过程序获取客户端和服务的信息？
可以使用新增的 C++ 和 Python API。

.. code-block:: python

    node.get_servers_info_by_service('some/service/name')
    node.get_clients_info_by_service('some/service/name')

.. code-block:: c++

    node->get_servers_info_by_service("some/service/name");
    node->get_clients_info_by_service("some/service/name");

更多信息请参阅 `ros2/ros2cli#916 <https://github.com/ros2/ros2cli/pull/916>`_、`ros2/rclpy#1307 <https://github.com/ros2/rclpy/pull/1307>`_ 和 `ros2/rclcpp#2569 <https://github.com/ros2/rclcpp/pull/2569>`_。

``ros2 topic bw`` multiple topics at once
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

是否想知道哪些话题占用了最多网络带宽？
现在可以同时对多个话题使用 ``ros2 topic bw``。
通过名称指定多个话题：

.. code-block:: bash

    ros2 topic bw /tf /joint_states

也可以传入 ``--all``，实时查看带宽统计信息。

.. image:: images/ros2_topic_bw_all.gif

更多信息请参阅 `ros2/ros2cli#1124 <https://github.com/ros2/ros2cli/pull/1124>`_ 和 `ros2/ros2cli#1130 <https://github.com/ros2/ros2cli/pull/1130>`_。

URDF 改进
^^^^^^^^^^^^^^^^^

URDF 新增了几项功能：

* Quaternions
* Capsule geometry
* Acceleration, deceleration, and jerk limits

在机器人描述中添加 ``version="1.2"`` 即可启用这些功能。

.. code-block:: xml

    <?xml version="1.0" ?>
    <robot name="simple_capsule_arm" version="1.2">

      <link name="link1">
        <visual>
          <origin xyz="0 0 0.25" quat_xyzw="0 0 0 1"/>
          <geometry>
            <capsule radius="0.1" length="0.5"/>
          </geometry>
        </visual>
        <collision>
          <origin xyz="0 0 0.25" quat_xyzw="0 0 0 1"/>
          <geometry>
            <capsule radius="0.1" length="0.5"/>
          </geometry>
        </collision>
      </link>

      <joint name="joint1" type="revolute">
        <!-- ... -->
        <!-- Using quaternion for a 90-degree pitch rotation (y-axis) -->
        <origin xyz="0 0 0.5" quat_xyzw="0 0.7071068 0 0.7071068"/>
        <!-- Demonstrating new and existing limits -->
        <limit lower="-1.57" upper="1.57" effort="100.0" velocity="2.0" acceleration="10.0" deceleration="5.0" jerk="50.0"/>
      </joint>

      <!-- ... -->
    </robot>

更多信息请参阅 `ros/urdfdom#235 <https://github.com/ros/urdfdom/pull/235>`_、`ros/urdfdom#238 <https://github.com/ros/urdfdom/pull/238>`_ 和 `ros/urdfdom#212 <https://github.com/ros/urdfdom/pull/212>`_。

请注意，Robot Model 插件`目前尚不支持胶囊几何体 <https://github.com/ros2/rviz/issues/1734>`_。
欢迎为该功能提交 Pull Request！

``robot_state_publisher`` can read the robot description from a topic
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在大多数 ROS 系统中，``robot_state_publisher`` 节点主要执行两项工作：

* It publishes the ``robot_description`` on a topic, and
* It publishes TF transforms given joint positions.

如果你曾尝试为具有内部机器人模型的框架添加 ROS 接口，可能会希望这两项工作能够由两个独立工具完成。
现在可以实现了！
将 ``use_robot_description_topic`` 参数设置为 ``true``，即可让 ``robot_state_publisher`` 订阅 ``robot_description`` 话题，而不是发布该话题。
随后，让其他机器人框架在该话题上发布自己的机器人描述。

更多信息请参阅 `ros/robot_state_publisher#234 <https://github.com/ros/robot_state_publisher/pull/234>`_。

资源检索服务
^^^^^^^^^^^^^^^^^^^^^^^^^^

假设你正在现场调试一台机器人。
你在笔记本电脑上打开 RViz，却没有安装正确版本的机器人描述。
在 ROS Kilted 中，RViz 新增了通过 ROS 服务 ``/rviz/get_resource`` 从网络加载网格的能力，但该能力仅限 RViz 使用。
ROS Lyrical 提供了通用的 ``resource_retriever_service``，使任何节点都可以通过网络加载网格。

.. code-block:: c++

    resource_retriever::RetrieverVec plugins = resource_retriever::default_plugins();
    // Create a RosServiceResourceRetriever plugin
    plugins.push_back(std::make_shared<RosServiceResourceRetriever>(*node));
    // Give that plugin to your Retriever instance
    resource_retriever::Retriever retriever(plugins);

更多信息请参阅 `ros2/rviz#1698 <https://github.com/ros2/rviz/pull/1698>`_。

允许多次调用 ``ament_python_install_package``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在，功能包可以使用相同的 Python 包名称，多次调用 ``ament_python_install_package()``。
这样便可以同时使用 ``rosidl_generate_interfaces()`` 和 ``ament_python_install_package()``，将生成的消息和代码放入同一个 Python 包中。

虽然可以将代码和消息定义放在同一个功能包中，但最佳实践仍然是将消息定义放在独立的功能包中。
这样，其他项目就可以只依赖消息定义，而不必依赖可能并不需要的代码及其依赖项。

更多信息请参阅 `ament/ament_cmake#587 <https://github.com/ament/ament_cmake/pull/587>`_。

新增 CMake target：``ament_cmake_ros_core::ament_ros_defaults``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

是否厌倦了在不同分支中分别指定不同的 C 和 C++ 标准版本？
现在可以使用新的 CMake target ``ament_cmake_ros_core::ament_ros_defaults`` 自动完成设置。
该 target 使用 `target_compile_features <https://cmake.org/cmake/help/v3.20/command/target_compile_features.html>`_ 指定 C 和 C++ 版本要求。

.. code-block:: cmake

    find_package(ament_cmake_ros REQUIRED)
    target_link_libraries(my_library PUBLIC ament_cmake_ros_core::ament_ros_defaults)

更多信息请参阅 `ros2/ament_cmake_ros#62 <https://github.com/ros2/ament_cmake_ros/pull/62>`_。

新增线程命名工具
^^^^^^^^^^^^^^^^^^^^^^^^^^^

正在排查多线程问题？
可以使用 ``rcpputils`` 中新增的两个工具获取和设置线程名称。
这样可以更轻松地在 ``gdb`` 等调试器中识别线程。

.. code-block:: c++

    #include <iostream>
    #include <rcpputils/thread_name.hpp>

    int main() {
        rcpputils::set_thread_name("map_thread");
        std::cout << rcpputils::get_thread_name() << "\n";
    }


更多信息请参阅 `ros2/rcpputils#213 <https://github.com/ros2/rcpputils/pull/213>`_。

新增 ``rcutils`` API
^^^^^^^^^^^^^^^^^^^^

``rcutils`` 软件包新增了一些工具函数。
如果你的平台不提供 ``strnlen``，现在可以改用 ``rcutils_strnlen``。

.. code-block:: c

    #include <stdio.h>

    #include <rcutils/strnlen.h>

    int main() {
        const char *str = "Hello world";
        size_t len = rcutils_strnlen(str, 100);
        printf("%zu\n", len);
        return 0;
    }

需要对 Base64 数据进行编码或解码？
可以使用新增的 ``rcutils_encode_base64`` 和 ``rcutils_decode_base64`` 函数。

.. code-block:: c

    #include <assert.h>
    #include <stdio.h>
    #include <string.h>

    #include <rcutils/allocator.h>
    #include <rcutils/base64.h>
    #include <rcutils/types/uint8_array.h>

    int main() {
        rcutils_allocator_t allocator = rcutils_get_default_allocator();

        rcutils_uint8_array_t input = rcutils_get_zero_initialized_uint8_array();
        assert(rcutils_uint8_array_init(&input, 11, &allocator) == RCUTILS_RET_OK);
        memcpy(input.buffer, "Hello World", 11);
        input.buffer_length = 11;

        char *encoded = NULL;
        assert(rcutils_encode_base64(&input, &encoded, &allocator) == RCUTILS_RET_OK);
        printf("%s\n", encoded);

        rcutils_uint8_array_t decoded = rcutils_get_zero_initialized_uint8_array();
        assert(rcutils_decode_base64(encoded, &decoded, &allocator) == RCUTILS_RET_OK);
        printf("%.*s\n", (int)decoded.buffer_length, (char *)decoded.buffer);

        allocator.deallocate(encoded, allocator.state);
        assert(rcutils_uint8_array_fini(&input) == RCUTILS_RET_OK);
        assert(rcutils_uint8_array_fini(&decoded) == RCUTILS_RET_OK);
        return 0;
    }

更多信息请参阅 `ros2/rcutils#430 <https://github.com/ros2/rcutils/pull/430>`_ 和 `ros2/rcutils#533 <https://github.com/ros2/rcutils/pull/533>`_。

新增 ``rcl`` API
^^^^^^^^^^^^^^^^

如果你维护 ROS 客户端库，可能会对以下新增的 ``rcl`` API 感兴趣：

``rcl_lifecycle_get_transition_label_by_id``
""""""""""""""""""""""""""""""""""""""""""""
根据生命周期转换 ID 获取便于人类阅读的字符串标签。
使用该标签记录日志、调试或显示状态转换，无需手动将 ID 映射为字符串。

``rcl_subscription_is_cft_supported``
"""""""""""""""""""""""""""""""""""""
检查底层中间件是否支持订阅内容过滤话题（Content Filtered Topics，CFT）。
在应用或配置消息内容过滤器之前，可以安全地验证中间件是否支持过滤。

``rcl_action_count_clients``
""""""""""""""""""""""""""""
查询 ROS graph，统计指定 action 名称对应的活动 action 客户端数量。
Action 服务器可以在消耗资源前确认客户端是否存在，工具也可以据此检查 graph 状态。

``rcl_action_count_servers``
""""""""""""""""""""""""""""
查询 ROS graph，统计指定 action 名称对应的活动 action 服务器数量。
Action 客户端可以在发送目标请求之前，确认服务器是否在线。

``rcl_timer_exchange_callback_data``
""""""""""""""""""""""""""""""""""""
在定时器回调执行时，更新传递给该回调的用户数据指针。
无需重新创建正在运行的定时器实例，即可动态替换回调上下文或状态。

``rcl_action_server_set_expired_event_callback``
""""""""""""""""""""""""""""""""""""""""""""""""
注册自定义事件回调，当 action 服务器的目标过期定时器触发时执行该回调。
借助事件驱动的执行方式，可以异步处理过期目标的清理操作或通知。

更多信息请参阅以下 Pull Request：

* `ros2/rcl#1229 <https://github.com/ros2/rcl/pull/1229>`_
* `ros2/rcl#1257 <https://github.com/ros2/rcl/pull/1257>`_
* `ros2/rcl#1293 <https://github.com/ros2/rcl/pull/1293>`_
* `ros2/rcl#1294 <https://github.com/ros2/rcl/pull/1294>`_
* `ros2/rcl#1295 <https://github.com/ros2/rcl/pull/1295>`_

使用 ``class_loader`` 向插件传递构造函数参数
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

现在可以通过 ``class_loader`` 向插件传递参数。
这样就不再需要在插件 API 中提供初始化方法。
只需在插件基类中特化 ``class_loader::InterfaceTraits<>`` 即可。

.. code-block:: c++

    class MyPluginWithConstructor
    {
    public:
      // constructor parameters for the base class do not need to match the derived classes
      explicit MyPluginWithConstructor(std::string) {}
      virtual ~MyPluginWithConstructor() = default;

      virtual int some_api() = 0;
    };

    template<>
    struct class_loader::InterfaceTraits<MyPluginWithConstructor>
    {
      // Define constructor arguments that you must pass to instantiate a plugin
      using constructor_parameters = class_loader::ConstructorParameters<std::string,
          std::unique_ptr<int>>;
    };


更多信息请参阅 `ros/class_loader#223 <https://github.com/ros/class_loader/pull/223>`_。

运行时跟踪退出机制
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

`Removing the built-in tracing instrumentation from ROS 2 <https://github.com/ros2/ros2_tracing/blob/lyrical/README.md#removing-the-instrumentation>`_ or `excluding tracepoints from the instrumentation <https://github.com/ros2/ros2_tracing/blob/lyrical/README.md#excluding-tracepoints>`_ have so far been build-time options only.
Linux 二进制版本默认启用上述功能。

如果不希望在运行时加载跟踪器（从而禁用所有插桩），请将 ``TRACETOOLS_RUNTIME_DISABLE`` 环境变量设置为 ``1``：

.. code-block:: console

    $ export TRACETOOLS_RUNTIME_DISABLE=1
    $ ros2 run tracetools status
    Tracing disabled

更多信息请参阅 `ros2/ros2_tracing#185 <https://github.com/ros2/ros2_tracing/pull/185>`_。

长期跟踪功能改进
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

快照模式跟踪
"""""""""""""""""""""

默认情况下，跟踪会话会持续将跟踪数据写入磁盘。
使用 LTTng `快照模式 <https://lttng.org/docs/v2.13/#doc-tracing-session-mode>`_ 的跟踪会话会将跟踪数据存储在内存中，只有在`获取快照 <https://lttng.org/docs/v2.13/#doc-taking-a-snapshot>`_ 时才写入磁盘。
当内存缓冲区写满时，最旧的数据会被丢弃，从而保留滚动历史记录；可以通过配置子缓冲区大小控制历史记录的容量。
这种“飞行记录器”模式适合仅在出现值得关注的事件时捕获跟踪数据，避免持续写入磁盘，从而进一步降低运行时性能开销。

`Snapshot mode tracing <https://github.com/ros2/ros2_tracing/tree/lyrical#tracing-in-snapshot-mode>`_ is available in ``ros2_tracing`` through the `ros2 trace command <https://github.com/ros2/ros2_tracing/tree/lyrical#trace-command-1>`_ and the `Trace launch file action <https://github.com/ros2/ros2_tracing/tree/lyrical#launch-file-trace-action-1>`_.

更多信息请参阅 `ros2/ros2_tracing#195 <https://github.com/ros2/ros2_tracing/pull/195>`_ 和 `ros2/ros2_tracing#206 <https://github.com/ros2/ros2_tracing/pull/206>`_。

双会话跟踪
""""""""""""""""""""

`Dual session mode <https://github.com/ros2/ros2_tracing/tree/lyrical#dual-session-tracing>`_ solves the problem of losing initialization trace data by using two separate tracing sessions: one for initialization events in snapshot mode, and another normal tracing session for runtime events.
这样便可以在任意时刻开始主动记录跟踪数据，同时不会丢失初始化阶段的数据。

使用 ``dual_session=True`` 的 ``Trace`` action，以快照模式启动初始化数据会话。
然后使用带有 ``--dual-session`` 选项的 trace 命令，为初始化会话获取快照并启动运行时会话。

更多信息请参阅 `ros2/ros2_tracing#191 <https://github.com/ros2/ros2_tracing/pull/191>`_ 和 `ros2/ros2_tracing#196 <https://github.com/ros2/ros2_tracing/pull/196>`_。
