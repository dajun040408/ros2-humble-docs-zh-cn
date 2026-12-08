.. redirect-from::

  Guides/Ament-CMake-Documentation
  Tutorials/Ament-CMake-Documentation

ament_cmake 用户文档
====================

``ament_cmake`` 是 ROS 2 中基于 CMake 的功能包所使用的构建系统，尤其适用于大多数 C/C++ 项目。它由一组增强 CMake 并为功能包作者提供便利功能的脚本组成。使用 ``ament_cmake`` 前，建议先了解 `CMake 基础知识 <https://cmake.org/cmake/help/v3.8/>`__。官方教程参见 `此处 <https://cmake.org/cmake/help/latest/guide/tutorial/index.html>`__。

.. contents:: 目录
   :depth: 2
   :local:

基础知识
--------

可以通过命令行 ``ros2 pkg create <package_name>`` 生成基本 CMake 项目。构建信息主要保存在同一目录中的 ``package.xml`` 和 ``CMakeLists.txt`` 两个文件中。``package.xml`` 必须包含所有依赖项和必要元数据，使 colcon 能够确定功能包构建顺序、在 CI 中安装依赖项，并为 Bloom 发布提供信息。``CMakeLists.txt`` 则包含构建和打包可执行程序及库的命令，也是本文档的重点。

基本项目结构
^^^^^^^^^^^^

ament 功能包的 ``CMakeLists.txt`` 基本结构如下：

.. code-block:: cmake

    cmake_minimum_required(VERSION 3.8)
    project(my_project)

    ament_package()

``project`` 的参数是功能包名称，必须与 ``package.xml`` 中的名称完全一致。

每个功能包必须且只能调用一次 ``ament_package()``。该调用会安装 ``package.xml``，在 ament 索引中注册功能包，并安装供其他功能包通过 ``find_package`` 查找的 CMake 配置文件（以及可能存在的 target 文件）。由于 ``ament_package()`` 会收集 ``CMakeLists.txt`` 中的大量信息，因此它应当是文件中的最后一个调用。

``ament_package()`` 可以接收以下额外参数：

* ``CONFIG_EXTRAS``：指定一组供下游功能包使用的 CMake 文件（``.cmake`` 文件或通过 ``configure_file()`` 展开的 ``.cmake.in`` 模板）。有关使用场景，请参阅 :ref:`添加资源 <ament-cmake-doc_adding-resources>`。模板文件的用法参见 `CMake 官方文档 <https://cmake.org/cmake/help/v3.8/command/configure_file.html>`__。
* ``CONFIG_EXTRAS_POST``：与 ``CONFIG_EXTRAS`` 类似，但文件添加顺序不同。``CONFIG_EXTRAS`` 文件会在 ``ament_export_*`` 调用生成的文件之前包含，而 ``CONFIG_EXTRAS_POST`` 文件会在这些文件之后包含。

也可以通过变量 ``${PROJECT_NAME}_CONFIG_EXTRAS`` 和 ``${PROJECT_NAME}_CONFIG_EXTRAS_POST`` 实现相同效果。文件的总包含顺序为：

#. 通过 ``CONFIG_EXTRAS`` 添加的文件。
#. 追加到 ``${PROJECT_NAME}_CONFIG_EXTRAS`` 的文件。
#. 追加到 ``${PROJECT_NAME}_CONFIG_EXTRAS_POST`` 的文件。
#. 通过 ``CONFIG_EXTRAS_POST`` 添加的文件。

编译器和链接器选项
^^^^^^^^^^^^^^^^^^

ROS 2 面向符合 C++17 和 C99 标准的编译器。未来可能采用更新的标准，具体请参阅 `REP 2000 <https://reps.openrobotics.org/rep-2000/>`__。通常需要设置对应的 CMake 标准：

.. code-block:: cmake

    if(NOT CMAKE_C_STANDARD)
      set(CMAKE_C_STANDARD 99)
    endif()
    if(NOT CMAKE_CXX_STANDARD)
      set(CMAKE_CXX_STANDARD 17)
    endif()

为了保持代码质量，应启用编译器警告，并修复这些警告指出的可疑代码。建议至少使用以下警告级别：

* Visual Studio：默认 ``W1`` 警告级别。
* GCC 和 Clang：强烈建议使用 ``-Wall -Wextra -Wpedantic``，并建议启用 ``-Wshadow``。

