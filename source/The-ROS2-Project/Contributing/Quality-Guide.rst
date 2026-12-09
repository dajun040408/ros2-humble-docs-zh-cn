.. redirect-from::

    Quality-Guide
    Contributing/Quality-Guide

质量指南：确保代码质量
======================

.. contents:: 目录
   :depth: 2
   :local:

本页介绍如何提高 ROS 2 功能包的软件质量，重点关注 :doc:`开发者指南 <Developer-Guide>` 中“质量实践”部分之外的具体领域。

以下章节旨在覆盖 ROS 2 核心功能包、应用功能包和生态系统功能包，以及 C++ 和 Python 核心客户端库。所介绍的解决方案基于设计和实现方面的考虑，旨在改善可靠性、安全性、可维护性、确定性等与非功能性需求相关的质量属性。

将静态代码分析集成到 ament 功能包构建流程
----------------------------------------

**背景：**

* 已经开发了 C++ 生产代码。
* 已经创建了支持 ``ament`` 构建的 ROS 2 功能包。

**问题：**

* 功能包构建流程没有运行库级静态代码分析。
* 库级静态代码分析需要手动执行。
* 在构建新版本功能包之前，存在忘记执行库级静态代码分析的风险。

**解决方案：**

* 利用 ``ament`` 的集成功能，将静态代码分析纳入功能包构建流程。

**实现：**

* 在功能包的 ``CMakeLists.txt`` 文件中加入：

.. code-block:: bash

   ...
   if(BUILD_TESTING)
     find_package(ament_lint_auto REQUIRED)
     ament_lint_auto_find_test_dependencies()
     ...
   endif()
   ...

* 在功能包的 ``package.xml`` 文件中加入 ``ament_lint`` 测试依赖：

.. code-block:: xml

   ...
   <package format="2">
     ...
     <test_depend>ament_lint_auto</test_depend>
     <test_depend>ament_lint_common</test_depend>
     ...
   </package>

**示例：**

* ``rclcpp``：

  * `rclcpp/rclcpp/CMakeLists.txt <https://github.com/ros2/rclcpp/blob/{REPOS_FILE_BRANCH}/rclcpp/CMakeLists.txt>`__
  * `rclcpp/rclcpp/package.xml <https://github.com/ros2/rclcpp/blob/{REPOS_FILE_BRANCH}/rclcpp/package.xml>`__

* ``rclcpp_lifecycle``：

  * `rclcpp/rclcpp_lifecycle/CMakeLists.txt <https://github.com/ros2/rclcpp/blob/{REPOS_FILE_BRANCH}/rclcpp_lifecycle/CMakeLists.txt>`__
  * `rclcpp/rclcpp_lifecycle/package.xml <https://github.com/ros2/rclcpp/blob/{REPOS_FILE_BRANCH}/rclcpp_lifecycle/package.xml>`__

**结果：**

* ``ament`` 支持的静态代码分析工具会作为功能包构建流程的一部分运行。
* ``ament`` 不支持的静态代码分析工具仍需单独执行。

通过代码注解进行静态线程安全分析
--------------------------------

**背景：**

* 正在开发或调试多线程 C++ 生产代码。
* C++ 代码会从多个线程访问数据。

**问题：**

* 数据竞争和死锁可能导致严重缺陷。

**解决方案：**

* 使用 Clang 的静态 `线程安全分析 <https://clang.llvm.org/docs/ThreadSafetyAnalysis.html>`__，通过注解标记多线程代码。

**实现背景：**

要启用线程安全分析，必须为代码添加注解，让编译器了解更多代码语义。这些注解是 Clang 专用属性，例如 ``__attribute__(capability())``。ROS 2 不要求直接使用这些属性，而是提供了预处理器宏；使用其他编译器时，这些宏会被移除。

这些宏位于 `rcpputils/thread_safety_annotations.hpp <https://github.com/ros2/rcpputils/blob/{REPOS_FILE_BRANCH}/include/rcpputils/thread_safety_annotations.hpp>`__。

线程安全分析文档指出：线程安全分析可以与任何线程库配合使用，但需要将线程 API 封装在带有适当注解的类和方法中。

