.. redirect-from::

    Contributing/Contributing-To-ROS-2-Documentation

参与 ROS 2 文档贡献
===================

.. contents:: 目录
   :depth: 2
   :local:

欢迎为 ROS 2 文档网站贡献内容。本页面介绍如何参与 ROS 2 文档开发。提交贡献前，请仔细阅读以下说明。

文档网站使用`Sphinx <https://www.sphinx-doc.org/en/master/>`_ 构建，并使用`Sphinx multiversion <https://sphinx-contrib.github.io/multiversion/main/index.html>`_ 管理多个发行版。

分支结构
--------

文档源代码位于`ROS 2 Documentation GitHub 仓库 <https://github.com/ros2/ros2_documentation>`_。仓库为每个 ROS 2 发行版维护一个分支，以处理不同发行版之间的差异。

如果变更适用于所有 ROS 2 发行版，应提交到 rolling 分支，之后会根据需要回移植到其他分支。如果变更只适用于某个特定发行版，则应提交到对应发行版分支。

源代码结构
----------

网站源文件位于 source 子目录中。各种 Sphinx 插件的模板位于 source/_templates。仓库根目录包含配置文件以及用于本地构建网站进行测试的文件。

在本地构建网站
--------------

首先创建 Python 虚拟环境：

.. code-block:: console

   $ python3 -m venv ros2doc
   $ source ros2doc/bin/activate

安装 requirements.txt 中列出的依赖项：

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

       $ pip install -r requirements.txt -c constraints.txt

  .. group-tab:: macOS

    .. code-block:: console

       $ pip install -r requirements.txt -c constraints.txt

  .. group-tab:: Windows

    .. code-block:: console

      $ python -m pip install -r requirements.txt -c constraints.txt

为了让 Sphinx 能够生成图表，系统中必须可以使用 dot 命令。

.. tabs::

  .. group-tab:: Linux

    .. code-block:: console

       $ sudo apt update
       $ sudo apt install graphviz

  .. group-tab:: macOS

    .. code-block:: console

      $ brew install graphviz

  .. group-tab:: Windows

    从`Graphviz 下载页面 <https://graphviz.gitlab.io/_pages/Download/Download_windows.html>`_ 下载并安装程序。安装时确保允许安装器将其添加到 Windows PATH，否则 Sphinx 将无法找到它。

构建单个分支的网站
^^^^^^^^^^^^^^^^^^

如果只构建当前分支的网站，在仓库顶层运行：

.. code-block:: console

   $ make html

这是测试本地文档变更的推荐方式。构建过程可能需要一些时间。完成后，生成的 HTML 页面位于 build/html 目录中。

本地开发时自动重新加载
^^^^^^^^^^^^^^^^^^^^^^

在反复修改文档时，如果每次修改后都重新运行 ``make html`` 并手动刷新浏览器，会比较繁琐。
此时可以使用 `sphinx-autobuild <https://github.com/sphinx-doc/sphinx-autobuild>`__ 监视源文件，在文件保存时增量重新构建，并自动刷新浏览器中显示的页面。

``sphinx-autobuild`` 已作为 ``requirements.txt`` 的一部分安装。
使用以下命令启动实时服务器：

.. code-block:: console

   $ make serve

然后在浏览器中打开 ``http://localhost:2022``。

默认情况下，``serve`` 构建目标会绑定到 ``0.0.0.0:2022``，因此可以通过 devcontainer 或端口转发访问该服务器。
如有需要，可以覆盖绑定地址或端口：

.. code-block:: console

   $ make serve LIVE_HOST=127.0.0.1 LIVE_PORT=8080

检查和测试网站
^^^^^^^^^^^^^^

可以使用以下命令在本地运行文档测试（使用 `doc8 <https://github.com/PyCQA/doc8>`_）：

.. code-block:: console

   $ make test