目前建议使用 ``add_compile_options`` 为所有 target 添加这些选项，避免为每个可执行程序、库和测试分别设置编译选项，导致配置冗余：

.. code-block:: cmake

    if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
      add_compile_options(-Wall -Wextra -Wpedantic)
    endif()

查找依赖项
^^^^^^^^^^

大多数 ``ament_cmake`` 项目都依赖其他功能包。在 CMake 中通过 ``find_package`` 查找依赖。例如，若功能包依赖 ``rclcpp``，则 ``CMakeLists.txt`` 应包含：

.. code-block:: cmake

    find_package(rclcpp REQUIRED)

.. note::

    通常不应对某个并非直接需要、而只是被其他直接依赖间接依赖的库调用 ``find_package``。如果确实遇到这种情况，请向对应功能包提交缺陷报告。

添加构建目标
^^^^^^^^^^^^

在 CMake 术语中，``target`` 是项目将创建的构建产物，可以是库或可执行程序。一个项目可以创建零个或多个库和可执行程序。

.. tabs::

    .. group-tab:: 库

        使用 ``add_library`` 创建库，参数包括 target 名称和用于编译生成库的源文件。对于 C/C++ 项目，头文件通常与实现文件分离，因此一般不需要将头文件作为 ``add_library`` 的参数。

        建议遵循以下实践：

        * 将需要提供给库使用者、因此必须安装的头文件放入 ``include`` 目录下以功能包命名的子目录；其他文件（``.c``/``.cpp`` 以及不需要导出的头文件）放在 ``src`` 目录中。
        * 在 ``add_library`` 调用中只显式列出 ``.c``/``.cpp`` 文件。
        * 通过以下方式为 ``my_library`` 设置头文件搜索路径：

        .. code-block:: cmake

            target_include_directories(my_library
              PUBLIC
                "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
                "$<INSTALL_INTERFACE:include/${PROJECT_NAME}>")

        这会在构建时将 ``${CMAKE_CURRENT_SOURCE_DIR}/include`` 加入公共接口；安装后则使用安装目录下的 include 文件夹（相对于 ``${CMAKE_INSTALL_DIR}``）。

        ``ros2 pkg create`` 创建的功能包目录结构遵循这些规则。

        .. note::

            Windows 是 ROS 2 官方支持的平台。为了让功能包具有最大的适用范围，也应确保其能够在 Windows 上构建。
            Windows 库格式要求显式控制符号可见性：所有需要被库使用者访问的符号都必须由库显式导出（符号也需要被隐式导入）。

            GCC 和 Clang 通常不会自动执行这一操作，因此建议采用 `GCC Wiki 中的可见性控制方案 <https://gcc.gnu.org/wiki/Visibility>`__。对于名为 ``my_library`` 的功能包：

            #. 将链接中的实现复制到名为 ``visibility_control.hpp`` 的头文件中。
            #. 将其中的 ``DLL`` 替换为 ``MY_LIBRARY``（示例参见 `rviz_rendering 的 visibility_control.hpp <https://github.com/ros2/rviz/blob/ros2/rviz_rendering/include/rviz_rendering/visibility_control.hpp>`__）。
            #. 对所有需要导出的符号（例如类或函数）使用 ``MY_LIBRARY_PUBLIC`` 宏。
            #. 在项目的 ``CMakeLists.txt`` 中添加：

            .. code-block:: cmake

                target_compile_definitions(my_library PRIVATE "MY_LIBRARY_BUILDING_LIBRARY")

            更多详情请参阅 Windows Tips and Tricks 文档中的 :ref:`Windows 符号可见性 <Windows_Symbol_Visibility>`。

    .. group-tab:: 可执行程序

        使用 ``add_executable`` 创建可执行程序，参数包括 target 名称和用于编译生成可执行程序的源文件。可执行程序可能还需要通过 ``target_link_libraries`` 链接本功能包创建的库。

        由于可执行程序通常不会作为库供其他功能包使用，因此不需要将头文件放入 ``include`` 目录。

如果一个功能包同时包含库和可执行程序，请结合上述两部分建议进行组织。

链接依赖项
^^^^^^^^^^

将 target 与依赖项链接有两种方式。

第一种也是推荐的方式是使用 ament 宏 ``ament_target_dependencies``。例如，要将 ``my_library`` 链接到线性代数库 Eigen3：

.. code-block:: cmake

    find_package(Eigen3 REQUIRED)
    ament_target_dependencies(my_library PUBLIC Eigen3)