ROS 2 希望开发者能够直接使用 ``std::`` 线程原语进行开发，因此不希望像上述建议那样提供自己的封装类型。

需要了解以下三种 C++ 标准库：

* GNU 标准库 ``libstdc++``：Linux 上的默认标准库，也可以通过编译器选项 ``-stdlib=libstdc++`` 显式指定。
* LLVM 标准库 ``libc++``（也称为 ``libcxx``）：macOS 上的默认标准库，可以通过编译器选项 ``-stdlib=libc++`` 显式指定。
* Windows C++ 标准库：与本用例无关。

``libcxx`` 为其 ``std::mutex`` 和 ``std::lock_guard`` 实现添加了线程安全分析注解。使用 GNU ``libstdc++`` 时则没有这些注解，因此无法直接对未封装的 ``std::`` 类型执行线程安全分析。

**因此，如果要直接对** ``std::`` **类型使用线程安全分析，就必须使用** ``libcxx``。

**实现步骤：**

以下代码迁移建议并非完整清单。编写多线程代码或为现有多线程代码添加注解时，应根据具体用例，尽可能合理地使用各种注解。下面的分步流程是一个很好的起点。

* 启用功能包/target 的分析

  当 C++ 编译器为 Clang 时，启用 ``-Wthread-safety`` 标志。对于基于 CMake 的项目，可以采用以下配置：

  .. code-block:: cmake

     if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
       add_compile_options(-Wthread-safety)   # 对整个功能包启用
       target_compile_options(${MY_TARGET} PUBLIC -Wthread-safety)  # 仅对单个库或可执行程序启用
     endif()

* 为代码添加注解

  * 步骤 1：为数据成员添加注解

    * 找出所有使用 ``std::mutex`` 保护成员数据的位置。
    * 为受互斥锁保护的数据添加 ``RCPPUTILS_TSA_GUARDED_BY(mutex_name)`` 注解。

    .. code-block:: cpp

      class Foo {
      public:
        void incr(int amount) {
          std::lock_guard<std::mutex> lock(mutex_);
          bar += amount;
        }

        void get() const {
          return bar;
        }

      private:
        mutable std::mutex mutex_;
        int bar RCPPUTILS_TSA_GUARDED_BY(mutex_) = 0;
      };

  * 步骤 2：修复警告

    * 在上面的示例中，``Foo::get`` 会产生编译器警告。要修复该问题，应在返回 ``bar`` 之前加锁。

    .. code-block:: cpp

      void get() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return bar;
      }

  * 步骤 3：（可选，但推荐）将现有代码重构为私有互斥锁模式

    多线程 C++ 代码的一种推荐模式是：始终将 ``mutex`` 保留为数据结构的 ``private:`` 成员。
    这样，数据安全责任就由包含该数据的结构自身承担，而不是转嫁给结构的使用者，同时也能缩小受影响代码的范围。

    将锁设为私有成员可能需要重新考虑数据接口。这是一个很好的改进机会，可以考虑以下做法：

    * 如果某项分析需要复杂的加锁逻辑，例如统计受互斥锁保护的 map 结构中符合筛选条件的成员数量，可以提供专用接口，而不是直接将底层结构返回给使用者。
    * 当数据量较小时，可以考虑通过复制数据来避免阻塞。这样其他线程就能继续访问共享数据，从而可能改善整体性能。

  * 步骤 4：（可选）启用负能力分析

    `负能力分析 <https://clang.llvm.org/docs/ThreadSafetyAnalysis.html#negative-capabilities>`_ 可以指定“调用此函数时不得持有该锁”。它能够发现其他注解无法发现的潜在死锁情况。

    * 在启用 ``-Wthread-safety`` 的位置，额外添加 ``-Wthread-safety-negative`` 标志。
    * 对获取锁的函数，使用 ``RCPPUTILS_TSA_REQUIRES(!mutex)`` 模式。

