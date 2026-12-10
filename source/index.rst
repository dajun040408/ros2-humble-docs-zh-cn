.. redirect-from::

  Docs-Guide

ROS 2 文档
===================

.. toctree::
   :titlesonly:
   :maxdepth: 1
   :hidden:

   关于 ROS <About-ROS>
   安装指南 <Installation>
   发行版 <Releases>
   教程 <Tutorials>
   应用指南 <How-To-Guides>
   核心概念 <Concepts>
   联系社区 <Contact>
   ROS 2 项目 <The-ROS2-Project>
   功能包文档 <Package-Docs>
   相关项目 <Related-Projects>
   术语表 <Glossary>
   引用说明 <Citations>


**机器人操作系统（ROS）是一套用于构建机器人应用的软件库和工具。**
从驱动程序、先进算法到强大的开发工具，ROS 提供了机器人项目所需的开源工具。

:ref:`进一步了解 ROS <AboutROS>`

自 2007 年 ROS 项目启动以来，机器人技术和 ROS 社区发生了许多变化。
ROS 2 项目的目标是适应这些变化，在继承 ROS 1 优点的同时改进其不足之处。

**你是否正在查找特定 ROS 功能包（例如 MoveIt、image_proc 或 octomap）的文档？**
请访问 `ROS Index <https://index.ros.org/?search_packages=true#humble>`__，或查看 `按功能包分类的文档索引 <https://docs.ros.org/en/humble/p/>`__。

本站包含 ROS 2 文档。
如果需要查阅 ROS 1 文档，请访问 `ROS Wiki <https://wiki.ros.org>`__。

如果你在工作中使用 ROS 2，请参阅 :doc:`ROS 2 引用说明 <Citations>`，了解如何引用 ROS 2。

开始使用
---------------

* :doc:`安装指南 <Installation>`

  - 首次安装和配置 ROS 2 的说明。

* :doc:`教程 <Tutorials>`

  - 新用户最适合从这里开始学习。
  - 通过动手实践的示例项目，逐步掌握必要技能。

* :doc:`应用指南 <How-To-Guides>`

  - 快速回答“如何……？”这类问题，
    无需完整学习相关 :doc:`教程 <Tutorials>`。

* :doc:`核心概念 <Concepts>`

  - 对 :doc:`教程 <Tutorials>` 中涉及的 ROS 2 核心概念进行较高层次的解释。

* :doc:`联系社区 <Contact>`

  - 获取问题解答或发起技术讨论。


ROS 2 项目
-----------------

如果你关注 ROS 2 项目的发展：

* :doc:`参与贡献 <The-ROS2-Project/Contributing>`

  - 了解为 ROS 2 贡献代码、文档及其他改进时应遵循的最佳实践和工作方法，以及如何将现有 ROS 1 文档迁移到 ROS 2。

* :doc:`发行版 <Releases>`

  - 了解 ROS 2 过去、当前及未来的发行版。

* :doc:`功能状态 <The-ROS2-Project/Features>`

  - 查看当前发行版中各项功能的状态。

* :doc:`功能构想 <The-ROS2-Project/Feature-Ideas>`

  - 查看尚未进入积极开发阶段的功能构想。

* :doc:`路线图 <The-ROS2-Project/Roadmap>`

  - 了解 ROS 2 的计划开发工作。

* :doc:`ROSCon 演讲 <The-ROS2-Project/ROSCon-Content>`

  - 查看 ROS 社区围绕 ROS 2 分享的演讲和报告。

* :doc:`项目治理 <The-ROS2-Project/Governance>`

  - 了解 Open Source Robotics Alliance、ROS 项目管理委员会、官方工作组及即将举行的活动。

* :doc:`推广资料 <The-ROS2-Project/Marketing>`

  - 获取可下载的 ROS 宣传资料。
  - `了解 ROS 商标信息 <https://www.ros.org/blog/media/>`__。

* :doc:`采用 ROS 的组织与项目 <The-ROS2-Project/Adopters>`

  - 了解正在使用 ROS 的组织和项目。

ROS 社区资源
-----------------------

如果你需要帮助、有新的想法，或希望为项目作出贡献，请访问以下 ROS 社区资源。

* `ROS 官方 Zulip 讨论与支持频道 <https://openrobotics.zulipchat.com/>`__（ROS 1、ROS 2）

* `Robotics Stack Exchange（机器人技术社区问答网站） <https://robotics.stackexchange.com/>`__（ROS 1、ROS 2）

  - 更多信息请参阅 :ref:`联系页面 <Using Robotics Stack Exchange>`。

* `Open Robotics Discourse <https://discourse.openrobotics.org/>`__（ROS 1、ROS 2）

  - ROS 社区通用讨论和公告论坛。
  - 更多信息请参阅 :ref:`联系页面 <Using ROS Discourse>`。