该宏会处理必要的头文件、库及其依赖项，使项目能够正确找到它们。

第二种方式是使用 ``target_link_libraries``。

现代 CMake 倾向于只使用 target，并通过导出和链接 target 管理依赖。CMake target 可以像 C++ 名称一样使用命名空间。若依赖项提供了带命名空间的 target，应优先使用。例如，``Eigen3`` 定义了 ``Eigen3::Eigen`` target，因此可以写成：

.. code-block:: cmake

    target_link_libraries(my_library PUBLIC Eigen3::Eigen)

这同样会包含必要的头文件、库及其依赖项。注意，必须先通过 ``find_package`` 查找到该依赖项。

安装
^^^^

.. tabs::

    .. group-tab:: 库

        构建可复用库时，需要导出一些信息，方便下游功能包使用。

        首先，安装需要提供给使用者的头文件。include 目录采用特定布局，以支持 colcon overlay。更多信息请参阅 `colcon 关于覆盖功能包头文件安装位置的说明 <https://colcon.readthedocs.io/en/released/user/overriding-packages.html#install-headers-to-a-unique-include-directory>`__。

        .. code-block:: cmake

            install(
              DIRECTORY include/
              DESTINATION include/${PROJECT_NAME}
            )

        接下来安装 target 并创建导出 target（``export_${PROJECT_NAME}``），供其他代码查找本功能包。一个 ``install`` 调用可以安装项目中的所有库：

        .. code-block:: cmake

            install(
              TARGETS my_library
              EXPORT export_${PROJECT_NAME}
              LIBRARY DESTINATION lib
              ARCHIVE DESTINATION lib
              RUNTIME DESTINATION bin
            )

            ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
            ament_export_dependencies(some_dependency)

        上述代码的作用如下：

        * ``ament_export_targets`` 宏导出供 CMake 使用的 targets。这样库的使用者才能通过 ``target_link_libraries(client PRIVATE my_library::my_library)`` 语法链接该库。如果导出集合中包含库，应向 ``ament_export_targets`` 添加 ``HAS_LIBRARY_TARGET`` 选项，该选项会将可能存在的库加入环境变量。
        * ``ament_export_dependencies`` 导出下游功能包所需的依赖项。这样库的使用者就不必再次为这些依赖调用 ``find_package``。

        .. warning::

            在 CMake 子目录中调用 ``ament_export_targets``、``ament_export_dependencies`` 或其他 ament 命令不会按预期工作。这是因为 CMake 子目录无法在调用 ``ament_package`` 的父作用域中设置必要变量。

        .. note::

            Windows DLL 被视为运行时产物，并安装到 ``RUNTIME DESTINATION`` 目录。因此，即使在基于 Unix 的系统上开发库，也建议保留 ``RUNTIME`` 安装规则。

        * ``install`` 调用中的 ``EXPORT`` 声明需要特别注意：它会安装 ``my_library`` target 对应的 CMake 文件。其名称必须与 ``ament_export_targets`` 的参数完全一致。为了能够通过 ``ament_target_dependencies`` 使用，导出集合的名称不应与库名称完全相同，而应添加 ``export_`` 等前缀（如上例所示）。
        * 所有安装路径均相对于 ``CMAKE_INSTALL_PREFIX``，该变量已由 colcon/ament 正确设置。

        对于基于 target 的安装，以下两个函数也可用，但通常没有必要：

        .. code-block:: cmake

            ament_export_include_directories("include/${PROJECT_NAME}")
            ament_export_libraries(my_library)

        第一个宏标记导出的 include 目录；第二个宏标记已安装库的位置（在调用 ``ament_export_targets`` 时使用 ``HAS_LIBRARY_TARGET`` 已能完成此操作）。只有当下游项目无法或不希望使用基于 CMake target 的依赖管理时，才应使用它们。

        某些宏还支持非 target 导出的其他参数类型。由于现代 CMake 推荐使用 targets，因此本文不再介绍这些用法。相关选项的文档可在源码中查阅。

    .. group-tab:: 可执行程序

        安装可执行程序时，必须严格遵循以下配置，ROS 工具链才能找到它：

        .. code-block:: cmake

            install(TARGETS my_exe
                DESTINATION lib/${PROJECT_NAME})

如果一个功能包同时包含库和可执行程序，请结合上述两部分建议进行组织。

代码检查与测试
--------------

为了将测试与 colcon 的库构建过程分离，应将所有代码检查器和测试调用放在条件语句中：

