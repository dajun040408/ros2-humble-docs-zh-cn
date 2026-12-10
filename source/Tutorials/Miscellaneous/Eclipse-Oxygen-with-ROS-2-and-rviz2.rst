.. redirect-from::

    Eclipse-Oxygen-with-ROS-2-and-rviz2
    Tutorials/Eclipse-Oxygen-with-ROS-2-and-rviz2

在 Eclipse Oxygen 中使用 ``rviz2``（社区贡献）
===========================================================

.. contents:: Table of Contents
   :depth: 1
   :local:

环境准备
-----

本教程假设已经安装 Eclipse Oxygen、Git 和 `EGit <http://www.eclipse.org/egit/download/>`_ 插件。

在本教程中，我们将 Eclipse 工作空间命名为与 ROS 2 功能包相同的名称，但这并非强制要求。

提示：本教程采用嵌套项目结构，每个 ROS 2 功能包使用一个 Eclipse 工作空间。

.. image:: images/eclipse-oxygen-01.png


创建一个 C++ 项目。

.. image:: images/eclipse-oxygen-02.png



.. image:: images/eclipse-oxygen-03.png


将 ROS 2 功能包名称用作项目名称。
项目类型选择 Makefile Project，并选择 Other Toolchain。

.. image:: images/eclipse-oxygen-04.png


单击 Finish（完成）。

.. image:: images/eclipse-oxygen-05.png


创建完成后，项目应显示在“Project Explorer”（项目资源管理器）中。

.. image:: images/eclipse-oxygen-06.png


在项目中创建一个名为 ``src`` 的文件夹。

.. image:: images/eclipse-oxygen-07.png


导入 Git 仓库。

.. image:: images/eclipse-oxygen-08.png


填写仓库 URL。

.. image:: images/eclipse-oxygen-09.png


重要：将之前创建的项目源码目录用作目标目录。

提示：如果无法选择目标目录路径，可能是因为 Eclipse 对话框要求在名称字段中填写名称。

.. image:: images/eclipse-oxygen-10.png


使用新建项目向导导入仓库。

.. image:: images/eclipse-oxygen-11.png


选择 General → Project，创建一个通用项目。

.. image:: images/eclipse-oxygen-12.png


将 Git 仓库名称用作项目名称。
重要：将克隆 Git 仓库时使用的文件夹设置为项目的“Location”（位置）。

.. image:: images/eclipse-oxygen-13.png


此时，Git 项目和新建项目都应显示在 Project Explorer 视图中。
相同文件可能会被列出多次，但只有一个项目与 EGit 关联。

.. image:: images/eclipse-oxygen-14.png


再次重复上述操作。
导入 ``pluginlib`` Git 仓库。

.. image:: images/eclipse-oxygen-15.png


重要：将源码目录中的一个子文件夹用作“Destination → Directory”（目标目录）。

.. image:: images/eclipse-oxygen-16.png


重要：将克隆 Git 仓库时使用的文件夹设置为新项目的位置。

.. image:: images/eclipse-oxygen-17.png


对 ``tinyxml2_vendor`` Git 仓库执行相同的操作。

.. image:: images/eclipse-oxygen-18.png


重要：同样使用源码目录中的一个子文件夹。

.. image:: images/eclipse-oxygen-19.png


重要：将克隆仓库所在的目录用作新项目目录。

.. image:: images/eclipse-oxygen-20.png


现在，Project Explorer 视图中应显示全部四个项目。

.. image:: images/eclipse-oxygen-21.png


单击 Project Explorer 视图右上角的菜单，可以将 Project Presentation（项目呈现方式）切换为 Hierarchical（层级）视图。
切换后，项目结构看起来会更接近 ROS 2 项目在硬盘上的实际目录结构。
但是，该视图会失去与 EGit 的关联，因此建议使用 Flat Project Presentation（平面项目呈现方式）。
保留 EGit 关联后，可以查看每一行代码的作者等信息。

.. image:: images/eclipse-oxygen-22.png


进入“C/C++ Build”部分，将“Build command”设置为 ``ament``。

.. image:: images/eclipse-oxygen-23.png


进入“Behavior”选项卡，取消选择 ``clean``，并在 Build 文本框中填写 ``build``。

.. image:: images/eclipse-oxygen-24.png


在“Build project”（构建项目）能够正常工作之前，需要先关闭 Eclipse。
打开 Shell，source ROS 2 的 ``setup.bash`` 文件，然后进入 Eclipse 项目目录（本例为 ``/home/ubu/rviz2_ws/rviz2_ws``），并从该目录中启动 Eclipse。

.. image:: images/eclipse-oxygen-25.png


完成上述操作后，代码补全、EGit 注释以及 Eclipse C/C++ Tools 等功能都应能够正常工作。

.. image:: images/eclipse-oxygen-26.png


Eclipse 索引器配置
---------------

打开 rviz2 的 ``main.cpp`` 时，可能会出现大量“unresolved inclusion”（无法解析包含项）警告。
要解决此问题，请进入 Project → Properties → C/C++ General → Paths and Symbols。
单击“References”（引用）选项卡，并选择 ``ros2_ws``。


.. image:: images/eclipse-oxygen-27.png


进入 C/C++ General → Paths and Symbols，单击“Source locations”（源位置）选项卡，然后单击“Link folder”（链接文件夹）。
选择 Qt5 头文件所在目录。


.. image:: images/eclipse-oxygen-28.png


此时应显示如下图所示的界面。
建议在源位置中添加排除目录，避免对某些目录（例如 ``Build`` 和 ``Install``）建立索引。


.. image:: images/eclipse-oxygen-29.png


进入 C/C++ General → Preprocessor includes，选择“CDT GCC Built in compiler settings [Shared]”，并在“command to get compiler specs”（获取编译器规格的命令）文本框中输入：

.. code-block:: bash

   -std=c++14


.. image:: images/eclipse-oxygen-30.png


进入“C/C++ General → Indexer”（索引器），按照下图进行选择。
例如，可以启用“index unused headers as c files”（将未使用的头文件作为 C 文件建立索引），以解决 ``QApplication`` 等符号无法解析的问题，因为 ``QApplication`` 相关头文件的内容可能只有 ``#include "qapplication.h"``。


.. image:: images/eclipse-oxygen-31.png


索引器运行后（该步骤稍后才会执行，因此结果也会在后面显示），可以查看它添加的内容。


.. image:: images/eclipse-oxygen-32.png


随后，右键单击 rviz2 项目并选择“Indexer → Rebuild”（索引器 → 重建），开始重新建立索引。右下角会显示进度图标。
索引重建完成后，所有 include 项都应能够正常解析。


.. image:: images/eclipse-oxygen-33.png


使用 Eclipse 调试
----------------------

进入“C/C++ Build”，在构建命令中添加：

.. code-block:: bash

   -DCMAKE_BUILD_TYPE=Debug


.. image:: images/eclipse-oxygen-34.png


然后在 Eclipse 中进入“Run → Debug Configurations”（运行 → 调试配置），按照下图添加配置，并单击“Debug”（调试）。


.. image:: images/eclipse-oxygen-35.png
