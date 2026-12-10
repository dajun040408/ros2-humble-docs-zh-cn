.. redirect-from::

    Deploying-ROS2-on-IBM-Cloud
    Tutorials/Deploying-ROS-2-on-IBM-Cloud

在 IBM Cloud Kubernetes 上部署 ROS 2（社区贡献）
=========================================================


.. contents:: 目录
   :depth: 3
   :local:

简介
-----

本文介绍如何使用 Docker 文件在 IBM Cloud 上运行 ROS 2。
首先简要介绍 Docker 镜像及其在本地的运行方式，然后介绍 IBM Cloud，以及如何在该平台上部署容器。
随后介绍如何将 GitHub 上自己的 ROS 2 自定义功能包用于 IBM Cloud。
最后演示如何在 IBM Cloud 上创建集群、使用 Kubernetes，并将 Docker 镜像部署到集群中。
原始内容发布于 `示例仓库 <https://github.com/mm-nasr/ros2_ibmcloud>`__ 和 `相关文章 <https://medium.com/@mahmoud-nasr/running-ros2-on-ibm-cloud-1b1284cbd487>`__。

在 IBM Cloud 上运行 ROS 2
------------------

本教程将演示如何在 IBM Cloud 上集成并运行 ROS 2，
以及如何在其中使用自定义功能包。

ROS 2 是新一代 ROS 框架，能够更灵活地控制多机器人编队。
随着云计算技术的发展，云机器人正变得越来越重要。
In this tutorial, we will go through a short introduction on running 在 IBM Cloud 上运行 ROS 2.
完成本教程后，你将能够创建自己的 ROS 2 功能包，
并使用 Docker 文件将其部署到云端。

以下步骤假设你使用 Linux，相关操作已在
Ubuntu 18.04（Bionic Beaver）上测试。

步骤 1：准备系统
-------------------------------

在介绍具体流程之前，首先确认所需软件均已正确安装。
我们会提供相应的软件安装来源，并重点说明本示例涉及的配置。

a) 什么是 Docker 文件？
^^^^^^^^^^^^^^^^^^^^^^

Docker 容器可以独立于主机系统运行，
因此你可以配置并运行多个不同的
项目，而不会让它们相互影响。
你甚至可以在同一台计算机上运行不同版本的 Linux，而无需使用虚拟机。
Docker 容器能够节省存储空间，并且只在运行时占用系统资源。
此外，Docker 容器具有良好的通用性和可移植性。
容器中包含独立运行所需的全部依赖，
这意味着你可以为特定系统或服务轻松使用 Docker 文件，
而无需执行繁琐的配置步骤。

准备好了吗？
首先按照 `Docker 安装指南 <https://docs.docker.com/get-docker/>`__ 在系统中安装 Docker。
按照该指南完成安装后，应已进行基本检查，以确认 Docker 配置正常。
这里再运行一次使用 hello-world 镜像的命令，以进一步验证安装：

.. code-block:: console

   $ sudo docker run hello-world
   Hello from Docker!
   This message shows that your installation appears to be working correctly.

   To generate this message, Docker took the following steps:
    1. The Docker client contacted the Docker daemon.
    2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
       (amd64)
    3. The Docker daemon created a new container from that image which runs the
       executable that produces the output you are currently reading.
    4. The Docker daemon streamed that output to the Docker client, which sent it
       to your terminal.

   To try something more ambitious, you can run an Ubuntu container with:
    $ docker run -it ubuntu bash

   Share images, automate workflows, and more with a free Docker ID:
    https://hub.docker.com/

   For more examples and ideas, visit:
    https://docs.docker.com/get-started/

b) ROS 2 镜像
^^^^^^^^^^^^^^

ROS
`announced <https://discourse.openrobotics.org/t/announcing-official-docker-images-for-ros2/7381/2>`__
于 2019 年 1 月宣布为多个 ROS 发行版提供官方 Docker 镜像。
有关 ROS 2 Docker 镜像的详细使用说明，请参阅
`此处 <https://hub.docker.com/_/ros/>`__.

这里不再展开介绍，直接开始创建本地 ROS 2 Docker 镜像。我们将

我们将自行编写 Dockerfile，而不是直接使用
现成镜像，因为后续在 IBM Cloud 上部署时也需要采用这种方式。
首先，创建一个新目录，用于存放 Dockerfile 以及后续需要的
其他文件，然后进入该目录。
使用你喜欢的文本编辑器，新建一个名为 *Dockerfile* 的文件（请确保
文件名完全正确）：