可以使用以下命令在本地运行 Python 文档工具测试（使用 `pytest <https://docs.pytest.org/en/stable/>`_）：

.. code-block:: console

   $ make test-tools

可以使用以下命令在本地运行 Python 文档工具测试（使用 `pytest <https://docs.pytest.org/en/stable/>`_）：

.. code-block:: console

   make test-tools

可以使用以下命令在本地运行文档检查工具（使用 `sphinx-lint <https://github.com/sphinx-contrib/sphinx-lint>`_）：

.. code-block:: console

   $ make lint

可以使用以下命令在本地运行文档拼写检查工具（使用 `codespell <https://github.com/codespell-project/codespell>`_）：

.. code-block:: console

   $ make spellcheck

.. note::

   如果检查发现需要忽略的特定词语，请将其添加到 `codespell_whitelist <https://github.com/ros2/ros2_documentation/blob/{REPOS_FILE_BRANCH}/codespell_whitelist.txt>`_ 文件中。

有关拼写检查的更多信息，请参阅 :ref:`拼写检查 <spelling-check>`。

通过 GitHub CI 查看网站
^^^^^^^^^^^^^^^^^^^^^^^

对于 ROS 2 文档中的小型修改，可以使用 GitHub Actions 生成的构建产物，查看修改后渲染出的 HTML。
``build`` action 会生成整个 ROS 文档网站，并打包为 ZIP 文件，其中包含 `docs.ros.org <https://docs.ros.org/>`_ 的全部 HTML 页面。
该构建 action 会在 test action 和 lint action 均通过后触发。

如需下载并查看修改后的页面，请先进入自己的 Pull Request 页面，然后点击标题下方的“Checks”选项卡。
在 Checks 页面左侧，找到“tests”部分下的“Test”区域，再点击其中的“build”对话框。
页面右侧会打开一个菜单，点击“Upload document artifacts”，然后向下滚动，即可在“Artifact download URL”标题下找到 ZIP 格式 HTML 文件的下载链接。

.. image:: ./images/github_action.png
  :width: 100%
  :alt: 在 ROS GitHub Actions 中查找渲染后 HTML 文件的步骤

构建所有分支的网站
^^^^^^^^^^^^^^^^^^

如果要构建所有分支的网站，请在 ``rolling`` 分支上运行 ``make multiversion``。
这种方式有两个缺点：

#. multiversion 插件不支持增量构建，因此每次都会重新构建所有内容。
   这可能需要较长时间。

#. 运行 ``make multiversion`` 时，插件始终会检出 ``conf.py`` 文件中列出的分支。
   这意味着本地修改不会显示在构建结果中。

如果希望在 multiversion 构建结果中显示本地修改，必须先将修改提交到本地分支。
然后编辑 `conf.py <https://github.com/ros2/ros2_documentation/blob/rolling/conf.py>`_ 文件，将 ``smv_branch_whitelist`` 变量修改为指向自己的分支。

检查失效链接
^^^^^^^^^^^^

如需检查网站中是否存在失效链接，请运行：

.. code-block:: console

   $ make linkcheck

该命令会检查整个网站中的链接，并将结果输出到屏幕以及 ``build/linkcheck`` 目录。

.. _spelling-check:

拼写检查
^^^^^^^^

``make spellcheck`` 命令会扫描文档文件，并标记拼写错误。
如果检测到错误，请检查工具给出的建议，并根据需要更新 Pull Request。

某些词语（例如技术术语或专有名称）可能会被误判为拼写错误。
如果遇到此类情况，可以将这些词语添加到忽略列表，以避免今后再次触发拼写检查错误。
具体做法是将词语添加到 `codespell_whitelist <https://github.com/ros2/ros2_documentation/blob/{REPOS_FILE_BRANCH}/codespell_whitelist.txt>`_ 文件中，例如：

.. code-block:: text

   empy
   jupyter
   lets
   ws

