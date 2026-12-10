.. redirect-from::

    Logging-and-logger-configuration
    Tutorials/Logging-and-logger-configuration

日志记录
=======

.. contents:: Table of Contents
   :depth: 2
   :local:

有关可用功能的详细信息，请参阅 `日志记录页面 <../../Concepts/Intermediate/About-Logging>`__。

在代码中使用日志语句
----------------------------

基本日志
^^^^^^^^^^^^^

以下代码会让 ROS 2 节点输出 ``DEBUG`` 严重级别的日志消息：

.. tabs::

    .. group-tab:: C++

        .. code-block:: C++

            // printf 风格
            RCLCPP_DEBUG(node->get_logger(), "My log message %d", 4);

            // C++ 流风格
            RCLCPP_DEBUG_STREAM(node->get_logger(), "My log message " << 4);

    .. group-tab:: Python

        .. code-block:: python

            node.get_logger().debug('My log message %d' % (4))

注意，两种情况下都不会添加末尾换行符，因为日志基础设施会自动添加换行符。

只记录第一次
^^^^^^^^^^^^^^^^^^^^^^^^^^^

以下代码会让 ROS 2 节点输出 ``INFO`` 级别的日志消息，但只在第一次执行到该语句时输出：

.. tabs::

    .. group-tab:: C++

        .. code-block:: C++

            // printf 风格
            RCLCPP_INFO_ONCE(node->get_logger(), "My log message %d", 4);

            // C++ 流风格
            RCLCPP_INFO_STREAM_ONCE(node->get_logger(), "My log message " << 4);

    .. group-tab:: Python

        .. code-block:: python

            num = 4
            node.get_logger().info(f'My log message {num}', once=True)

跳过第一次日志
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

以下代码会让 ROS 2 节点输出 ``WARN`` 级别的日志消息，但第一次执行时不会输出：

.. tabs::

    .. group-tab:: C++

        .. code-block:: C++

            // printf 风格
            RCLCPP_WARN_SKIPFIRST(node->get_logger(), "My log message %d", 4);

            // C++ 流风格
            RCLCPP_WARN_STREAM_SKIPFIRST(node->get_logger(), "My log message " << 4);

    .. group-tab:: Python

        .. code-block:: python

            num = 4
            node.get_logger().warning('My log message {0}'.format(num), skip_first=True)

节流日志
^^^^^^^^^^^^^^^^^

以下代码会让 ROS 2 节点输出 ``ERROR`` 级别的日志消息，但每秒最多输出一次。

指定消息间隔的参数以毫秒为单位，应使用整数类型，以便转换为 ``rcutils_duration_value_t``（即 ``int64_t``）：

.. tabs::

    .. group-tab:: C++

        .. code-block:: C++

            // printf 风格
            RCLCPP_ERROR_THROTTLE(node->get_logger(), *node->get_clock(), 1000, "My log message %d", 4);

            // C++ 流风格
            RCLCPP_ERROR_STREAM_THROTTLE(node->get_logger(), *node->get_clock(), 1000, "My log message " << 4);

            // 目前，使用 nanoseconds() 方法将现有 rclcpp::Duration 值转换为毫秒，参见 https://github.com/ros2/rclcpp/issues/1929
            RCLCPP_ERROR_STREAM_THROTTLE(node->get_logger(), *node->get_clock(), msg_interval.nanoseconds()/1000000, "My log message " << 4);

    .. group-tab:: Python

        .. code-block:: python

            num = 4
            node.get_logger().error(f'My log message {num}', throttle_duration_sec=1)

跳过首次执行的节流日志
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

以下代码会让 ROS 2 节点输出 ``DEBUG`` 级别的日志消息，每秒最多一次，并跳过第一次执行：

.. tabs::

    .. group-tab:: C++

        .. code-block:: C++

            // printf 风格
            RCLCPP_DEBUG_SKIPFIRST_THROTTLE(node->get_logger(), *node->get_clock(), 1000, "My log message %d", 4);

            RCLCPP_DEBUG_SKIPFIRST_THROTTLE(node->get_logger(), *node->get_clock(), 1000, "My log message " << 4);

    .. group-tab:: Python

        .. code-block:: python

            num = 4
            node.get_logger().debug(f'My log message {num}', skip_first=True, throttle_duration_sec=1.0)

日志演示
------------

此 `演示 <https://github.com/ros2/demos/tree/{REPOS_FILE_BRANCH}/logging_demo>`_ 展示了不同类型的日志调用，以及如何在本地和外部配置不同 Logger 的严重级别。

启动演示：

.. code-block:: console

   $ ros2 run logging_demo logging_demo_main

运行一段时间后，会看到各种具有不同属性的日志调用输出。
初始情况下，只会显示 ``INFO`` 及以上严重级别（``WARN``、``ERROR``、``FATAL``）的消息。
注意，第一条消息只会记录一次。即使程序每次迭代都会执行到该行，这也是该日志调用本身的行为。