* `ROS Index <https://index.ros.org/>`__（ROS 1、ROS 2）

  - ROS 功能包索引列表，相当于 ROS 功能包的 `Python Package Index（PyPI） <https://pypi.org/>`_。
  - 查看某个功能包支持哪些 ROS 发行版。
  - 访问功能包的代码仓库、API 文档或官方网站。
  - 查看功能包的许可证、构建类型、维护者、状态和依赖项。
  - 在 `Robotics Stack Exchange <https://robotics.stackexchange.com/>`__ 上获取功能包的更多信息。

* `ROS 基础设施状态页面 <https://status.openrobotics.org/>`__（ROS 1、ROS 2）

  - 查看 Discourse 或 ROS Build Farm 等 ROS 资源的当前运行状态。

* `ROS 基础设施项目页面 <https://infrastructure.openrobotics.org/>`__（ROS 1、ROS 2）

  - ROS 基础设施项目维护 `ROS Build Farm <https://build.ros2.org/>`__，用于构建 `ROS Index <https://index.ros.org/>`__ 上提供的二进制软件包。
  - 该项目还开发并维护 ROS 常用工具，例如 `Bloom <https://bloom.readthedocs.io/>`__ 和 `Colcon <https://colcon.readthedocs.io/en/released/>`__。

ROS 项目通用资源
-----------------------------

* `机器人技术增强提案（REPs） <https://reps.openrobotics.org/>`__（ROS 1、ROS 2）

  - 提出新设计和约定。

* `ROS Robots <https://robots.ros.org/>`__（ROS 1、ROS 2）

  - 展示社区机器人项目。
  - 提供如何提交机器人项目的说明。

* `ROS Wiki <https://wiki.ros.org/>`__（ROS 1）

  - ROS 1 文档及用户可编辑内容。
  - 至少会持续维护至最后一个 ROS 1 发行版结束生命周期（EOL）。

* `ROS.org <https://www.ros.org/>`__（ROS 1、ROS 2）

  - ROS 1 和 ROS 2 的项目入口网站，提供 ROS 概述及其他 ROS 网站链接。

活动
------

* `ROS 官方 Vimeo 频道 <https://vimeo.com/osrfoundation>`__（ROS 1、ROS 2）

  - 提供 ROSCon 演讲、社区和工作组会议，以及项目演示视频。

* `ROSCon 网站 <https://roscon.ros.org/>`__（ROS 1、ROS 2）

  - ROSCon 是 ROS 年度开发者大会。
  - 该页面还列出 ROSConJP、ROSConFr 等地区性 ROS 活动。

* `Open Source Robotics Foundation 官方活动日历 <https://calendar.google.com/calendar/u/0/embed?src=agf3kajirket8khktupm9go748@group.calendar.google.com&ctz=America/Los_Angeles>`__

  - 该日历用于发布 OSRF 官方活动和工作组会议。

* `Open Source Robotics Foundation 社区活动日历 <https://calendar.google.com/calendar/embed?src=c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0%40group.calendar.google.com&ctz=America%2FLos_Angeles>`__

  - 该日历用于发布非官方 ROS 社区活动。
  - `在此提交活动 <https://bit.ly/OSRFCalendarForm>`__。

其他资源
-------------
* `购买 ROS 官方周边产品 <https://spring.ros.org/>`__

* ROS 社交媒体

  - 在 Twitter 上关注 `@OpenRoboticsOrg <https://twitter.com/OpenRoboticsOrg>`__ 及 `@ROSOrg <https://twitter.com/ROSOrg>`__。
  - `Open Robotics 的 LinkedIn 页面 <https://www.linkedin.com/company/open-source-robotics-foundation>`__。

* 访问 `Open Source Robotics Foundation 网站 <https://www.openrobotics.org/>`__。

  - 可以通过 `DonorBox <https://donorbox.org/support-open-robotics?utm_medium=qrcode&utm_source=qrcode>`__ 向 Open Source Robotics Foundation 捐赠可抵税的慈善款项。

已弃用资源
----------
* `ROS Answers <https://answers.ros.org/questions/>`__（ROS 1、ROS 2）

  - ROS Answers 曾是 ROS 社区问答网站，于 2023 年 8 月停止活跃。
  - 目前 ROS Answers 仅提供只读访问。

* `ROS 2 Docs <https://docs.ros2.org>`_

  - 提供截至 Galactic（含 Galactic）发行版的 API 文档。

* `ROS 2 Design <http://design.ros2.org/>`__

  - 记录 ROS 2 开发早期的设计决策。
  - 新的设计提案应通过 `机器人技术增强提案（REPs） <https://reps.openrobotics.org/>`__ 提交。


.. _rep-index: https://reps.openrobotics.org/