如果希望添加由 ``codespell`` 自动应用的自定义拼写修正，可以将规则添加到 `codespell_dictionary <https://github.com/ros2/ros2_documentation/blob/{REPOS_FILE_BRANCH}/codespell_dictionary.txt>`_ 文件中，例如：

.. code-block:: text

   amnet->ament
   colcn->colcon
   rosabg->rosbag
   rosdistroy->rosdistro

可以运行 ``make check-dictionaries`` 命令检查这些词典。
该命令会检查词典文件中的空行以及行首、行尾空格。
如果检查提示词典存在问题，可以运行 ``make sort-dictionaries`` 命令。
该命令会在发现问题时自动修改词典文件。

从 ROS Wiki 迁移页面
--------------------

将页面从 `ROS Wiki <https://wiki.ros.org>`_ 迁移到 ROS 2 文档的第一步，是判断该页面是否确实需要迁移。
通过搜索相关术语，检查 https://docs.ros.org/en/{DISTRO} 上是否已经存在相同或类似内容。
如果该页面已经迁移，说明工作已经完成。
如果尚未迁移，则需要进一步判断是否值得保留。
如果你或其他人认为某些页面有用，并且经常需要查阅，那么在其内容尚未被其他文档取代的前提下，这些页面就是合适的迁移候选。
对于当前发行版已不再支持的 ROS 项目和功能，不应迁移其相关页面。

迁移 ROS Wiki 页面时，下一步是确定迁移后页面的正确存放位置。
只有介绍 ROS 核心概念的 ROS Wiki 页面才属于 ROS 官方文档，这些页面应迁移到 ROS 文档中逻辑上合适的位置。
特定功能包的文档应迁移到该功能包源代码仓库生成的功能包级文档中。
功能包级文档更新后，可以在 `功能包级文档页面 <https://docs.ros.org/en/{DISTRO}/p/>`__ 中查看。
如果不确定某个页面是否应该迁移，或不确定应该迁移到哪里，可以通过 https://github.com/ros2/ros2_documentation 上的 Issue 或 https://discourse.openrobotics.org/ 联系社区。

确定某个 ROS Wiki 页面值得迁移，并找到其在 ROS 文档中的合适位置后，下一步是准备页面转换所需的工具。
在大多数情况下，将单个 ROS Wiki 页面迁移到 ROS Docs 只需要使用 `PanDoc <https://pandoc.org/>`_ 命令行工具和文本编辑器。
PanDoc 支持大多数现代操作系统，可以按照其官方网站提供的安装说明进行安装。
需要注意的是，ROS Wiki 使用较旧的 Wiki 技术 MoinMoin，因此其标记语言是 `MediaWiki <https://www.mediawiki.org/wiki/Help:Formatting>`__ 格式的一种较少见的方言。
实践中，最简单的迁移方式是使用 PanDoc 将 ROS Wiki 页面从 HTML 转换为 reStructuredText。

迁移 Wiki 文件
^^^^^^^^^^^^^^

#. 克隆合适的代码仓库。
   如果要将页面迁移到本网站托管的官方文档中，则应克隆 https://github.com/ros2/ros2_documentation。

#. 为迁移页面创建一个新的 GitHub 分支。
   建议使用类似 ``pagename-migration`` 的分支名称。

#. 使用 wget 或类似工具将对应的 ROS Wiki 页面下载为 HTML 文件（例如 ``wget -O urdf.html https://wiki.ros.org/urdf``）。
   也可以使用 Web 浏览器保存页面的 HTML。

#. 接下来，需要删除下载文件中多余的 HTML 内容。
   使用浏览器的开发者模式，找到 Wiki 页面中第一个有用 HTML 元素的名称。
   在大多数情况下，可以安全删除文件第三行中 `<head>` 标签开始的位置，到第一个 `<h1>` 标签开始之前的所有 HTML 内容。
   如果页面包含目录，第一个有用标签也可能是 `<h2>`。
   类似地，ROS Wiki 还包含一些页脚文本，从 `<div id="pagebottom"></div>` 开始，一直到 `</body></html>` 之前结束，这些内容也可以删除。

