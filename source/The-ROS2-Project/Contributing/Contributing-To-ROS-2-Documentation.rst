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

在反复修改文档时，如果每次修改后都重新运行 `make html` 并手动刷新浏览器，会比较繁琐。
此时可以使用 `sphinx-autobuild <https://github.com/sphinx-doc/sphinx-autobuild>`__ 监视源文件，在文件保存时增量重新构建，并自动刷新浏览器中显示的页面。

`sphinx-autobuild` 已作为 `requirements.txt` 的一部分安装。
使用以下命令启动实时服务器：

.. code-block:: console

   $ make serve

然后在浏览器中打开 `http://localhost:2022`。

默认情况下，`serve` 构建目标会绑定到 `0.0.0.0:2022`，因此可以通过 devcontainer 或端口转发访问该服务器。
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
`build` action 会生成整个 ROS 文档网站，并打包为 ZIP 文件，其中包含 `docs.ros.org <https://docs.ros.org/>`_ 的全部 HTML 页面。
该构建 action 会在 test action 和 lint action 均通过后触发。

如需下载并查看修改后的页面，请先进入自己的 Pull Request 页面，然后点击标题下方的“Checks”选项卡。
在 Checks 页面左侧，找到“tests”部分下的“Test”区域，再点击其中的“build”对话框。
页面右侧会打开一个菜单，点击“Upload document artifacts”，然后向下滚动，即可在“Artifact download URL”标题下找到 ZIP 格式 HTML 文件的下载链接。

.. image:: ./images/github_action.png
  :width: 100%
  :alt: 在 ROS GitHub Actions 中查找渲染后 HTML 文件的步骤

构建所有分支的网站
^^^^^^^^^^^^^^^^^^

如果要构建所有分支的网站，请在 `rolling` 分支上运行 `make multiversion`。
这种方式有两个缺点：

#. multiversion 插件不支持增量构建，因此每次都会重新构建所有内容。
   这可能需要较长时间。

#. 运行 `make multiversion` 时，插件始终会检出 `conf.py` 文件中列出的分支。
   这意味着本地修改不会显示在构建结果中。

如果希望在 multiversion 构建结果中显示本地修改，必须先将修改提交到本地分支。
然后编辑 `conf.py <https://github.com/ros2/ros2_documentation/blob/rolling/conf.py>`_ 文件，将 `smv_branch_whitelist` 变量修改为指向自己的分支。

检查失效链接
^^^^^^^^^^^^

如需检查网站中是否存在失效链接，请运行：

.. code-block:: console

   $ make linkcheck

该命令会检查整个网站中的链接，并将结果输出到屏幕以及 `build/linkcheck` 目录。

.. _spelling-check:

拼写检查
^^^^^^^^

`make spellcheck` 命令会扫描文档文件，并标记拼写错误。
如果检测到错误，请检查工具给出的建议，并根据需要更新 Pull Request。

某些词语（例如技术术语或专有名称）可能会被误判为拼写错误。
如果遇到此类情况，可以将这些词语添加到忽略列表，以避免今后再次触发拼写检查错误。
具体做法是将词语添加到 `codespell_whitelist <https://github.com/ros2/ros2_documentation/blob/{REPOS_FILE_BRANCH}/codespell_whitelist.txt>`_ 文件中，例如：

.. code-block:: text

   empy
   jupyter
   lets
   ws

如果希望添加由 `codespell` 自动应用的自定义拼写修正，可以将规则添加到 `codespell_dictionary <https://github.com/ros2/ros2_documentation/blob/{REPOS_FILE_BRANCH}/codespell_dictionary.txt>`_ 文件中，例如：

.. code-block:: text

   amnet->ament
   colcn->colcon
   rosabg->rosbag
   rosdistroy->rosdistro

可以运行 `make check-dictionaries` 命令检查这些词典。
该命令会检查词典文件中的空行以及行首、行尾空格。
如果检查提示词典存在问题，可以运行 `make sort-dictionaries` 命令。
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
   建议使用类似 `pagename-migration` 的分支名称。

#. 使用 wget 或类似工具将对应的 ROS Wiki 页面下载为 HTML 文件（例如 `wget -O urdf.html https://wiki.ros.org/urdf`）。
   也可以使用 Web 浏览器保存页面的 HTML。

#. 接下来，需要删除下载文件中多余的 HTML 内容。
   使用浏览器的开发者模式，找到 Wiki 页面中第一个有用 HTML 元素的名称。
   在大多数情况下，可以安全删除文件第三行中 `<head>` 标签开始的位置，到第一个 `<h1>` 标签开始之前的所有 HTML 内容。
   如果页面包含目录，第一个有用标签也可能是 `<h2>`。
   类似地，ROS Wiki 还包含一些页脚文本，从 `<div id="pagebottom"></div>` 开始，一直到 `</body></html>` 之前结束，这些内容也可以删除。

#. 运行 PanDoc，将 HTML 文件转换为 reStructuredText。
   以下命令可以将 HTML 文件转换为对应的 reStructuredText 文件：`pandoc -f html -t rst urdf.html > URDF.rst`。

#. 使用 `make html` 命令尝试构建新文档。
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
可以点击顶部面板中的“Terminal”标签打开终端，也可以按 :kbd:\`Ctrl-J\`。

在该终端中可以运行任意命令，例如，运行以下命令即可构建当前分支的网站：

.. code-block:: console

   $ make html

最后，点击右下方面板中的“Go Live”按钮，即可在新的浏览器标签页中打开网站（需要浏览到 `build/html` 文件夹）。

.. image:: images/live_server.png
   :width: 100%
   :alt: Live Server 实时预览

使用 Devcontainer 构建网站
--------------------------

`ROS 2 文档 GitHub 仓库 <https://github.com/ros2/ros2_documentation>`__ 也支持在 Visual Studio Code 中使用 `Devcontainer` 开发环境。
这样无需更换操作系统，就能更方便地构建文档。

在执行以下步骤之前，请参阅 :doc:`../../How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container`，安装 VS Code 和 Docker。

克隆仓库并启动 VS Code：

.. code-block:: console

   $ git clone https://github.com/ros2/ros2_documentation
   $ cd ./ros2_documentation
   $ code .

要使用 `Devcontainer`，需要在 VS Code 扩展市场中安装“Remote Development”扩展（在扩展视图中按 CTRL+SHIFT+X 搜索）。

然后，使用 `View->Command Palette...` 或 `Ctrl+Shift+P` 打开命令面板。
搜索 `Dev Containers: Reopen in Container` 命令并执行。
VS Code 会自动为你构建开发用 Docker 容器。

要构建文档，请在 VS Code 中通过 `View->Terminal` 或 `Ctrl+Shift+` 打开终端，然后选择 `New Terminal`。
在终端中运行以下命令构建文档：

.. code-block:: console

   $ make html

.. image:: images/vscode_devcontainer.png
   :width: 100%
   :alt: VS Code Devcontainer 开发环境