* 如何运行分析

  * ROS CI 构建集群每晚都会使用 ``libcxx`` 运行一个作业。如果线程安全分析产生警告，该作业会被标记为“不稳定”（Unstable），从而暴露 ROS 2 核心软件栈中的问题。
  * 在本地运行时，可以选择以下任意一种等效方式：

    * 使用 colcon 的 `clang-libcxx mixin <https://github.com/colcon/colcon-mixin-repository/blob/master/clang-libcxx.mixin>`__（有关 mixin 配置方法，请参阅其 `文档 <https://github.com/colcon/colcon-mixin-repository/blob/master/README.md>`__）：

      .. code-block:: console

         $ colcon build --mixin clang-libcxx

    * 向 CMake 传递编译器配置：

      .. code-block:: console

         $ colcon build --cmake-args -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_FLAGS='-stdlib=libc++ -D_LIBCPP_ENABLE_THREAD_SAFETY_ANNOTATIONS' -DFORCE_BUILD_VENDOR_PKG=ON --no-warn-unused-cli

    * 覆盖系统编译器：

      .. code-block:: console

         $ CC=clang CXX=clang++ colcon build --cmake-args -DCMAKE_CXX_FLAGS='-stdlib=libc++ -D_LIBCPP_ENABLE_THREAD_SAFETY_ANNOTATIONS' -DFORCE_BUILD_VENDOR_PKG=ON --no-warn-unused-cli

**结果：**

* 使用 Clang 和 ``libcxx`` 时，潜在死锁和数据竞争会在编译阶段暴露出来。

动态分析（数据竞争与死锁）
--------------------------

**背景：**

* 正在开发或调试多线程 C++ 生产代码。
* 使用 pthreads 或 C++11 线程；如果使用 ThreadSanitizer，还需要使用 LLVM ``libc++``。
* 不使用 Libc/libstdc++ 静态链接（ThreadSanitizer 的要求）。
* 不构建非位置无关可执行程序（ThreadSanitizer 的要求）。

**问题：**

* 数据竞争和死锁可能导致严重缺陷。
* 静态分析无法检测所有数据竞争和死锁，这是静态分析本身的局限性。
* 在开发调试和测试期间，不能让数据竞争和死锁漏检。原因是通常无法覆盖生产代码中所有可能的控制路径。

**解决方案：**

* 使用专门查找数据竞争和死锁的动态分析工具，本指南使用 Clang ThreadSanitizer。

**实现：**

* 使用 Clang 编译并链接生产代码，同时添加 ``-fsanitize=thread`` 选项。该选项会对生产代码插桩。
* 如果分析期间需要执行不同的生产代码，可以考虑使用条件编译，例如 `ThreadSanitizer 的 _has_feature(thread_sanitizer) <https://clang.llvm.org/docs/ThreadSanitizer.html#has-feature-thread-sanitizer>`__。
* 如果某些代码不应被插桩，可以使用 `ThreadSanitizer 的 _/*attribute*/_((no_sanitize("thread"))) <https://clang.llvm.org/docs/ThreadSanitizer.html#attribute-no-sanitize-thread>`__。
* 如果某些文件不应被插桩，可以使用文件级或函数级排除机制：`ThreadSanitizer 忽略列表 <https://clang.llvm.org/docs/ThreadSanitizer.html#ignorelist>`__，更具体地说，可以使用 `ThreadSanitizer Sanitizer Special Case List <https://clang.llvm.org/docs/SanitizerSpecialCaseList.html>`__，或者使用 `ThreadSanitizer 的 no_sanitize("thread") <https://clang.llvm.org/docs/ThreadSanitizer.html#ignorelist>`__，并传入 ``--fsanitize-blacklist`` 选项。

**结果：**

* 在部署之前，能够提高发现生产代码中数据竞争和死锁的概率。
* 分析结果可能不完全可靠，因为 ThreadSanitizer 仍处于 Beta 阶段。
* 对生产代码插桩会带来额外开销（例如需要维护插桩版和未插桩版生产代码的不同分支等）。
* 插桩后的代码会为每个线程使用更多内存（ThreadSanitizer 的情况）。
* 插桩后的代码会映射大量虚拟地址空间（ThreadSanitizer 的情况）。