#. 运行 PanDoc，将 HTML 文件转换为 reStructuredText。
   以下命令可以将 HTML 文件转换为对应的 reStructuredText 文件：`pandoc -f html -t rst urdf.html > URDF.rst`。

#. 使用 ``make html`` 命令尝试构建新文档。
   构建过程中可能会出现需要处理的错误和警告。

#. **务必仔细**阅读整个页面，确保内容符合当前 ROS 2 版本。
   检查每一个链接，确保其指向 docs.ros.org 上的正确位置。
   内部文档引用必须更新为 ROS 2 中对应的内容。
   除非确有必要，更新后的文档不应再指向 ROS Wiki。
   这一过程可能需要大幅修改文档，甚至需要迁移多个 Wiki 文件。
   还应验证文档中的每个代码示例都能在 ROS 2 下正常工作。

#. 查找并下载旧文档中使用的所有图片。
   最简单的方法是在浏览器中右键单击并下载所有图片。
   也可以在 HTML 文件中搜索 `<img src>` 标签来查找图片。

#. 对于下载的每个图片文件，都要更新文档中的图片链接，使其指向 ROS Docs 中正确的图片目录。
   如果某些图片需要更新，或者可以替换为 `Mermaid <https://mermaid.js.org/intro/>`__ 图表，请进行相应修改。
   请注意，目前只有 ROS 2 核心文档支持 Mermaid.js。

#. 完成文档后，使用适当的 Sphinx 命令在新建的 RST 文档顶部添加目录。
   该目录应替换从旧 ROS Wiki 页面迁移过来的任何现有目录。

#. 创建 Pull Request。
   确保在 Pull Request 中提供原始 ROS Wiki 页面作为参考。

#. Pull Request 被接受后，请在原始 ROS Wiki 文章顶部添加说明，指向新的 ROS 2 文档页面。

有关实际迁移过程的示例，请参阅 ROS 2 图像处理流水线在 `ROS 2 文档中的页面 <https://github.com/ros-perception/image_pipeline/blob/rolling/image_pipeline/doc/tutorials.rst>`__ 以及原始 `ROS Wiki 页面 <https://wiki.ros.org/image_pipeline>`__。
最终完成的文档可以在 `image_pipeline 的 ROS 2 功能包文档 <https://docs.ros.org/en/rolling/p/image_pipeline/>`__ 中查看。

使用 GitHub Codespaces 构建网站
-------------------------------

首先，需要拥有一个 GitHub 账号（如果还没有账号，可以免费创建）。
然后，进入 `ROS 2 文档 GitHub 仓库 <https://github.com/ros2/ros2_documentation>`__。
点击仓库页面上的“Code”按钮，再从下拉菜单中选择“Open with Codespaces”，即可在 Codespaces 中打开该仓库。

.. image:: images/codespaces.png
   :width: 100%
   :alt: 创建 Codespaces

随后，浏览器会跳转到 Codespaces 页面，在那里可以查看 Codespaces 的创建进度。
创建完成后，浏览器中会打开一个 Visual Studio Code 标签页。
可以点击顶部面板中的“Terminal”标签打开终端，也可以按 :kbd:``Ctrl-J``。

在该终端中可以运行任意命令，例如，运行以下命令即可构建当前分支的网站：

.. code-block:: console

   $ make html

最后，点击右下方面板中的“Go Live”按钮，即可在新的浏览器标签页中打开网站（需要浏览到 ``build/html`` 文件夹）。

.. image:: images/live_server.png
   :width: 100%
   :alt: Live Server 实时预览

使用 Devcontainer 构建网站
--------------------------

`ROS 2 文档 GitHub 仓库 <https://github.com/ros2/ros2_documentation>`__ 也支持在 Visual Studio Code 中使用 ``Devcontainer`` 开发环境。
这样无需更换操作系统，就能更方便地构建文档。