.. code-block:: cmake

    if(BUILD_TESTING)
      find_package(ament_cmake_gtest REQUIRED)
      ament_add_gtest(<tests>)
    endif()

代码检查
^^^^^^^^

建议使用 `ament_lint_auto <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_lint_auto/doc/index.rst#ament_lint_auto>`__ 提供的组合调用：

.. code-block:: cmake

    find_package(ament_lint_auto REQUIRED)
    ament_lint_auto_find_test_dependencies()

这会运行 ``package.xml`` 中声明的代码检查器。建议使用 ``ament_lint_common`` 软件包定义的检查器集合。该集合包含的各个检查器及其功能参见 `ament_lint_common 文档 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_lint_common/doc/index.rst>`__。

也可以单独添加 ament 提供的检查器，而不使用 ``ament_lint_auto``。具体示例参见 `ament_cmake_lint_cmake 文档 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_cmake_lint_cmake/doc/index.rst>`__。

测试
^^^^

ament 提供了简化 GTest 配置的 CMake 宏。调用以下命令添加 GTest：

.. code-block:: cmake

    find_package(ament_cmake_gtest)
    ament_add_gtest(some_test <test_sources>)

添加后，它就是一个常规 target，可以链接到其他库（例如项目自身的库）。这些宏还支持以下参数：

* ``APPEND_ENV``：追加环境变量。例如，可以通过以下方式向 ament prefix path 追加路径：

.. code-block:: cmake

    find_package(ament_cmake_gtest REQUIRED)
    ament_add_gtest(some_test <test_sources>
      APPEND_ENV PATH=some/additional/path/for/testing/resources)

* ``APPEND_LIBRARY_DIRS``：追加库搜索目录，使链接器能够在运行时找到库。可以通过设置 Windows 的 ``PATH`` 或 Linux 的 ``LD_LIBRARY_PATH`` 等环境变量实现，但这会使调用具有平台差异。
* ``ENV``：设置环境变量，语法与 ``APPEND_ENV`` 相同。
* ``TIMEOUT``：设置测试超时时间，单位为秒。GTest 默认超时为 60 秒。例如：

.. code-block:: cmake

    ament_add_gtest(some_test <test_sources> TIMEOUT 120)

* ``SKIP_TEST``：跳过该测试（在控制台输出中会显示为“passed”）。
* ``SKIP_LINKING_MAIN_LIBRARIES``：不链接 GTest。
* ``WORKING_DIRECTORY``：设置测试的工作目录。

如果未设置，默认工作目录为 ``CMAKE_CURRENT_BINARY_DIR``，详见 `CMake 文档 <https://cmake.org/cmake/help/latest/variable/CMAKE_CURRENT_BINARY_DIR.html>`__。

此外，还有一个用于配置同时包含 GTest 和 GMock 的 CMake 宏：

.. code-block:: cmake

    find_package(ament_cmake_gmock REQUIRED)
    ament_add_gmock(some_test <test_sources>)

它支持与 ``ament_add_gtest`` 相同的附加参数。

扩展 ament
----------

可以向 ``ament_cmake`` 注册额外的宏或函数，并通过多种方式扩展它。

向 ament 添加函数/宏
^^^^^^^^^^^^^^^^^^^^^

扩展 ament 通常意味着希望其他功能包也能使用某些函数。向客户端功能包提供宏的最佳方式是将其注册到 ament。

可以通过追加 ``${PROJECT_NAME}_CONFIG_EXTRAS`` 变量实现，``ament_package()`` 会使用该变量：

.. code-block:: cmake

    list(APPEND ${PROJECT_NAME}_CONFIG_EXTRAS
      path/to/file.cmake
      other/pathto/file.cmake
    )

也可以直接将文件添加到 ``ament_package()`` 调用中：

.. code-block:: cmake

    ament_package(CONFIG_EXTRAS
      path/to/file.cmake
      other/pathto/file.cmake
    )

添加到扩展点
^^^^^^^^^^^^

除了提供可供其他功能包使用的简单函数文件，还可以向 ament 添加扩展。扩展是由定义扩展点的函数执行的脚本。ament 扩展最常见的用例之一是注册 rosidl 消息生成器：编写生成器时，通常希望在不修改消息/服务定义功能包代码的情况下，也能使用自己的生成器生成所有消息和服务。通过将生成器注册为 ``rosidl_generate_interfaces`` 的扩展即可实现。

例如：