日志目录配置
-------------------------------

可以通过两个环境变量配置日志目录：``ROS_LOG_DIR`` 和 ``ROS_HOME``。
规则如下：

* 如果 ``ROS_LOG_DIR`` 已设置且非空，则使用 ``$ROS_LOG_DIR``。
* 否则使用 ``$ROS_HOME/log``；如果 ``ROS_HOME`` 未设置或为空，则将其视为 ``~/.ros``。

例如，将日志目录设置为 ``~/my_logs``：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export ROS_LOG_DIR=~/my_logs
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: macOS

    .. code-block:: console

      $ export ROS_LOG_DIR=~/my_logs
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: Windows

    .. code-block:: console

      $ set "ROS_LOG_DIR=~/my_logs"
      $ ros2 run logging_demo logging_demo_main

之后可以在 ``~/my_logs/`` 下找到日志。

也可以设置 ``ROS_HOME``，日志目录将相对于该目录，即 ``$ROS_HOME/log``。
``ROS_HOME`` 旨在为需要基础目录的工具提供统一位置。
注意，此时 ``ROS_LOG_DIR`` 必须未设置或为空。
例如，将 ``ROS_HOME`` 设置为 ``~/my_ros_home``：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export ROS_HOME=~/my_ros_home
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: macOS

    .. code-block:: console

      $ export ROS_HOME=~/my_ros_home
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: Windows

    .. code-block:: console

      $ set "ROS_HOME=~/my_ros_home"
      $ ros2 run logging_demo logging_demo_main

之后可以在 ``~/my_ros_home/log/`` 下找到日志。

Logger 级别配置：程序内
--------------------------------------------

运行 10 次迭代后，演示会将 Logger 级别设置为 ``DEBUG``，因此会输出更多消息。

部分调试消息会触发额外函数或表达式的计算；此前由于未启用 ``DEBUG`` 日志调用，这些计算会被跳过。
有关演示中日志调用的详细说明，请参阅 `源码 <https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/logging_demo/src/logger_usage_component.cpp>`__；完整的日志调用列表请参阅 rclcpp 日志文档。

Logger 级别配置：外部配置
--------------------------------------

未来将提供一种通用方式，在运行时从外部配置 Logger（类似于 ROS 1 中的 `rqt_logger_level <https://wiki.ros.org/rqt_logger_level>`__，它通过远程过程调用配置 Logger）。
**目前 ROS 2 尚未正式支持这一通用概念。**
在此期间，本演示提供了一个**示例**服务，可以从外部请求配置进程中已知名称的 Logger 的严重级别。

前面启动的演示已经运行了该示例服务。
要将演示 Logger 的级别重新设置为 ``INFO``，可以调用以下服务：

.. code-block:: console

   $ ros2 service call /config_logger logging_demo/srv/ConfigLogger "{logger_name: 'logger_usage_demo', level: INFO}"

只要知道 Logger 的名称，该服务就可以配置进程中运行的任意 Logger。
这也包括 ROS 2 核心中的 Logger，例如通用客户端库功能包 ``rcl``。
要为 ``rcl`` 启用 DEBUG 日志，请调用：

.. code-block:: console

   $ ros2 service call /config_logger logging_demo/srv/ConfigLogger "{logger_name: 'rcl', level: DEBUG}"

此时应该能看到 ``rcl`` 开始输出调试信息。

使用 Logger 配置组件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

响应 Logger 配置请求的服务器被开发为一个组件，因此可以将其添加到现有的基于组合的系统中。
例如，如果使用 `容器运行节点 <../Intermediate/Composition>`，要配置 Logger，只需请求容器额外加载 ``logging_demo::LoggerConfig`` 组件。

例如，如果想调试 ``composition::Talker`` 演示，可以按常规方式启动 talker：

终端 1：

.. code-block:: console

   $ ros2 run rclcpp_components component_container

终端 2：

.. code-block:: console

   $ ros2 component load /ComponentManager composition composition::Talker

需要启用 DEBUG 日志时，在终端 2 中加载 ``LoggerConfig`` 组件：

终端 2：

.. code-block:: console

   $ ros2 component load /ComponentManager logging_demo logging_demo::LoggerConfig

最后，通过空名称的 Logger 配置所有尚未设置级别的 Logger，使其使用 DEBUG 严重级别。
注意，已经显式配置严重级别的 Logger 不会受到此调用的影响。

终端 2：

.. code-block:: console

   $ ros2 service call /config_logger logging_demo/srv/ConfigLogger "{logger_name: '', level: DEBUG}"

此时，进程中此前尚未设置级别的 Logger（包括 ROS 2 核心中的 Logger）都应该开始输出调试信息。