在执行以下步骤之前，请参阅 :doc:``../../How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container``，安装 VS Code 和 Docker。

克隆仓库并启动 VS Code：

.. code-block:: console

   $ git clone https://github.com/ros2/ros2_documentation
   $ cd ./ros2_documentation
   $ code .

要使用 ``Devcontainer``，需要在 VS Code 扩展市场中安装“Remote Development”扩展（在扩展视图中按 CTRL+SHIFT+X 搜索）。

然后，使用 `View->Command Palette...` 或 ``Ctrl+Shift+P`` 打开命令面板。
搜索 ``Dev Containers: Reopen in Container`` 命令并执行。
VS Code 会自动为你构建开发用 Docker 容器。

要构建文档，请在 VS Code 中通过 `View->Terminal` 或 ``Ctrl+Shift+`` 打开终端，然后选择 ``New Terminal``。
在终端中运行以下命令构建文档：

.. code-block:: console

   $ make html

.. image:: images/vscode_devcontainer.png
   :width: 100%
   :alt: VS Code Devcontainer 开发环境

编写文档页面
------------

ROS 2 文档网站使用 ``reStructuredText`` 格式，这是 Sphinx 默认使用的纯文本标记语言。
本节简要介绍 ``reStructuredText`` 的概念、语法和最佳实践。
**格式化 ``reStructuredText`` 文件时，请确保每行只写一个句子**，这样更便于审查和修改文件。
同时，请注意文件中的空白字符！
ROS 2 文档检查工具不接受包含行尾空格的 Pull Request。
如果编辑器支持，建议启用自动空白字符高亮和清理功能。

有关详细的技术规范，请参阅 `reStructuredText 用户文档 <https://docutils.sourceforge.io/rst.html>`_。

目录
^^^^

用于生成目录的指令有两种：``.. toctree::`` 和 ``.. contents::``。
``.. toctree::`` 用于 ``Tutorials.rst`` 等顶层页面，以设置子页面的顺序和可见性。
该指令会为所列子页面同时生成左侧导航栏和页面内导航链接。
它有助于读者理解不同文档章节的结构，并在页面之间导航。

.. code-block:: rst

   .. toctree::
      :maxdepth: 1

``.. contents::`` 指令用于为当前页面生成目录。
它会解析页面中所有现有标题，并生成页面内嵌套目录。
这有助于读者了解页面内容概览，并在页面内部导航。

``.. contents::`` 指令支持设置嵌套目录的最大深度。
使用 ``:depth: 2`` 时，目录只显示章节和小节。

.. code-block:: rst

   .. contents:: 目录
      :depth: 2
      :local:

标题
^^^^

文档中主要使用四种标题类型。
请注意，标题下方的符号数量必须与标题文本长度相匹配。

.. code-block:: rst

   页面标题
   ========

   章节标题
   --------

   2 二级小节标题
   ^^^^^^^^^^^^^^^

   2.4 三级小节标题
   ~~~~~~~~~~~~~~~~

在 Tutorials 和 How-To-Guides 中，通常使用一位数字为小节编号，使用以点分隔的两位数字为子小节编号。

列表
^^^^

无序列表使用星号 ``*`` 作为项目符号，有序列表使用数字标记 ``#.``。
两种列表都支持嵌套定义，并会按相应层级进行渲染。

.. code-block:: rst

   * 无序列表项目

     * 嵌套列表项目
     * 嵌套列表项目

   * 无序列表项目

.. code-block:: rst

  #. 第一个有序列表项目
  #. 第二个有序列表项目

代码格式
^^^^^^^^

可以使用反引号 ``backticks`` 为行内代码添加高亮格式。

.. code-block:: rst

   可以使用 ``backticks`` 为行内代码添加 ``highlighted`` 高亮格式。