.. code-block:: cmake

    ament_register_extension(
      "rosidl_generate_interfaces"
      "rosidl_generator_cpp"
      "rosidl_generator_cpp_generate_interfaces.cmake")

该调用将 ``rosidl_generator_cpp`` 功能包中的 ``rosidl_generator_cpp_generate_interfaces.cmake`` 注册到 ``rosidl_generate_interfaces`` 扩展点。当扩展点执行时，就会触发该脚本。也就是说，每次执行 ``rosidl_generate_interfaces`` 函数时，都会调用该生成器。

除 ``rosidl_generate_interfaces`` 外，生成器最重要的扩展点是 ``ament_package``，它会在调用 ``ament_package()`` 时执行相应脚本。注册资源时会用到该扩展点（见下文）。

``ament_register_extension`` 是一个恰好接收三个参数的函数：

* ``extension_point``：扩展点名称，通常是 ``ament_package`` 或 ``rosidl_generate_interfaces``。
* ``package_name``：包含该 CMake 文件的功能包名称，也就是存放该文件的项目名称。
* ``cmake_filename``：扩展点运行时要执行的 CMake 文件。

.. note::

    也可以像 ``ament_package`` 和 ``rosidl_generate_interfaces`` 一样定义自定义扩展点，但通常很少有必要这样做。

添加扩展点
^^^^^^^^^^

极少数情况下，可能需要为 ament 定义新的扩展点。

可以在宏中注册扩展点，使对应宏被调用时执行所有扩展。步骤如下：

#. 定义并记录扩展点名称（例如 ``my_extension_point``），该名称将在使用扩展点时传递给 ``ament_register_extension`` 宏。
#. 在需要执行扩展的宏/函数中调用：

.. code-block:: cmake

    ament_execute_extensions(my_extension_point)

ament 扩展通过定义一个变量来实现，该变量包含扩展点名称，并保存需要执行的宏。调用 ``ament_execute_extensions`` 时，变量中定义的脚本会依次执行。

添加资源
--------

在开发插件或允许加载插件的功能包时，经常需要从另一个 ROS 功能包（例如插件）向某个功能包添加资源。pluginlib 使用的工具插件就是一个例子。

这可以通过 ament 索引（也称为“资源索引”）实现。

ament 索引说明
^^^^^^^^^^^^^^

有关其设计和目标的详细信息，请参阅 `ament_cmake 资源索引文档 <https://github.com/ament/ament_cmake/blob/{REPOS_FILE_BRANCH}/ament_cmake_core/doc/resource_index.md>`__。

ament 索引位于 `安装空间 <https://colcon.readthedocs.io/en/released/user/what-is-a-workspace.html#install-artifacts>`__ 中的一个目录。该目录包含以不同资源类型命名的浅层子目录。在每个子目录中，提供该资源的功能包都会通过一个以功能包名称命名的“标记文件”（marker file）登记。标记文件可以包含获取资源所需的任意内容，例如资源安装目录的相对路径，也可以为空。

例如，为 RViz 提供显示插件时，假设项目名称为 ``my_rviz_displays``，pluginlib 将读取该项目提供的插件。你需要提供 ``plugin_description.xml`` 文件，并安装该文件供 pluginlib 加载插件。可以通过以下方式将其注册为资源：

.. code-block:: cmake

    pluginlib_export_plugin_description_file(rviz_common plugins_description.xml)

运行 ``colcon build`` 时，该操作会将名为 ``my_rviz_displays`` 的文件安装到资源索引中的 ``rviz_common__pluginlib__plugin`` 子目录。``rviz_common`` 中的 pluginlib 工厂会查找所有名为 ``rviz_common__pluginlib__plugin`` 的目录，并收集导出插件的功能包信息。pluginlib 工厂的标记文件包含相对于安装目录的 ``plugins_description.xml`` 路径（标记文件名则是库名称）。pluginlib 据此加载库，并从 ``plugin_description.xml`` 中获取需要加载的插件。

再举一个例子：允许你自己的 RViz 插件使用自定义网格模型。网格模型会在启动时加载，因此插件所有者无需自行处理，但这意味着 RViz 必须知道这些网格模型的位置。为此，RViz 提供了以下函数：

.. code-block:: cmake

    register_rviz_ogre_media_exports(DIRECTORIES <my_dirs>)

