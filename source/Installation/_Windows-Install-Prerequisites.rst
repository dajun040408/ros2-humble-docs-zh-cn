安装前置条件
------------------------

安装 Chocolatey
^^^^^^^^^^^^^^^^^^

Chocolatey 是 Windows 的软件包管理器。请按照其安装说明进行安装：

https://chocolatey.org/install

后续将使用 Chocolatey 安装其他开发工具。

安装 Python
^^^^^^^^^^^^^^

打开命令提示符，通过 Chocolatey 安装 Python：

.. code-block:: bash

   choco install -y python --version 3.8.3

.. note::

   Chocolatey 会将 Python 安装到 ``C:\Python38``，后续安装步骤默认 Python 位于此目录。
   如果你将 Python 安装到了其他位置，必须将其复制或链接到该目录。

安装 Visual C++ Redistributables
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

打开命令提示符，通过 Chocolatey 安装 Visual C++ 运行库：

.. code-block:: bash

   choco install -y vcredist2013 vcredist140

安装 OpenSSL
^^^^^^^^^^^^^^

打开命令提示符，通过 Chocolatey 安装 OpenSSL：

.. code-block:: bash

  choco install -y openssl --version 1.1.1.2100

该命令会设置一个在不同会话之间持续有效的环境变量：

.. code-block:: bash

   setx /m OPENSSL_CONF "C:\Program Files\OpenSSL-Win64\bin\openssl.cfg"

你还需要将 OpenSSL-Win64 的 bin 目录添加到 PATH。操作方法：点击 Windows 图标，搜索“环境变量”，然后点击“编辑系统环境变量”。在打开的对话框中，点击“环境变量”，在下方窗格中选择“Path”，点击“编辑”，再添加以下路径：

* ``C:\Program Files\OpenSSL-Win64\bin\``

安装 Visual Studio
^^^^^^^^^^^^^^^^^^^^^

安装 Visual Studio 2019。

如果你已经安装了付费版本的 Visual Studio 2019（Professional 或 Enterprise），可以跳过此步骤。

Microsoft 提供免费的 Visual Studio 2019 Community 版本，可用于构建使用 ROS 2 的应用程序。`可以通过此链接直接下载安装程序。 <https://aka.ms/vs/16/release/vs_community.exe>`_

确保已安装 Visual C++ 功能。

最简单的确认方式是在安装过程中选择 ``Desktop development with C++`` 工作负载。

   .. image:: /Installation/images/windows-vs-studio-install.png

请确保未安装 C++ CMake 工具：在待安装组件列表中取消选择这些工具。

安装 OpenCV
^^^^^^^^^^^^^^

部分示例需要安装 OpenCV。

可以从 `此处 <https://github.com/ros2/ros2/releases/download/opencv-archives/opencv-3.4.6-vc16.VS2019.zip>`__ 下载预编译的 OpenCV ``3.4.6``。

假设你将其解压到了 ``C:\opencv``，请在命令提示符中执行以下命令（需要管理员权限）：

.. code-block:: bash

   setx /m OpenCV_DIR C:\opencv

由于使用的是预编译的 ROS 版本，因此必须告知 ROS 在哪里查找 OpenCV 库。需要将 ``C:\opencv\x64\vc16\bin`` 添加到 ``PATH`` 环境变量中。

安装依赖项
^^^^^^^^^^^^^^^^^^^^

Chocolatey 软件包数据库中没有提供少数依赖项。为简化手动安装过程，我们提供了所需的 Chocolatey 软件包。

由于部分 Chocolatey 软件包依赖 CMake，因此先安装 CMake：

.. code-block:: bash

   choco install -y cmake

你需要将 CMake 的 bin 目录 ``C:\Program Files\CMake\bin`` 添加到 PATH。

请从此 `GitHub 仓库 <https://github.com/ros2/choco-packages/releases/latest>`__ 下载以下软件包：

* ``asio.1.12.1.nupkg``
* ``bullet.3.17.nupkg``
* ``cunit.2.1.3.nupkg``
* ``eigen.3.3.4.nupkg``
* ``tinyxml-usestl.2.6.2.nupkg``
* ``tinyxml2.6.0.0.nupkg``

下载完成后，打开管理员权限的命令行窗口并执行：

.. code-block:: bash

   choco install -y -s <PATH\TO\DOWNLOADS\> asio cunit eigen tinyxml-usestl tinyxml2 bullet

请将 ``<PATH\TO\DOWNLOADS>`` 替换为你下载这些软件包的文件夹路径。

首先升级 pip 和 setuptools：

.. code-block:: bash

   python -m pip install -U pip setuptools==59.6.0

然后安装其他 Python 依赖项：

.. code-block:: bash

   python -m pip install -U catkin_pkg cryptography empy==3.3.4 importlib-metadata lark==1.1.1 lxml matplotlib netifaces numpy opencv-python PyQt5 pillow psutil pycairo pydot pyparsing==2.4.7 pyyaml rosdistro

安装 Qt5
^^^^^^^^^^^

从 Qt 网站下载 `5.12.X 离线安装程序 <https://www.qt.io/offline-installers>`_ 并运行安装程序。

确保在 ``Qt`` -> ``Qt 5.12.12`` 目录树下选择 ``MSVC 2017 64-bit`` 组件。

最后，在管理员权限的 ``cmd.exe`` 窗口中设置以下环境变量。下面的命令假设 Qt 安装在默认目录 ``C:\Qt``：

.. code-block:: bash

   setx /m Qt5_DIR C:\Qt\Qt5.12.12\5.12.12\msvc2017_64
   setx /m QT_QPA_PLATFORM_PLUGIN_PATH C:\Qt\Qt5.12.12\5.12.12\msvc2017_64\plugins\platforms

.. note::

   该路径可能会因安装的 MSVC 版本、Qt 安装目录以及 Qt 版本不同而变化。

RQt 依赖项
^^^^^^^^^^^^^^^^

要运行 rqt_graph，需要先 `下载 <https://graphviz.gitlab.io/_pages/Download/Download_windows.html>`__ 并安装 `Graphviz <https://graphviz.gitlab.io/>`__。

安装程序会询问是否将 Graphviz 添加到 PATH，请选择添加到当前用户或所有用户。