页面中的代码块需要使用 ``.. code-block::`` `指令 <https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-code-block>`_。
``.. code-block::`` 支持 ``C++``、``YAML``、``console``、``bash`` 等多种语法的代码高亮。
指令中的代码内容需要正确缩进。

.. code-block:: rst

   .. code-block:: C++

      int main(int argc, char** argv)
      {
         rclcpp::init(argc, argv);
         rclcpp::spin(std::make_shared<ParametersClass>());
         rclcpp::shutdown();
         return 0;
      }

代码块：``bash`` 与 ``console`` 的区别
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``bash`` 和 ``console`` 看起来相似，但用途不同。
选择正确的类型很重要，这会影响内容的格式，以及复制按钮复制的内容。
下面分别介绍二者；本节末尾还列出了不同使用场景及对应示例。

``bash`` 用于脚本，例如 Bash 脚本文件中的命令。
示例：

.. code-block:: bash

   export ROS_DOMAIN_ID=42
   ros2 run turtlesim turtlesim_node

``console`` 用于在终端中执行的命令，也可以包含命令输出。
这种格式可以明确告诉读者，所列命令需要在终端中运行。
它还允许使用 ``$`` 或 ``#`` 等提示符区分命令行和输出行。
命令行会按照 Bash 命令格式显示，而输出行会按照普通文本格式显示。
提示符不可选中，点击右上角的复制按钮时，只会复制*命令*，不会复制输出内容或提示符。
这意味着，如果 ``console`` 代码块中没有任何 ``$`` 提示符，复制按钮将不会复制任何行。
示例：

.. code-block:: console

   $ export ROS_DOMAIN_ID=42
   $ ros2 run turtlesim turtlesim_node --ros-args --remap "__node:=my_turtle"
   [INFO] [1742150439.022947971] [my_turtle]: Starting turtlesim with node name /my_turtle
   [INFO] [1742150439.026043867] [my_turtle]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]

将上面的内容与 ``bash`` 代码块进行比较：

.. code-block:: bash

   $ export ROS_DOMAIN_ID=42
   $ ros2 run turtlesim turtlesim_node --ros-args --remap "__node:=my_turtle"
   [INFO] [1742150439.022947971] [my_turtle]: Starting turtlesim with node name /my_turtle
   [INFO] [1742150439.026043867] [my_turtle]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]

为了简化代码块，如果终端命令对应的代码块不包含任何输出行，也可以使用不带 ``$`` 的 ``bash`` 类型。
为了帮助选择 ``bash`` 或 ``console``，下面列出了不同使用场景及对应示例：

#. 需要复制到脚本文件中的命令

   * 使用不带 ``$`` 的 ``.. code-block:: bash``：

      .. code-block:: bash

         export ROS_DOMAIN_ID=42
         ros2 run turtlesim turtlesim_node

#. 需要在终端中运行的命令

   * 强烈建议使用 ``.. code-block:: console``，并在所有命令行前添加 ``$``，以保持一致性和清晰度。
     如果需要展示输出内容，请将输出包含在同一个代码块中：

      .. code-block:: console

         $ source /opt/ros/{DISTRO}/setup.bash
         $ ros2 run turtlesim turtlesim_node
         [INFO] [1743878028.269334696] [turtlesim]: Starting turtlesim with node name /turtlesim
         [INFO] [1743878028.275096618] [turtlesim]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]

      .. note::

         如果某些输出行以 ``#`` 开头，必须将命令与输出分开，因为 ``#`` 符号用于表示命令。
         因此，应将输出放在单独的 ``.. code-block:: text`` 代码块中。

图片
^^^^

可以使用 ``.. image::`` 指令插入图片。

.. code-block:: rst

   .. image:: images/turtlesim_follow1.png

在此示例中，图片文件（``turtlesim_follow1.png``）位于使用该图片的 ``.rst`` 文件所在目录下的 ``images/`` 目录中。