该函数会将目录注册为 ament 索引中的 ``ogre_media`` 资源。简而言之，它会将一个以调用该函数的项目命名的文件安装到 ``rviz_ogre_media_exports`` 子目录。文件中包含宏所列目录相对于安装目录的路径。RViz 启动时会搜索所有名为 ``rviz_ogre_media_exports`` 的目录，并加载其中提供的资源。这些搜索通过 ``ament_index_cpp``（Python 功能包使用 ``ament_index_py``）完成。

下面介绍如何向 ament 索引添加自己的资源，以及相关最佳实践。

查询 ament 索引
^^^^^^^^^^^^^^

必要时，可以通过 CMake 查询 ament 索引中的资源。可使用以下三个函数：

``ament_index_has_resource``：检查资源是否存在；若存在，则获取其前缀路径。参数如下：

* ``var``：输出参数。资源不存在时填入 ``FALSE``，存在时填入资源的前缀路径。
* ``resource_type``：资源类型，例如 ``rviz_common__pluginlib__plugin``。
* ``resource_name``：资源名称，通常是添加该类型资源的功能包名称，例如 ``rviz_default_plugins``。

``ament_index_get_resource``：获取特定资源的内容，即 ament 索引中标记文件的内容。参数如下：

* ``var``：输出参数。如果资源存在，则填入资源标记文件的内容。
* ``resource_type``：资源类型，例如 ``rviz_common__pluginlib__plugin``。
* ``resource_name``：资源名称，通常是添加该类型资源的功能包名称，例如 ``rviz_default_plugins``。
* ``PREFIX_PATH``：要搜索的前缀路径。通常使用默认的 ``ament_index_get_prefix_path()`` 即可。

注意，如果资源不存在，``ament_index_get_resource`` 会抛出错误，因此可能需要先使用 ``ament_index_has_resource`` 检查。

``ament_index_get_resources``：获取在索引中注册了某种资源类型的所有功能包。参数如下：

* ``var``：输出参数，填入所有注册了指定资源类型的功能包名称列表。
* ``resource_type``：资源类型，例如 ``rviz_common__pluginlib__plugin``。
* ``PREFIX_PATH``：要搜索的前缀路径。通常使用默认的 ``ament_index_get_prefix_path()`` 即可。

向 ament 索引添加资源
^^^^^^^^^^^^^^^^^^^^

定义一种资源需要提供两项信息：

* 唯一的资源名称。
* 标记文件的布局。其格式可以任意，也可以为空（例如用于标记 ROS 2 功能包的 ``package`` 资源）。

对于 RViz 网格资源，选择如下：

* 资源名称为 ``rviz_ogre_media_exports``。
* 标记文件包含所有资源目录相对于安装路径的相对路径。这样便可以在功能包中编写使用对应资源的逻辑。

为了让用户能够方便地为你的功能包注册资源，还应提供宏或函数，例如前面提到的 pluginlib 函数或 ``rviz_ogre_media_exports`` 函数。

注册资源时，使用 ament 函数 ``ament_index_register_resource``。该函数会在 resource_index 中创建并安装标记文件。例如，``rviz_ogre_media_exports`` 对应的调用如下：

.. code-block:: cmake

    ament_index_register_resource(rviz_ogre_media_exports CONTENT ${OGRE_MEDIA_RESOURCE_FILE})

这会在 resource_index 的 ``rviz_ogre_media_exports`` 目录中安装一个以 ``${PROJECT_NAME}`` 命名的文件，文件内容由变量 ``${OGRE_MEDIA_RESOURCE_FILE}`` 提供。该宏支持以下参数：

* 第一个未命名参数：资源名称，也就是 resource_index 中的目录名称。
* ``CONTENT``：标记文件的字符串内容，例如一组相对路径。不能与 ``CONTENT_FILE`` 同时使用。
* ``CONTENT_FILE``：用于生成标记文件的文件路径。可以是普通文件，也可以是通过 ``configure_file()`` 展开的模板文件。不能与 ``CONTENT`` 同时使用。
* ``PACKAGE_NAME``：导出资源的功能包/库名称，也就是标记文件名。默认值为 ``${PROJECT_NAME}``。
* ``AMENT_INDEX_BINARY_DIR``：生成的 ament 索引的基础路径。除非确有必要，否则应使用默认值 ``${CMAKE_BINARY_DIR}/ament_cmake_index``。
* ``SKIP_INSTALL``：跳过安装标记文件。

由于每个功能包只能有一个标记文件，因此同一个项目多次调用 CMake 函数/宏通常会产生问题。不过，对于大型项目，可能需要拆分资源注册调用。

