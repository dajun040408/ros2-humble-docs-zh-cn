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


**The Robot Operating System (ROS) is a set of software libraries and tools for building robot applications.**
从驱动程序、先进算法到强大的开发工具，ROS 提供了机器人项目所需的开源工具。

:ref:`Learn more about ROS <AboutROS>`

自 2007 年 ROS 项目启动以来，机器人技术和 ROS 社区发生了许多变化。
ROS 2 项目的目标是适应这些变化，在继承 ROS 1 优点的同时改进其不足之处。

**Are you looking for documentation for a particular ROS package like MoveIt, image_proc, or octomap?**
请访问 `ROS Index <https://index.ros.org/?search_packages=true#humble>`__，或查看 `按功能包分类的文档索引 <https://docs.ros.org/en/humble/p/>`__。

本站包含 ROS 2 文档。
如果需要查阅 ROS 1 文档，请访问 `ROS Wiki <https://wiki.ros.org>`__。

如果你在工作中使用 ROS 2，请参阅 :doc:`ROS 2 引用说明 <Citations>`，了解如何引用 ROS 2。

开始使用
---------------

* :doc:`Installation <Installation>`

  - 首次安装和配置 ROS 2 的说明。

* :doc:`Tutorials <Tutorials>`

  - 新用户最适合从这里开始学习。
  - 通过动手实践的示例项目，逐步掌握必要技能。

* :doc:`How-To-Guides`

  - 快速回答“如何……？”这类问题，
    无需完整学习相关 :doc:`教程 <Tutorials>`。

* :doc:`Concepts <Concepts>`

  - 对 :doc:`教程 <Tutorials>` 中涉及的 ROS 2 核心概念进行较高层次的解释。

* :doc:`Contact <Contact>`

  - 获取问题解答或发起技术讨论。


ROS 2 项目
-----------------

如果你关注 ROS 2 项目的发展：

* :doc:`Contributing <The-ROS2-Project/Contributing>`

  - 了解为 ROS 2 贡献代码、文档及其他改进时应遵循的最佳实践和工作方法，以及如何将现有 ROS 1 文档迁移到 ROS 2。

* :doc:`Distributions <Releases>`

  - 了解 ROS 2 过去、当前及未来的发行版。

* :doc:`Features Status <The-ROS2-Project/Features>`

  - 查看当前发行版中各项功能的状态。

* :doc:`Feature Ideas <The-ROS2-Project/Feature-Ideas>`

  - 查看尚未进入积极开发阶段的功能构想。

* :doc:`Roadmap <The-ROS2-Project/Roadmap>`

  - 了解 ROS 2 的计划开发工作。

* :doc:`ROSCon Talks <The-ROS2-Project/ROSCon-Content>`

  - 查看 ROS 社区围绕 ROS 2 分享的演讲和报告。

* :doc:`Project Governance <The-ROS2-Project/Governance>`

  - 了解 Open Source Robotics Alliance、ROS 项目管理委员会、官方工作组及即将举行的活动。

* :doc:`Marketing <The-ROS2-Project/Marketing>`

  - 获取可下载的 ROS 宣传资料。
  - `了解 ROS 商标信息 <https://www.ros.org/blog/media/>`__。

* :doc:`Adopters <The-ROS2-Project/Adopters>`

  - 了解正在使用 ROS 的组织和项目。

ROS 社区资源
-----------------------

如果你需要帮助、有新的想法，或希望为项目作出贡献，请访问以下 ROS 社区资源。

* `ROS 官方 Zulip 讨论与支持频道 <https://openrobotics.zulipchat.com/>`__（ROS 1、ROS 2）

* `Robotics Stack Exchange（机器人技术社区问答网站） <https://robotics.stackexchange.com/>`__（ROS 1、ROS 2）

  - See :ref:`Contact Page <Using Robotics Stack Exchange>` for more information

* `Open Robotics Discourse <https://discourse.openrobotics.org/>`__（ROS 1、ROS 2）

  - Forum for general discussions and announcements for the ROS community
  - See the :ref:`Contact Page <Using ROS Discourse>` for more information

* `ROS Index <https://index.ros.org/>`__（ROS 1、ROS 2）

  - Indexed list of all packages (i.e. `Python Package Index (PyPI) <https://pypi.org/>`_ for ROS packages)
  - See which ROS distributions a package supports
  - Link to a package's repository, API documentation, or website
  - Inspect a package's license, build type, maintainers, status, and dependencies
  - Get more info for a package on `Robotics Stack Exchange <https://robotics.stackexchange.com/>`__

* `ROS 基础设施状态页面 <https://status.openrobotics.org/>`__（ROS 1、ROS 2）

  - Check the current status of ROS resources like Discourse or the ROS build farm.

* `ROS 基础设施项目页面 <https://infrastructure.openrobotics.org/>`__（ROS 1、ROS 2）

  - The ROS Infrastructure Project maintains the `ROS Build Farm <https://build.ros2.org/>`__ which builds the binary packages available on `ROS Index <https://index.ros.org/>`__.
  - The ROS Infrastructure Project also develops and maintains tools commonly associated with ROS like `Bloom <https://bloom.readthedocs.io/>`__ and `Colcon <https://colcon.readthedocs.io/en/released/>`__.

ROS 项目通用资源
-----------------------------

* `机器人技术增强提案（REPs） <https://reps.openrobotics.org/>`__（ROS 1、ROS 2）

  - Proposals for new designs and conventions

* `ROS Robots <https://robots.ros.org/>`__（ROS 1、ROS 2）

  - Showcases robots projects from the community
  - Instructions on how to contribute a robot

* `ROS Wiki <https://wiki.ros.org/>`__（ROS 1）

  - ROS 1 documentation and user modifiable content
  - Active until at least the last ROS 1 distribution is EOL

* `ROS.org <https://www.ros.org/>`__（ROS 1、ROS 2）

  - ROS 1 and ROS 2 product landing page, with high-level description of ROS and links to other ROS sites

活动
------

* `ROS 官方 Vimeo 频道 <https://vimeo.com/osrfoundation>`__（ROS 1、ROS 2）

  - Videos of ROSCon Talks, community and working group meetings, and project demos.

* `ROSCon 网站 <https://roscon.ros.org/>`__（ROS 1、ROS 2）

  - ROSCon is our annual ROS developer conference.
  - This page also lists regional ROS events like ROSConJP and ROSConFr.

* `Open Source Robotics Foundation 官方活动日历 <https://calendar.google.com/calendar/u/0/embed?src=agf3kajirket8khktupm9go748@group.calendar.google.com&ctz=America/Los_Angeles>`__

  - This calendar is for official OSRF Events and working group meetings.

* `Open Source Robotics Foundation 社区活动日历 <https://calendar.google.com/calendar/embed?src=c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0%40group.calendar.google.com&ctz=America%2FLos_Angeles>`__

  - This calendar is for unofficial ROS community events.
  - `Submit your events here <https://bit.ly/OSRFCalendarForm>`__.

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

  - ROS Answers was the ROS community Q&A website, until August, 2023.
  - ROS Answers is currently available as a read-only resource.

* `ROS 2 Docs <https://docs.ros2.org>`_

  - API documentation up to and including Galactic

* `ROS 2 Design <http://design.ros2.org/>`__

  - 记录 ROS 2 开发早期的设计决策。
  - 新的设计提案应通过 `机器人技术增强提案（REPs） <https://reps.openrobotics.org/>`__ 提交。


.. _rep-index: https://reps.openrobotics.org/