不过，所有图片文件最终都会放在文档根目录下的 ``_images/`` 目录中。
因此，如果使用 ``:target:`` 为图片添加超链接，应使用相对路径，先返回文档根目录，再进入 ``_images/`` 目录。

.. code-block:: rst

   .. image:: images/turtlesim_follow1.png
      :target: ../../_images/turtlesim_follow1.png

图表、曲线图和示意图
^^^^^^^^^^^^^^^^^^^^

ROS 2 文档现在支持使用 `Mermaid Charts <https://mermaid.js.org/intro/>`__ 编写图表、曲线图和示意图。
我们更倾向于使用 Mermaid，而不是静态图片文件，因为随着项目发展，这些资源可以通过程序化方式更新和编辑。
有关 `Mermaid 图表语言语法的完整文档 <https://mermaid.js.org/intro/syntax-reference.html>`__，请参阅其官方网站。

引用和链接
^^^^^^^^^^

外部链接
~~~~~~~~

创建外部网页链接的语法如下：

.. code-block:: rst

   `ROS Docs <https://docs.ros.org>`_

上述链接将显示为 `ROS Docs <https://docs.ros.org>`_。
请注意，最后一个单引号后面需要添加下划线。

内部链接
~~~~~~~~

``:doc:`` 指令用于创建指向其他文档页面的行内链接。

.. code-block:: rst

   :doc:`服务质量 <../Tutorials/Quality-of-Service>`

请注意，这里使用的是目标文件的相对路径。

``ref`` 指令用于创建指向页面特定位置的链接。
这些位置可以是当前页面或其他页面中的标题、图片或代码段。

必须在目标对象之前定义显式 target。
在下面的示例中，target 定义为 ``_talker-listener``，位于标题 ``尝试一些示例`` 的前一行。

.. code-block:: rst

   .. _talker-listener:

   尝试一些示例
   -------------

现在，可以从文档中的任意页面创建指向该标题的链接。

.. code-block:: rst

   :ref:`talker-listener 演示 <talker-listener>`

该链接会导航到目标页面，并带有 HTML 锚点 ``#talker-listener``。

宏
~~

宏可用于简化面向多个 ROS 发行版的文档编写。

使用宏时，将宏名称放在花括号中。
例如，在 ``rolling`` 分支上生成 Rolling 版本的文档时：

.. list-table::
   :header-rows: 1

   * - 宏
     - 示例
     - 展开结果（以 {DISTRO_TITLE} 为例）
   * - \{DISTRO\}
     - ros-\{DISTRO\}-pkg
     - ros-{DISTRO}-pkg
   * - \{DISTRO_TITLE\}
     - ROS 2 \{DISTRO_TITLE\}
     - ROS 2 {DISTRO_TITLE}
   * - \{DISTRO_TITLE_FULL\}
     - ROS 2 \{DISTRO_TITLE_FULL\}
     - ROS 2 {DISTRO_TITLE_FULL}
   * - \{REPOS_FILE_BRANCH\}
     - git checkout \{REPOS_FILE_BRANCH\}
     - git checkout {REPOS_FILE_BRANCH}
   * - \{interface_link(std_msgs/msg/String)\}
     - 参见：\{interface_link(std_msgs/msg/String)\}。
     - 参见：{interface_link(std_msgs/msg/String)}。
   * - \{interface(std_msgs/msg/String)\}
     - 发布一个 \{interface(std_msgs/msg/String)\}。
     - 发布一个 {interface(std_msgs/msg/String)}。
   * - \{package_link(rclcpp)\}
     - 参见：\{package_link(rclcpp)\}。
     - 参见：{package_link(rclcpp)}。
   * - \{package(rclcpp)\}
     - 使用 \{package(rclcpp)\}。
     - 使用 {package(rclcpp)}。

同一个文件可以用于多个分支（即多个发行版），生成的内容会根据发行版而有所不同。
