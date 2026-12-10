使用 VS Code 和 Docker 配置 ROS 2（社区贡献）
==========================================================


.. contents:: 目录
    :depth: 2
    :local:


安装 VS Code 和 Docker
--------------------------


使用 Visual Studio Code 和 Docker 容器，可以在不更换主机操作系统、也不使用虚拟机的情况下运行你需要的 ROS 2 发行版。
通过本教程，你可以配置一个 Docker 容器，供后续 ROS 2 项目使用。


安装 Docker
^^^^^^^^^^^^^^


使用以下命令安装 Docker 并设置正确的用户权限：

.. code-block:: console

    $ sudo apt install docker.io git python3-pip
    $ pip3 install vcstool
    $ echo export PATH=$HOME/.local/bin:$PATH >> ~/.bashrc
    $ source ~/.bashrc
    $ sudo groupadd docker
    $ sudo usermod -aG docker $USER
    $ newgrp docker

现在运行以下命令，检查是否安装成功：

.. code-block:: console

    $ docker run hello-world

如果无法直接运行 hello-world，可能需要先启动 Docker Daemon：

.. code-block:: console

    $ sudo systemctl start docker

安装 VS Code
^^^^^^^^^^^^^^^

使用以下命令安装 VS Code：

.. code-block:: console

    $ sudo apt update
    $ sudo apt install software-properties-common apt-transport-https wget -y
    $ wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
    $ sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
    $ sudo apt install code


在终端中输入 ``code`` 即可启动 VS Code。


安装 Remote Development 扩展
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


在 VS Code 的 Extensions（扩展）视图中（快捷键 ``Ctrl+Shift+X``）搜索并安装 ``Remote Development`` 扩展。


在 Docker 和 VS Code 中配置工作空间
-----------------------------------------

添加 ROS 2 工作空间
^^^^^^^^^^^^^^^^^^^^^^^^


创建一个 ROS 2 工作空间，以便在容器中构建并打开它。例如：

.. code-block:: console

    $ cd ~/
    $ mkdir ws
    $ cd ws
    $ mkdir src

现在，在工作空间根目录下创建 ``.devcontainer`` 文件夹，并在其中添加 ``devcontainer.json`` 和 ``Dockerfile``。
工作空间结构应如下所示：

::

    ws
    ├── .devcontainer
    │   ├── devcontainer.json
    │   └── Dockerfile
    ├── src
        ├── package1
        └── package2


在 VS Code 中使用 ``File -> Open Folder...`` 或快捷键 ``Ctrl+K Ctrl+O``，打开工作空间中的 ``ws`` 文件夹。

根据环境编辑 ``devcontainer.json``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

为了使 Dev Container 正常工作，需要使用正确的用户配置来构建容器。
因此，将以下内容添加到 ``.devcontainer/devcontainer.json``：

.. code-block:: json

    {
        "name": "ROS 2 Development Container",
        "privileged": true,
        "remoteUser": "YOUR_USERNAME",
        "build": {
            "dockerfile": "Dockerfile",
            "args": {
                "USERNAME": "YOUR_USERNAME"
            }
        },
        "workspaceFolder": "/home/ws",
        "workspaceMount": "source=${localWorkspaceFolder},target=/home/ws,type=bind",
        "customizations": {
            "vscode": {
                "extensions":[
                    "ms-vscode.cpptools",
                    "ms-vscode.cpptools-themes",
                    "twxs.cmake",
                    "donjayamanne.python-extension-pack",
                    "eamodio.gitlens",
                    "ms-iot.vscode-ros"
                ]
            }
        },
        "containerEnv": {
            "DISPLAY": "unix:0",
            "ROS_LOCALHOST_ONLY": "1",
            "ROS_DOMAIN_ID": "42"
        },
        "runArgs": [
            "--net=host",
            "--pid=host",
            "--ipc=host",
            "-e", "DISPLAY=${env:DISPLAY}"
        ],
        "mounts": [
           "source=/tmp/.X11-unix,target=/tmp/.X11-unix,type=bind,consistency=cached",
           "source=/dev/dri,target=/dev/dri,type=bind,consistency=cached"
        ],
        "postCreateCommand": "sudo rosdep update && sudo rosdep install --from-paths src --ignore-src -y && sudo chown -R $(whoami) /home/ws/"
    }



使用 ``Ctrl+F`` 打开查找和替换面板。
搜索 ``YOUR_USERNAME``，并将其替换为你的 Linux 用户名。
如果不知道用户名，可以在终端中运行 ``echo $USERNAME`` 查看。


编辑 ``Dockerfile``
^^^^^^^^^^^^^^^^^^^

打开 Dockerfile，并添加以下内容：


.. code-block:: bash

    FROM ros:ROS_DISTRO
    ARG USERNAME=USERNAME
    ARG USER_UID=1000
    ARG USER_GID=$USER_UID

    # 如果容器中已存在该 UID 对应的用户（例如 Ubuntu Noble 中的 ubuntu），则删除该用户
    RUN if id -u $USER_UID ; then userdel `id -un $USER_UID` ; fi

    # 创建用户
    RUN groupadd --gid $USER_GID $USERNAME \
        && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
        #
        # [可选] 添加 sudo 权限。如果连接后不需要安装软件，可以省略此部分。
        && apt-get update \
        && apt-get install -y sudo \
        && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
        && chmod 0440 /etc/sudoers.d/$USERNAME
    RUN apt-get update && apt-get upgrade -y
    RUN apt-get install -y python3-pip
    ENV SHELL /bin/bash

    # ********************************************************
    # * Anything else you want to do like clean up goes here *
    # ********************************************************

    # [可选] 设置默认用户。如果希望继续使用 root 用户，可以省略此部分。
    USER $USERNAME
    CMD ["/bin/bash"]

将 ``ROS_DISTRO`` 替换为希望使用的 ROS 2 基础镜像发行版名称，例如 ``rolling``。


打开并构建开发容器
------------------------------------

使用 ``View -> Command Palette...`` 或快捷键 ``Ctrl+Shift+P`` 打开命令面板。
搜索并执行 ``Dev Containers: Reopen in Container`` 命令。
这将为当前工作空间构建开发用 Docker 容器。
构建需要一些时间，请耐心等待。


测试容器
^^^^^^^^^^^^^^

为了验证配置是否正常，在 VS Code 中通过 ``View -> Terminal`` 打开容器终端，或使用终端面板中的 ``New Terminal``。
在容器终端中执行以下命令：

.. code-block:: console

    $ sudo apt install ros-$ROS_DISTRO-rviz2 -y
    $ source /opt/ros/$ROS_DISTRO/setup.bash
    $ rviz2

.. note:: RViz 可能无法正常显示。
          请使用 ``xhost +local:<USERNAME>`` 允许该用户访问 X Window 系统。
          如果仍然没有弹出窗口，请检查 ``echo $DISPLAY`` 的输出。如果输出为 1，可以运行 ``echo "export DISPLAY=unix:1" >> /etc/bash.bashrc`` 修复，然后再次测试。
          也可以修改 ``devcontainer.json`` 中的 DISPLAY 值，然后重新构建容器。