.. code-block:: console

   $ mkdir ~/ros2_docker

   $ cd ~/ros2_docker

   $ $EDITOR Dockerfile

将以下内容写入 *Dockerfile* 并保存（也可以在
`此处 <https://github.com/mm-nasr/ros2_ibmcloud/blob/main/dockers/ros2_basic/Dockerfile>`__):

.. code-block:: bash

   FROM ros:foxy

   # install ros package
   RUN apt-get update && apt-get install -y \
         ros-${ROS_DISTRO}-demo-nodes-cpp \
         ros-${ROS_DISTRO}-demo-nodes-py && \
       rm -rf /var/lib/apt/lists/* && mkdir /ros2_home

   WORKDIR /ros2_home

   # launch ros package
   CMD ["ros2", "launch", "demo_nodes_cpp", "talker_listener.launch.py"]

- **FROM**：基于 ``ros:foxy`` Docker 镜像创建一个镜像层。
- **RUN**：通过在容器中安装 vim 并创建
  ``/ros2_home`` 目录来构建容器。
-  **WORKDIR**: informs the container w此处 the working directory should


当然，你可以更换 ROS 发行版（此处使用的是 *foxy*），
此处) or change the directory name.
上述 Dockerfile 配置了 ROS Foxy，并安装 C++ 和 Python 演示节点。
随后启动一个 launch 文件，同时运行 talker 和 listener 节点。
稍后会看到实际运行效果，其工作方式与 ROS 教程中的
发布者—订阅者示例非常相似： `ROS
wiki <https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29>`__

现在可以构建 Docker 镜像，并在其中运行 ROS 2（整个过程就是这么简单）。

**注意：** 如果由于权限不足或出现
*permission denied* 错误而无法执行，请尝试使用 *sudo* 权限运行命令：

.. code-block:: console

   $ docker build .

   执行 Dockerfile 中的指令时会输出多行日志，最后应看到类似以下内容：

   Successfully built 0dc6ce7cb487

你得到的镜像 ID 很可能与 *0dc6ce7cb487* 不同，请记录该 ID，
it and copy it somew此处 for reference.
之后也可以使用以下命令查看
系统中已有的 Docker 镜像：

.. code-block:: console

   $ sudo docker ps -as

现在运行该 Docker 镜像：

.. code-block:: console

   $ docker run -it 0dc6ce7cb487
   [INFO] [launch]: All log files can be found below /root/.ros/log/2020-10-28-02-41-45-177546-0b5d9ed123be-1
   [INFO] [launch]: Default logging verbosity is set to INFO
   [INFO] [talker-1]: process started with pid [28]
   [INFO] [listener-2]: process started with pid [30]
   [talker-1] [INFO] [1603852907.249886590] [talker]: Publishing: 'Hello World: 1'
   [listener-2] [INFO] [1603852907.250964490] [listener]: I heard: [Hello World: 1]
   [talker-1] [INFO] [1603852908.249786312] [talker]: Publishing: 'Hello World: 2'
   [listener-2] [INFO] [1603852908.250453386] [listener]: I heard: [Hello World: 2]
   [talker-1] [INFO] [1603852909.249882257] [talker]: Publishing: 'Hello World: 3'
   [listener-2] [INFO] [1603852909.250536089] [listener]: I heard: [Hello World: 3]
   [talker-1] [INFO] [1603852910.249845718] [talker]: Publishing: 'Hello World: 4'
   [listener-2] [INFO] [1603852910.250509355] [listener]: I heard: [Hello World: 4]
   [talker-1] [INFO] [1603852911.249506058] [talker]: Publishing: 'Hello World: 5'
   [listener-2] [INFO] [1603852911.250152324] [listener]: I heard: [Hello World: 5]
   [talker-1] [INFO] [1603852912.249556670] [talker]: Publishing: 'Hello World: 6'
   [listener-2] [INFO] [1603852912.250212678] [listener]: I heard: [Hello World: 6]

如果运行正常，你应该会看到类似上述内容的输出。
As can be seen, t此处 are two ROS nodes (a publisher and a
订阅者）正在运行，其输出通过 ROS INFO 日志显示。

步骤 2：在 IBM Cloud 上运行镜像
--------------------------------------

以下步骤假设你已经拥有 IBM Cloud 账户，并且已安装
ibmcloud CLI。
如果尚未安装，请参阅
`link <https://cloud.ibm.com/docs/cli/reference/ibmcloud/download_cli.html>`__
并先完成安装。

还需要确认已安装 IBM Cloud Container Registry 的 CLI 插件，
运行以下命令进行安装：

.. code-block:: console

   $ ibmcloud plugin install container-registry

然后在终端中登录 IBM Cloud 账户：

.. code-block:: console

   $ ibmcloud login --sso

From 此处, let's create a container registry name-space.
请使用唯一且能够说明用途的名称。
本示例使用的名称是 *ros2nasr*。

.. code-block:: console

   $ ibmcloud cr namespace-add ros2nasr

IBM Cloud 提供了许多便捷命令，可以帮助我们快速将容器部署到云端。
下面的命令会构建容器，并将其标记为 **ros2foxy**，版本号为 **1**。
请使用刚刚创建的正确仓库名称；容器名称也可以根据需要修改。
命令末尾的 ``.`` 表示 *Dockerfile* 位于当前目录（这一点很重要）。如果文件不在当前目录，
请将其替换为 Dockerfile 所在目录的路径。

.. code-block:: console

   $ ibmcloud cr build --tag registry.bluemix.net/ros2nasr/ros2foxy:1 .

现在可以运行以下命令，确认容器已经推送到
刚才创建的镜像仓库：

.. code-block:: console

   $ ibmcloud cr image-list
   Listing images...

   REPOSITORY               TAG   DIGEST         NAMESPACE   CREATED         SIZE     SECURITY STATUS
   us.icr.io/ros2nasr/ros2foxy   1     031be29301e6   ros2nasr    36 seconds ago   120 MB   No Issues

   OK

接下来，需要登录镜像仓库，才能运行 Docker 镜像。
同样，如果遇到 *permission denied* 错误，请使用 sudo 权限执行命令。
然后按照下面的示例运行 Docker 镜像。

.. code-block:: console

   $ ibmcloud cr login
   Logging in to 'registry.ng.bluemix.net'...
   Logged in to 'registry.ng.bluemix.net'.
   Logging in to 'us.icr.io'...
   Logged in to 'us.icr.io'.

   OK

   $ docker run -v -it registry.ng.bluemix.net/ros2nasr/ros2foxy:1

W此处 *ros2nasr* is the name of the registry you created and
*ros2foxy:1* 是 Docker 镜像的标签和版本号，正如前面
所述。

现在应该可以看到 Docker 镜像正常运行，并输出与
在本地计算机运行时类似的内容。

步骤 3：使用自定义 ROS 2 功能包
-----------------------------------

至此，我们已经打通了完整流程：从创建 Dockerfile，到将镜像部署到 IBM Cloud 并确认其正常运行。
但是，如果我们想使用自己或他人创建的一组自定义功能包，该怎么办？

这取决于 Dockerfile 的配置方式。
我们使用 ROS 2 提供的 `此处 <https://hub.docker.com/_/ros/>`__.
示例。新建一个目录并创建 Dockerfile（也可以覆盖现有文件），然后写入以下内容（也可以下载该文件：
`此处 <https://github.com/mm-nasr/ros2_ibmcloud/blob/main/dockers/git_pkgs_docker/Dockerfile>`__)

.. code-block:: bash

   ARG FROM_IMAGE=ros:foxy
   ARG OVERLAY_WS=/opt/ros/overlay_ws

   # multi-stage for caching
   FROM $FROM_IMAGE AS cacher

   # clone overlay source
   ARG OVERLAY_WS
   WORKDIR $OVERLAY_WS/src
   RUN echo "\
   repositories: \n\
     ros2/demos: \n\
       type: git \n\
       url: https://github.com/ros2/demos.git \n\
       version: ${ROS_DISTRO} \n\
   " > ../overlay.repos
   RUN vcs import ./ < ../overlay.repos

   # copy manifests for caching
   WORKDIR /opt
   RUN mkdir -p /tmp/opt && \
       find ./ -name "package.xml" | \
         xargs cp --parents -t /tmp/opt && \
       find ./ -name "COLCON_IGNORE" | \
         xargs cp --parents -t /tmp/opt || true

   # multi-stage for building
   FROM $FROM_IMAGE AS builder

   # install overlay dependencies
   ARG OVERLAY_WS
   WORKDIR $OVERLAY_WS
   COPY --from=cacher /tmp/$OVERLAY_WS/src ./src
   RUN . /opt/ros/$ROS_DISTRO/setup.sh && \
       apt-get update && rosdep install -y \
         --from-paths \
           src/ros2/demos/demo_nodes_cpp \
           src/ros2/demos/demo_nodes_py \
         --ignore-src \
       && rm -rf /var/lib/apt/lists/*

   # build overlay source
   COPY --from=cacher $OVERLAY_WS/src ./src
   ARG OVERLAY_MIXINS="release"
   RUN . /opt/ros/$ROS_DISTRO/setup.sh && \
       colcon build \
         --packages-select \
           demo_nodes_cpp \
           demo_nodes_py \
         --mixin $OVERLAY_MIXINS

   # source entrypoint setup
   ENV OVERLAY_WS $OVERLAY_WS
   RUN sed --in-place --expression \
         '$isource "$OVERLAY_WS/install/setup.bash"' \
         /ros_entrypoint.sh

   # run launch file
   CMD ["ros2", "launch", "demo_nodes_cpp", "talker_listener.launch.py"]

通过查看上述内容，可以将从 GitHub 获取的自定义功能包添加到镜像中，
整个过程分为四个步骤：

1. 创建 overlay 工作空间，并从 GitHub 克隆自定义功能包：

.. code-block:: bash

   ARG OVERLAY_WS
   WORKDIR $OVERLAY_WS/src
   RUN echo "\
   repositories: \n\
     ros2/demos: \n\
       type: git \n\
       url: https://github.com/ros2/demos.git \n\
       version: ${ROS_DISTRO} \n\
   " > ../overlay.repos
   RUN vcs import ./ < ../overlay.repos

2. 使用 rosdep 安装功能包依赖项

.. code-block:: bash

   # install overlay dependencies
   ARG OVERLAY_WS
   WORKDIR $OVERLAY_WS
   COPY --from=cacher /tmp/$OVERLAY_WS/src ./src
   RUN . /opt/ros/$ROS_DISTRO/setup.sh && \
       apt-get update && rosdep install -y \
         --from-paths \
           src/ros2/demos/demo_nodes_cpp \
           src/ros2/demos/demo_nodes_py \
         --ignore-src \
       && rm -rf /var/lib/apt/lists/*

3. 只构建*需要的*功能包

.. code-block:: bash

   # build overlay source
   COPY --from=cacher $OVERLAY_WS/src ./src
   ARG OVERLAY_MIXINS="release"
   RUN . /opt/ros/$ROS_DISTRO/setup.sh && \
       colcon build \
         --packages-select \
           demo_nodes_cpp \
           demo_nodes_py \
         --mixin $OVERLAY_MIXINS

4. 运行 launch 文件

.. code-block:: bash

   # run launch file
   CMD ["ros2", "launch", "demo_nodes_cpp", "talker_listener.launch.py"]

同样，你也可以更换要使用的功能包、安装相应依赖，
然后运行这些功能包。

**回到 IBM Cloud**

使用这个 Dockerfile，可以按照前面相同的步骤将镜像部署到 IBM Cloud。
由于镜像仓库已经创建，而且我们也已登录 IBM Cloud，因此可以直接构建新的 Dockerfile。
注意，这里保留了相同的镜像标签，但修改了版本号。这样就可以更新之前创建的 Docker 镜像。
（如果需要，也可以创建一个全新的镜像。）

.. code-block:: console

   $ ibmcloud cr build --tag registry.bluemix.net/ros2nasr/ros2foxy:2 .

接着，确认已登录镜像仓库，然后运行新的 Docker
镜像：

.. code-block:: console

   $ ibmcloud cr login
   Logging in to 'registry.ng.bluemix.net'...
   Logged in to 'registry.ng.bluemix.net'.
   Logging in to 'us.icr.io'...
   Logged in to 'us.icr.io'.

   OK

   $ docker run -v -it registry.ng.bluemix.net/ros2nasr/ros2foxy:2

你应该再次看到类似的运行输出。
However, this time we did it through custom packages from github, which allows us to utilize our personally created packages for 在 IBM Cloud 上运行 ROS 2.

补充：删除 Docker 镜像
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

如果需要从 IBM Cloud 中删除一个或多个指定 Docker 镜像，
可以按照以下步骤操作。

1. 列出所有镜像，找到镜像名称与
   *IMAGE* 名称相同的镜像，例如
   本示例中的 *registry.ng.bluemix.net/ros2nasr/ros2foxy:2*。
   然后使用对应的 *NAMES* 删除它们。

.. code-block:: console

   $ docker rm your_docker_NAMES

2. 使用 Docker 镜像的 *IMAGE* 名称，从 IBM Cloud 中删除该镜像。

.. code-block:: console

   $ docker rmi registry.ng.bluemix.net/ros2nasr/ros2foxy:2

步骤 4：使用 Kubernetes
-------------------

a) 创建集群
^^^^^^^^^^^^^^^^^^^^^^^

通过 IBM Cloud 控制台创建集群。
具体说明请参阅 `此处 <https://cloud.ibm.com/docs/containers?topic=containers-clusters#clusters_ui>`__.
下面列出本示例使用的设置。
这些设置仅供参考，你可以根据需要进行修改。
但请确保理解每项选择可能带来的影响：

1. 计划：*Standard*

2. 编排服务：*Kubernetes v1.18.10*

3. 基础设施：*Classic*

4. 位置：

- 资源组：*Default*

- 地理区域：*North America*（可根据需要更改）

- 可用性：*Single zone*
  （可以更改此设置，但请先查阅 IBM Cloud 文档，了解选择带来的影响。）

- 工作节点区域：*Toronto 01*（请选择地理位置上
  距离你最近的区域）

5. 工作节点池：

- 虚拟机类型：共享型，Ubuntu 18

- 内存：16 GB

- 每个区域的工作节点数：*1*

6. 主服务端点：*同时启用私有端点和公共端点*

7. 资源详细信息（可灵活设置）：

- 集群名称：*mycluster-tor01-rosibm*

- 标签：*version:1*

创建集群后，页面会显示如何配置 CLI 工具以及如何访问集群。
请按照页面说明操作（也可以参阅 `此处 <https://github.com/mm-nasr/ros2_ibmcloud/blob/main/Kubernetes-Cluster-Set-up.md>`__)
并等待进度条显示你创建的工作节点
已就绪，即集群名称旁显示 *Normal*。
也可以从 IBM Cloud 控制台的 Kubernetes 页面进入该界面。

b) 部署 Docker 镜像（终于到了这一步！）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. 使用你喜欢的文本编辑器创建名为
*ros2-deployment.yaml* 的部署配置 YAML 文件，并写入
以下内容：

.. code-block:: bash

   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: <deployment>
   spec:
     replicas: <number_of_replicas>
     selector:
       matchLabels:
         app: <app_name>
     template:
       metadata:
         labels:
           app: <app_name>
       spec:
         containers:
         - name: <app_name>
           镜像： <region>.icr.io/<namespace>/<image>:<tag>

请按照
`此处 <https://cloud.ibm.com/docs/containers?topic=containers-images#namespace>`__.
本示例中的文件内容如下：

.. code-block:: bash

   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: ros2-deployment
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: ros2-ibmcloud
     template:
       metadata:
         labels:
           app: ros2-ibmcloud
       spec:
         containers:
         - name: ros2-ibmcloud
           镜像： us.icr.io/ros2nasr/ros2foxy:2

使用以下命令部署该文件：

.. code-block:: console

   $ kubectl apply -f ros2-deployment.yaml
   deployment.apps/ros2-deployment created

现在，Docker 镜像已经成功部署到集群中！

步骤 5：通过 CLI 操作 Docker 镜像
---------------------------------------

1. 通过 IBM Cloud 控制台进入 Kubernetes 集群。

2. 单击页面右上角的 *Kubernetes dashboard*。

现在可以查看集群中的各类
参数，以及 CPU 和内存使用情况。

3. 进入 *Pods* 页面，单击你的部署项。

4. 单击右上角的 *Exec into pod*。

现在你已经进入 Docker 容器！
可以根据需要加载工作空间环境，然后运行 ROS 2。
例如：

.. code-block:: console

   root@ros2-deployment-xxxxxxxx:/opt/ros/overlay_ws# . install/setup.sh
   root@ros2-deployment-xxxxxxxx:/opt/ros/overlay_ws# ros2 launch demo_nodes_cpp talker_listener.launch.py

总结
---------------

至此，你已经掌握了如何使用 GitHub 上的 ROS 2 功能包创建自己的 Docker 镜像。
稍作修改后，也可以使用本地 ROS 2 功能包。
这部分内容可以留待另一篇文章介绍。
不过，建议查看以下 `Dockerfile <https://github.com/mm-nasr/ros2_ibmcloud/tree/main/dockers/local_pkgs_docker>`__ 该 Dockerfile 使用 demos 仓库的本地副本。
同样，你也可以使用自己的本地功能包。