Logger 级别配置：命令行
----------------------------------------

从 ROS 2 Bouncy 版本开始，可以通过命令行配置尚未显式设置严重级别的 Logger。
使用以下命令行参数重新启动演示：


.. code-block:: console

   $ ros2 run logging_demo logging_demo_main --ros-args --log-level debug

该命令会将所有未设置 Logger 的默认严重级别设为 DEBUG。
你应该能看到演示程序本身以及 ROS 2 核心 Logger 输出调试信息。

从 ROS 2 Galactic 版本开始，也可以通过命令行配置单个 Logger 的严重级别。
使用以下命令行参数重新启动演示：

.. tabs::

  .. group-tab:: Galactic and newer

    .. code-block:: console

      $ ros2 run logging_demo logging_demo_main --ros-args --log-level logger_usage_demo:=debug


控制台输出格式
^^^^^^^^^^^^^^^^^^^^^^^^^

如果希望输出格式包含更多或更少的信息，可以使用 ``RCUTILS_CONSOLE_OUTPUT_FORMAT`` 环境变量。
例如，要额外输出时间戳和日志调用位置，请停止演示，设置环境变量后重新启动：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export RCUTILS_CONSOLE_OUTPUT_FORMAT="[{severity} {time}] [{name}]: {message} ({function_name}() at {file_name}:{line_number})"
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: macOS

    .. code-block:: console

      $ export RCUTILS_CONSOLE_OUTPUT_FORMAT="[{severity} {time}] [{name}]: {message} ({function_name}() at {file_name}:{line_number})"
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: Windows

    .. code-block:: console

      $ set "RCUTILS_CONSOLE_OUTPUT_FORMAT=[{severity} {time}] [{name}]: {message} ({function_name}() at {file_name}:{line_number})"
      $ ros2 run logging_demo logging_demo_main

此时，每条消息都会额外显示时间戳（秒）、函数名、文件名和行号。
*``time`` 选项从 ROS 2 Bouncy 版本开始支持。*

控制台输出着色
^^^^^^^^^^^^^^^^^^^^^^^^^

默认情况下，当输出目标为终端时，会启用颜色。
如果希望强制启用或禁用着色，可以使用 ``RCUTILS_COLORIZED_OUTPUT`` 环境变量。
例如：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export RCUTILS_COLORIZED_OUTPUT=0  # 设置为 1 可强制启用颜色
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: macOS

    .. code-block:: console

      $ export RCUTILS_COLORIZED_OUTPUT=0  # 设置为 1 可强制启用颜色
      $ ros2 run logging_demo logging_demo_main

  .. group-tab:: Windows

    .. code-block:: console

      $ set "RCUTILS_COLORIZED_OUTPUT=0" :: 设置为 1 可强制启用颜色
      $ ros2 run logging_demo logging_demo_main

此时应该能看到 DEBUG、WARN、ERROR 和 FATAL 日志不再着色。

.. note::

   In Linux and MacOS forcing colorized output means that if you redirect the output to a file, the ansi escape color codes will appear on it.
   In windows the colorization method relies on console APIs.
   If it is forced you will get a new warning saying that colorization failed.
   The default behavior already checks if the output is a console or not, so forcing colorization is not recommended.

.. note::

   If you start several nodes via ``ros2 launch``, no node has an active terminal attached to it (unless you set ``emulate_tty=True``).
   This means that to get colorized output for ``ros2 launch``, you need to set ``RCUTILS_COLORIZED_OUTPUT=1`` explicitly.

控制台输出默认流
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在 Foxy 及更新版本中，所有调试级别的输出默认写入 stderr。
可以将 ``RCUTILS_LOGGING_USE_STDOUT`` 环境变量设置为 ``1``，强制将所有输出写入 stdout。
例如：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export RCUTILS_LOGGING_USE_STDOUT=1

  .. group-tab:: macOS

    .. code-block:: console

      $ export RCUTILS_LOGGING_USE_STDOUT=1

  .. group-tab:: Windows

    .. code-block:: console

      $ set "RCUTILS_LOGGING_USE_STDOUT=1"


控制台行缓冲输出
^^^^^^^^^^^^^^^^^^^^^^^^^^^^


默认情况下，所有日志输出均不缓冲。
可以将 ``RCUTILS_LOGGING_BUFFERED_STREAM`` 环境变量设置为 ``1``，强制启用缓冲。
例如：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

      $ export RCUTILS_LOGGING_BUFFERED_STREAM=1

  .. group-tab:: macOS

    .. code-block:: console

      $ export RCUTILS_LOGGING_BUFFERED_STREAM=1

  .. group-tab:: Windows

    .. code-block:: console

      $ set "RCUTILS_LOGGING_BUFFERED_STREAM=1"

然后运行：

.. code-block:: console

    $ ros2 run logging_demo logging_demo_main