因此，最佳实践是让注册资源的宏（例如 ``register_rviz_ogre_media_exports.cmake``）只填充变量，而将真正的 ``ament_index_register_resource`` 调用放到 ``ament_package`` 的 ament 扩展中。由于每个项目只能调用一次 ``ament_package``，资源注册位置也就只有一个。对于 ``rviz_ogre_media_exports``，可以采用以下策略：

* ``register_rviz_ogre_media_exports`` 宏接收目录列表，并将其追加到名为 ``OGRE_MEDIA_RESOURCE_FILE`` 的变量中。
* 另一个名为 ``register_rviz_ogre_media_exports_hook`` 的宏，在 ``${OGRE_MEDIA_RESOURCE_FILE}`` 非空时调用 ``ament_index_register_resource``。
* 通过第三个文件 ``register_rviz_ogre_media_exports_hook-extras.cmake``，将 ``register_rviz_ogre_media_exports_hook.cmake`` 注册为 ament 扩展，调用方式如下：

.. code-block:: cmake

    ament_register_extension("ament_package" "rviz_rendering"
      "register_rviz_ogre_media_exports_hook.cmake")

* 通过 ``ament_package()`` 的 ``CONFIG_EXTRAS`` 注册 ``register_rviz_ogre_media_exports.cmake`` 和 ``register_rviz_ogre_media_exports_hook-extra.cmake`` 文件。

设置环境变量
------------

``ament_cmake`` 提供了一种机制：当 ROS 2 工作空间被 source 时，自动设置环境变量。这对于以下配置很有用：

* RMW 实现（配置 CycloneDDS、Fast DDS 等）。
* Gazebo 仿真（设置插件和资源路径）。
* 其他自定义机器人环境配置。

可以通过 ``ament_environment_hooks`` 实现这一功能，允许功能包定义持久环境变量，在工作空间被 source 时自动设置。

环境钩子简介
^^^^^^^^^^^^

环境钩子是由 ROS 2 功能包提供的 shell 脚本。当工作空间中的设置文件被 source 时，这些钩子也会被 source。它们可以设置或扩展环境变量，而无需手动修改 ``setup.bash`` 或 ``setup.zsh`` 文件。

可以通过创建以下两种脚本文件来实现环境钩子：

* ``.dsv.in`` 文件：机器可读文件，用于声明预期的环境变量变更。ament 处理这类文件的效率高于传统 shell 脚本，因此设置环境时性能更好。
* ``.sh.in`` 文件：由 Linux/macOS shell（例如 sh、bash 和 zsh）执行的脚本，在 source 工作空间时设置环境变量。

这些文件由 ``colcon`` 处理，并生成最终的环境钩子脚本。

``ament_environment_hooks`` 的实际实现可在 `ament-cmake 官方仓库 <https://github.com/ament/ament_cmake/tree/master/ament_cmake_core/cmake/environment_hooks>`__ 中查看。

通过钩子定义持久环境变量
^^^^^^^^^^^^^^^^^^^^^^^^

本节通过一个快速示例，介绍如何使用环境钩子为 ROS 2 功能包配置 Fast DDS XML profile。

建议将环境钩子放在功能包工作空间中专门的 ``hooks`` 目录下。

在创建的 ``hooks`` 目录中，新建 ``my_package.sh.in``：

.. code-block:: bash

    export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
    export RMW_FASTRTPS_USE_QOS_FROM_XML=1
    export FASTRTPS_DEFAULT_PROFILES_FILE="$COLCON_CURRENT_PREFIX/my_dds_profile.xml"

在同一目录中，再创建 ``my_package.dsv.in``：

.. code-block:: bash

    set;RMW_IMPLEMENTATION;rmw_fastrtps_cpp
    set;RMW_FASTRTPS_USE_QOS_FROM_XML;1
    set;FASTRTPS_DEFAULT_PROFILES_FILE;my_dds_profile.xml

添加文件后，在 ``CMakeLists.txt`` 中通过 ``ament_environment_hooks`` 函数注册：

.. code-block:: bash

    ament_environment_hooks(
      "${CMAKE_CURRENT_SOURCE_DIR}/hooks/my_package.dsv.in"
      "${CMAKE_CURRENT_SOURCE_DIR}/hooks/my_package.sh.in"
    )

有关使用环境钩子配置 Gazebo 插件路径的另一个示例，请参阅官方 `ros_gz_project_template <https://github.com/gazebosim/ros_gz_project_template/tree/main/ros_gz_example_gazebo/hooks>`__。

