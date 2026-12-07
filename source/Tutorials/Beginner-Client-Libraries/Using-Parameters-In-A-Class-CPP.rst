.. redirect-from::

    Tutorials/Using-Parameters-In-A-Class-CPP

.. _CppParamNode:

在类中使用参数（C++）
=====================

**目标：** 使用 C++ 创建并运行包含 ROS 参数的类。

**教程级别：** 初级

**预计时间：** 20 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

创建自己的 :doc:`节点 <../Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes>` 时，有时需要添加可以从启动文件设置的参数。本教程介绍如何在 C++ 类中创建参数，以及如何在启动文件中设置参数。

前置条件
--------

此前的教程已经介绍了如何 :doc:`创建工作空间 <./Creating-A-Workspace/Creating-A-Workspace>`、:doc:`创建功能包 <./Creating-Your-First-ROS2-Package>`，以及 :doc:`参数 <../Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters>` 的作用。

任务
----

1. 创建功能包
^^^^^^^^^^^^^

打开一个新终端并 :doc:`加载 ROS 2 环境 <../Beginner-CLI-Tools/Configuring-ROS2-Environment>`，确保可以使用 ``ros2`` 命令。

按照 :ref:`创建工作空间的说明 <new-directory>` 创建名为 ``ros2_ws`` 的新工作空间。请注意，功能包应创建在工作空间的 ``src`` 目录中，而不是工作空间根目录。

进入 ``ros2_ws/src`` 并创建新功能包：

.. code-block:: console

   $ ros2 pkg create --build-type ament_cmake --license Apache-2.0 cpp_parameters --dependencies rclcpp

终端会输出信息，确认 ``cpp_parameters`` 功能包及其所需文件和目录已经创建。``--dependencies`` 参数会自动将所需依赖行添加到 ``package.xml`` 和 ``CMakeLists.txt``。

1.1 更新 package.xml
~~~~~~~~~~~~~~~~~~~~~~

由于创建功能包时使用了 ``--dependencies`` 选项，因此无需手动向 ``package.xml`` 或 ``CMakeLists.txt`` 添加依赖项。

不过，仍需在 ``package.xml`` 中填写功能包描述、维护者邮箱和姓名，以及许可证信息：

.. code-block:: xml

   <description>C++ parameter tutorial</description>
   <maintainer email="you@email.com">Your Name</maintainer>
   <license>Apache License 2.0</license>

2. 编写 C++ 节点
^^^^^^^^^^^^^^^^

在 ros2_ws/src/cpp_parameters/src 目录中创建 cpp_parameters_node.cpp：

.. code-block:: cpp

    #include <chrono>
    #include <functional>
    #include <string>
    #include <vector>
    #include <rclcpp/rclcpp.hpp>

    using namespace std::chrono_literals;

    class MinimalParam : public rclcpp::Node
    {
    public:
      MinimalParam()
      : Node("minimal_param_node")
      {
        this->declare_parameter("my_parameter", "world");
        timer_ = this->create_wall_timer(
          1000ms, std::bind(&MinimalParam::timer_callback, this));
      }

      void timer_callback()
      {
        std::string my_param = this->get_parameter("my_parameter").as_string();
        RCLCPP_INFO(this->get_logger(), "Hello %s!", my_param.c_str());

        std::vector<rclcpp::Parameter> all_new_parameters{
          rclcpp::Parameter("my_parameter", "world")};
        this->set_parameters(all_new_parameters);
      }

    private:
      rclcpp::TimerBase::SharedPtr timer_;
    };

    int main(int argc, char ** argv)
    {
      rclcpp::init(argc, argv);
      rclcpp::spin(std::make_shared<MinimalParam>());
      rclcpp::shutdown();
      return 0;
    }

2.1 理解代码
~~~~~~~~~~~~

文件开头的 ``#include`` 语句是该功能包的依赖项。

接下来创建 ``MinimalParam`` 类和构造函数。构造函数中的第一行声明名为 ``my_parameter``、默认值为 ``world`` 的参数。参数类型根据默认值推断，因此这里的参数类型为字符串。

随后将 ``timer_`` 初始化为 1000 毫秒的周期定时器，使 ``timer_callback`` 每秒执行一次。

