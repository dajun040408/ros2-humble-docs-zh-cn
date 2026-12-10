.. redirect-from::

    Source-Control-Best-Practices
    Contributing/Source-Control-Best-Practices

版本控制最佳实践
================

.. contents:: 目录
   :depth: 2
   :local:

简介
----

本页面介绍参与 ROS 2 项目时常见的源代码版本控制注意事项。它不能替代 Git 官方文档，而是侧重 ROS 项目的具体建议，并在适当位置提供外部参考资料。

避免提交生成文件和临时文件
----------------------------

ROS 2 工作空间会生成构建产物，通常不应将这些文件提交到版本控制系统。

生成文件、临时文件和备份文件的来源
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

colcon 工作空间产物
~~~~~~~~~~~~~~~~~~~

常见的工作空间产物包括：

.. code-block:: text

   build/
   install/
   log/

``build/``、``install/`` 和 ``log/`` 目录由 ROS 2 工作空间中的 ``colcon build`` 生成。这些目录通常位于工作空间级别，而不是单个代码仓库内部。

如果这些目录出现在仓库内部（例如误在错误的目录中执行了 ``colcon build``），就不应将它们提交到版本控制系统。

Python 生成文件
~~~~~~~~~~~~~~~

运行 Python 程序时会生成多种临时文件，包括 ``__pycache__/`` 目录，以及以 ``*.pyc``、``*.pyo`` 和 ``*.pyd`` 结尾的文件。这些文件都不应提交到仓库。

IDE 配置文件
~~~~~~~~~~~~

编辑器和 IDE 经常生成项目级或用户级配置文件。

常见示例包括：

.. code-block:: text

   .vscode/
   .idea/

许多 ROS 2 仓库会忽略 ``.vscode/`` 和 ``.idea/`` 等编辑器配置文件。除非仓库明确要求，否则贡献者应避免提交个人编辑器配置。

编辑器临时文件和备份文件
~~~~~~~~~~~~~~~~~~~~~~~~

某些编辑器（例如 Vim）会创建以 ``~`` 结尾的备份文件（例如 ``test.py~``），以及以 ``*.swp``、``*.swo`` 等结尾的临时文件。这些文件不应提交到仓库。

操作系统文件
~~~~~~~~~~~~

操作系统可能会生成元数据文件，例如 macOS 的 ``.DS_Store`` 和 Windows 的 ``Thumbs.db``。这些文件不应提交到仓库。

提交之前，应检查提交中包含的文件，确保没有意外添加生成文件或临时文件。

Gitignore 文件的放置方式
-------------------------

仓库级 ``.gitignore``
^^^^^^^^^^^^^^^^^^^^^

判断某个文件应放入仓库专用的 ``.gitignore``，还是个人全局 ``.gitignore``，可以参考以下原则：

* 如果该文件会出现在每位开发者的计算机上，应将其添加到仓库的 ``.gitignore``。
* 如果文件只与个人开发环境有关，应优先放入全局 ``.gitignore``。
* 如果文件是构建工具生成的通用产物，应检查 ROS 2 仓库是否已有适用的忽略规则。

全局 ``.gitignore``
^^^^^^^^^^^^^^^^^^

全局 ``.gitignore`` 可以帮助避免意外提交与仓库无关的文件，例如操作系统元数据或个人编辑器配置。

Git 支持通过 ``core.excludesfile`` 配置项指定全局排除文件。例如：

.. code-block:: console

   $ git config --global core.excludesfile ~/.gitignore_global

全局忽略文件适合排除仅与开发者本机或编辑器有关、且不应提交到任何仓库的文件。

凭据助手
--------

参与 ROS 2 仓库开发时，通常需要与 GitHub 等 Git 托管服务交互。

SSH 密钥和 Git 凭据助手可以简化身份验证，避免在推送修改或访问远程仓库时反复输入凭据。

本页面不重复介绍具体配置步骤，请参阅 GitHub 和 Git 官方文档，按照推荐方式配置身份验证。

在共享机器人上进行开发
----------------------

在共享机器人或其他远程系统上开发时，绝不要将个人 SSH 私钥复制到该设备上，也不要在远程设备上运行可能缓存私钥并使其他人能够使用私钥的 SSH agent 或凭据助手。

应在个人计算机上运行本地 SSH agent，并使用 ``ssh -A`` 临时将该 agent 转发到远程端。转发 SSH agent 后，远程机器可以使用你的 SSH 密钥，同时也不需要你反复输入 SSH 密钥口令。

如果所有开发者都使用同一个用户账户登录远程机器，其他人就可能复用已转发的 agent。因此，应尽可能缩短处于 ``ssh -A`` 会话中的时间。

有关配置说明，请参阅 Git 官方 SSH 文档。

如果远程机器可信，也可以为其配置只读部署密钥或部署令牌，使其能够访问你的私有仓库。如果需要从该机器推送修改，请使用前面介绍的 SSH agent 转发方式。

其他资源
--------

* `Git 忽略文件文档 <https://git-scm.com/docs/gitignore>`_
* `GitHub gitignore 模板 <https://github.com/github/gitignore>`_
* `GitHub SSH 文档 <https://docs.github.com/en/authentication/connecting-to-github-with-ssh>`_
* `Git 凭据存储文档 <https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage>`_

ROS 2 示例仓库中的 ``.gitignore`` 文件包括：

* `rclcpp <https://github.com/ros2/rclcpp/blob/rolling/.gitignore>`_（精简示例）
* `rviz <https://github.com/ros2/rviz/blob/rolling/.gitignore>`_（较为完整的示例）
* `message_filters <https://github.com/ros2/message_filters/blob/rolling/.gitignore>`_（包含较多规则的示例）