API 版本管理
------------

ROS 2 通过 ``ament_generate_version_header`` 提供自动版本头文件生成机制。该机制会生成用于 API 版本管理和功能检测的编译期宏，特别适合维护向后兼容性，并根据库版本有条件地启用功能。

.. note::

    ``ament_generate_version_header`` 仅面向 C、C++ 和其他基于 C 的语言。它生成包含预处理器宏的 C/C++ 头文件，不适用于 Python 或其他非 C 语言功能包。

理解自动生成的版本宏
^^^^^^^^^^^^^^^^^^^^

许多 ROS 2 C/C++ 功能包（例如 ``rclcpp``、``rcl`` 和 ``rmw``）会自动生成版本头文件，其中包含用于公开库版本信息的宏。这些版本头文件由 `ament_generate_version_header.cmake <https://github.com/ament/ament_cmake/blob/${ROS_DISTRO}/ament_cmake_gen_version_h/cmake/ament_generate_version_header.cmake>`__ 脚本根据 ``package.xml`` 生成。

生成的版本宏遵循以下命名约定：

* ``<PACKAGE_NAME>_VERSION_MAJOR``：主版本号。
* ``<PACKAGE_NAME>_VERSION_MINOR``：次版本号。
* ``<PACKAGE_NAME>_VERSION_PATCH``：补丁版本号。
* ``<PACKAGE_NAME>_VERSION``：合并后的整数版本号，计算方式为 major * 10000 + minor * 100 + patch。
* ``<PACKAGE_NAME>_VERSION_STR``：版本字符串，例如 ``1.2.3``。
* ``<PACKAGE_NAME>_VERSION_GTE(major, minor, patch)``：检查当前版本是否大于或等于指定版本的宏。

例如，``rclcpp`` 提供以下宏：

* ``RCLCPP_VERSION_MAJOR``
* ``RCLCPP_VERSION_MINOR``
* ``RCLCPP_VERSION_PATCH``
* ``RCLCPP_VERSION``
* ``RCLCPP_VERSION_STR``
* ``RCLCPP_VERSION_GTE(major, minor, patch)``

为自己的功能包生成版本头文件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

要为自己的功能包生成版本头文件，请在 ``CMakeLists.txt`` 中添加：

.. code-block:: cmake

    find_package(ament_cmake_gen_version_h REQUIRED)
    ament_generate_version_header(my_library)

该命令会在 ``<build_dir>/my_library/version.h`` 生成头文件，可在代码中包含：

.. code-block:: cpp

    #include "my_library/version.h"

版本信息会自动从 ``package.xml`` 中的 ``<version>`` 标签提取。

默认情况下，生成的头文件位于构建目录下的 ``<package_name>/version.h``。也可以自定义输出位置：

.. code-block:: cmake

    ament_generate_version_header(my_library HEADER_PATH "my_library/my_version.h")

使用版本宏进行 API 协商
^^^^^^^^^^^^^^^^^^^^^^^

版本宏可以在编译期和运行期检测功能是否可用，这对于编写能够跨 ROS 2 发行版运行的可移植代码至关重要。

ROS 2 保证同一发行版内的 ABI（应用程序二进制接口）兼容性，但新接口和功能可能会被回移植。这意味着即使在同一个发行版中，不同补丁版本也可能提供不同的 API。版本宏允许开发者在使用某项功能之前检查其是否可用。

示例：检查版本
~~~~~~~~~~~~~~

.. code-block:: cpp

    #include "rclcpp/version.h"

    // 检查新功能是否可用
    #if RCLCPP_VERSION_GTE(28, 3, 0)
      use_new_api_with_feature();
    #else
      use_old_api_without_feature();
    #endif

最佳实践
~~~~~~~~

* **使用新功能前先检查：** 使用可能在旧版本库中不可用的功能时，始终通过版本宏进行检查。
* **提供回退实现：** 在可能的情况下，为较旧的 API 版本提供替代实现，以保持向后兼容性。
* **记录版本要求：** 在功能包文档中清楚说明特定功能所需的最低版本。
* **跨版本测试：** 如果功能包需要支持多个 ROS 2 发行版，应针对最低支持版本进行测试。
* **使用 GTE 宏：** 版本比较时优先使用 ``_VERSION_GTE(major, minor, patch)``，它比手动比较各个版本分量更清晰、易读。