.. code-block:: cpp

   class MinimalParam : public rclcpp::Node
   {
   public:
     MinimalParam()
     : Node("minimal_param_node")
     {
       this->declare_parameter("my_parameter", "world");

       timer_ = this->create_wall_timer(
         1000ms, std::bind(&MinimalParam::timer_callback, this));
     }

``timer_callback`` 的第一行从节点中读取 ``my_parameter``，并将其保存到 ``my_param``。接下来使用 ``RCLCPP_INFO`` 输出日志。最后，``set_parameters`` 将 ``my_parameter`` 恢复为默认字符串 ``world``。如果用户从外部修改了该参数，节点会在下一次定时器回调时将其恢复。

.. code-block:: cpp

   void timer_callback()
   {
     std::string my_param = this->get_parameter("my_parameter").as_string();

     RCLCPP_INFO(this->get_logger(), "Hello %s!", my_param.c_str());

     std::vector<rclcpp::Parameter> all_new_parameters{
       rclcpp::Parameter("my_parameter", "world")};
     this->set_parameters(all_new_parameters);
   }

最后声明定时器成员变量：

.. code-block:: cpp

   private:
     rclcpp::TimerBase::SharedPtr timer_;

``MinimalParam`` 类之后是 ``main`` 函数。在这里初始化 ROS 2，构造 ``MinimalParam`` 类的实例，并通过 ``rclcpp::spin`` 开始处理节点数据。

.. code-block:: cpp

   int main(int argc, char ** argv)
   {
     rclcpp::init(argc, argv);
     rclcpp::spin(std::make_shared<MinimalParam>());
     rclcpp::shutdown();
     return 0;
   }


2.1.1（可选）添加 ParameterDescriptor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

也可以为参数设置描述符（ParameterDescriptor），以提供文本说明和约束，例如将参数设为只读或指定取值范围。

在使用描述符的节点中，包含相应头文件，并创建描述符对象：

.. code-block:: cpp

   #include "rcl_interfaces/msg/parameter_descriptor.hpp"

   auto param_desc = rcl_interfaces::msg::ParameterDescriptor{};
   param_desc.description = "This parameter is mine!";
   this->declare_parameter("my_parameter", "world", param_desc);

由于使用了 ``rcl_interfaces``，还需要在 ``package.xml`` 中添加依赖：

.. code-block:: xml

   <depend>rclcpp</depend>
   <depend>rcl_interfaces</depend>

然后重新构建功能包。运行节点后，可以使用以下命令查看参数类型和描述：

.. code-block:: console

   $ ros2 param describe /minimal_param_node my_parameter

2.2 添加可执行程序
~~~~~~~~~~~~~~~~~~

在 CMakeLists.txt 中查找 rclcpp 的位置添加：

.. code-block:: cmake

    add_executable(minimal_param_node src/cpp_parameters_node.cpp)
    ament_target_dependencies(minimal_param_node rclcpp rcl_interfaces)

    install(TARGETS minimal_param_node DESTINATION lib/cpp_parameters)

3. 构建并运行
^^^^^^^^^^^^^

建议在工作空间根目录（``ros2_ws``）运行 ``rosdep``，在构建前检查是否缺少依赖。

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ rosdep install -i --from-path src --rosdistro {DISTRO} -y

   .. group-tab:: macOS

      ``rosdep`` 仅在 Linux 上运行，可以跳过此步骤。

   .. group-tab:: Windows

      ``rosdep`` 仅在 Linux 上运行，可以跳过此步骤。

返回工作空间根目录 ``ros2_ws``，构建新功能包：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ colcon build --packages-select cpp_parameters

   .. group-tab:: macOS

      .. code-block:: console

         $ colcon build --packages-select cpp_parameters

   .. group-tab:: Windows

      .. code-block:: console

         $ colcon build --merge-install --packages-select cpp_parameters

打开新终端，进入 ``ros2_ws`` 并加载环境设置文件：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ source install/setup.bash

   .. group-tab:: macOS

      .. code-block:: console

         $ . install/setup.bash

   .. group-tab:: Windows

      .. code-block:: console

         $ call install/setup.bat

现在运行节点：

.. code-block:: console

   $ ros2 run cpp_parameters minimal_param_node

终端应每秒输出一次 ``Hello world!``：

.. code-block:: console

   [INFO] [minimal_param_node]: Hello world!

3.1 通过命令行修改参数
~~~~~~~~~~~~~~~~~~~~~~

节点运行时，在另一个终端 source 工作空间并查看参数：

.. code-block:: console

    $ ros2 param list

修改参数：

.. code-block:: console

    $ ros2 param set /minimal_param_node my_parameter earth

如果看到 Set parameter successful，就说明修改成功。另一个终端会输出 Hello earth!。由于节点随后会将参数恢复为 world，因此之后又会输出 Hello world!。

3.2 通过启动文件修改参数
~~~~~~~~~~~~~~~~~~~~~~~~

在 ``ros2_ws/src/cpp_parameters/`` 目录中创建 ``launch`` 目录，并在其中创建 ``cpp_parameters_launch.py``：

.. literalinclude:: launch/cpp_parameters_launch.py
   :language: python

启动文件会在启动 ``minimal_param_node`` 时，将参数 ``my_parameter`` 设置为 ``earth``，并通过 ``output="screen"`` 和 ``emulate_tty=True`` 确保节点输出显示在当前终端。

打开 ``CMakeLists.txt``，在之前添加的配置下面加入 launch 目录的安装规则：

.. code-block:: cmake

   install(
     DIRECTORY launch
     DESTINATION share/${PROJECT_NAME}
   )

重新构建功能包：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ colcon build --packages-select cpp_parameters

   .. group-tab:: macOS

      .. code-block:: console

         $ colcon build --packages-select cpp_parameters

   .. group-tab:: Windows

      .. code-block:: console

         $ colcon build --merge-install --packages-select cpp_parameters

打开新终端并加载环境设置文件：

.. tabs::

   .. group-tab:: Linux

      .. code-block:: console

         $ source install/setup.bash

   .. group-tab:: macOS

      .. code-block:: console

         $ . install/setup.bash

   .. group-tab:: Windows

      .. code-block:: console

         $ call install/setup.bat

运行启动文件：

.. code-block:: console

   $ ros2 launch cpp_parameters cpp_parameters_launch.py

第一次输出应为 Hello earth!，之后由于节点将参数恢复为默认值，会继续输出 Hello world!。

总结
----

你创建了一个包含自定义参数的节点，并学习了如何通过启动文件或命令行设置参数。你还为功能包添加了依赖项、可执行程序和启动文件配置，以便构建并运行该节点。

下一步
------

现在你已经创建了一些自己的功能包和 ROS 2 系统。接下来的 :doc:`使用 ros2doctor 检查系统问题 <./Getting-Started-With-Ros2doctor>` 教程将介绍如何在遇到问题时检查环境和系统。
