.. redirect-from::

  Governance

.. _Governance:

项目治理
==================

.. contents:: 目录
   :depth: 2
   :local:

开放源代码机器人联盟（OSRA）
----------------------------------------

自 2024 年起，ROS 2 项目由`开放源代码机器人联盟（OSRA） <https://osralliance.org/>`__ 治理。
以下内容旨在简要介绍项目治理结构。完整信息请参阅 `OSRA 官方网站 <https://osralliance.org/how-it-works/>`__。

技术治理委员会（TGC）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

技术治理委员会负责监督 OSRA 下属的所有项目。
TGC 由付费成员、项目管理负责人、OSRF 负责人以及根据贡献和能力选出的成员组成。
有关 TGC 的更多详情，请参阅 `OSRA 章程 <https://osralliance.org/wp-content/uploads/2024/03/OSRA-Program-Charter.pdf>`__。
ROS 2 是 TGC 监督的项目之一，由 ROS 项目管理委员会负责管理。

ROS 项目管理委员会（ROS PMC）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ROS 项目管理委员会负责 ROS 2 项目的日常运营。
ROS PMC 包括项目负责人、具有完整投票权的 PMC 成员、支持个人代表以及 TGC 主席。
项目还设有 Committer，负责协助管理一个或多个代码仓库，但不属于 PMC。
项目负责人、所有 PMC 成员和所有 Committer 均根据贡献和能力选出。

ROS PMC 的日常工作包括：管理委员会成员和 Committer；管理组成 ROS 2 的各个代码仓库；审查并合并 ROS 社区提交的代码；维护项目仓库；以及作出决定项目技术方向的技术决策。

有关 ROS PMC 的更多详情，请参阅 `ROS 项目章程 <https://osralliance.org/wp-content/uploads/2024/03/ros_project_charter.pdf>`__。

ROS 项目管理委员会（PMC）会议
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

欢迎社区成员旁听 ROS 2 PMC 会议，并通过 PMC 成员提交议程事项。
如需向 ROS PMC 议程添加事项，请联系下方列出的 ROS PMC 成员。
ROS PMC 会议通过 Zoom 举行，目前通常在每周二 17:00 UTC 召开（09:00 PST / 12:00 EST / 18:00 CET / 次日 02:00 JST）。
如需加入 ROS PMC 会议，请使用 `OSRA 官方 Google 日历中的会议链接 <https://calendar.google.com/calendar/u/0/embed?src=agf3kajirket8khktupm9go748@group.calendar.google.com&ctz=Etc%2FUTC>`__。

.. _ROS PMC Constituents:

当前 ROS PMC 成员
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

ROS PMC 当前成员如下：

.. list-table::
   :header-rows: 1

   * - 姓名
     - Affiliation
     - GitHub handle
     - PMC role
     - Time Zone (optional)
   * - Christophe Bédard
     - `KUKA <https://www.kuka.com/>`_
     - `christophebedard <https://github.com/christophebedard>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Michael Carroll
     - `KUKA <https://www.kuka.com/>`_
     - `mjcarroll <https://github.com/mjcarroll>`_
     - 成员（前项目负责人）
     - CST (UTC-6)/CDT (UTC-5)
   * - Miguel Company
     - `eProsima <https://www.eprosima.com/>`_
     - `MiguelCompany <https://github.com/MiguelCompany>`_
     - 成员
     - CET (UTC+1)/CEST (UTC+2)
   * - Tomoya Fujita
     - `TriOrb Inc. <https://triorb.co.jp/>`_
     - `fujitatomoya <https://github.com/fujitatomoya>`_
     - 成员
     - JST (UTC+9)
   * - Marco A. Gutiérrez
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `marcoag <https://github.com/marcoag>`_
     - 成员
     - SGT (UTC+8)
   * - Alejandro Hernandez Cordero
     - `Honu Robotics <https://www.honurobotics.com/>`_
     - `ahcorde <https://github.com/ahcorde>`_
     - 项目负责人
     - CET (UTC+1)/CEST (UTC+2)
   * - Emerson Knapp
     - `Polymath Robotics <https://www.polymathrobotics.com/>`_
     - `emersonknapp <https://github.com/emersonknapp/>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Chris Lalancette
     - Independent
     - `clalancette <https://github.com/clalancette>`_
     - 成员（前项目负责人）
     - N/A
   * - Scott Logan
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `cottsay <https://github.com/cottsay>`_
     - 成员
     - CST (UTC-6)/CDT (UTC-5)
   * - Shane Loretz
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `sloretz <https://github.com/sloretz>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Janosch Machowinski
     - `cellumation <https://cellumation.com/>`_
     - `jmachowinski <https://github.com/jmachowinski>`_
     - 成员
     - CET (UTC+1)
   * - Skyler Medeiros
     - `Polymath Robotics <https://www.polymathrobotics.com/>`_
     - `skyegalaxy <https://github.com/skyegalaxy>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Audrow Nash
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `Audrow <https://github.com/audrow>`_
     - 成员
     - CST (UTC-6)/CDT (UTC-5)
   * - Michael Orlov
     - Independent
     - `MichaelOrlov <https://github.com/MichaelOrlov>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Steven! Ragnarök
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `nuclearsandwich <https://github.com/nuclearsandwich>`_
     - 成员 / 基础设施项目负责人
     - PST (UTC-8)/PDT (UTC-7)
   * - Alberto Soragna
     - `Outrider <https://www.outrider.ai/>`_
     - `alsora <https://github.com/alsora>`_
     - 成员
     - CET (UTC+1)/CEST (UTC+2)
   * - Andrew Symington
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `asymingt <https://github.com/asymingt>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - Yadunund Vijay
     - `FieldAI <https://www.fieldai.com/>`_
     - `Yadunund <https://github.com/Yadunund>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)
   * - William Woodall
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `wjwwood <https://github.com/wjwwood>`_
     - 成员
     - PST (UTC-8)/PDT (UTC-7)

当前 ROS Committer
^^^^^^^^^^^^^^^^^^^^^^

不属于 ROS PMC 的 ROS Committer 如下：

.. list-table::
   :header-rows: 1

   * - 姓名
     - Affiliation
     - GitHub handle
     - Time Zone (optional)
   * - Barry Xu
     - `Sony <https://www.sony.com/>`_
     - `Barry-Xu-2018 <https://github.com/Barry-Xu-2018>`_
     - CST (UTC+8)
   * - Brandon Ong
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `methylDragon <https://github.com/methylDragon>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - CY Chen
     - `NVIDIA <https://www.nvidia.com/>`_
     - `nvcyc <https://github.com/nvcyc>`_
     - N/A
   * - Dharini Dutia
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `quarkytale <https://github.com/quarkytale>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - Julien Enoch
     - `Zettascale <https://www.zettascale.tech/>`_
     - `JEnoch <https://github.com/JEnoch>`_
     - CET (UTC+1)/CEST (UTC+2)
   * - Kat Scott
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `kscottz <https://github.com/kscottz>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - Kimberly McGuire
     - `McGuire Robotics <https://www.mcguirerobotics.com/>`_
     - `knmcguire <https://github.com/knmcguire>`_
     - CET (UTC+1) / CEST (UTC+2)
   * - Leonardo Rossetti
     - `Red Hat <https://www.redhat.com/>`_
     - `odra <https://github.com/odra>`_
     - N/A
   * - Martin Pecka
     - `Czech Technical University in Prague <https://cvut.cz/>`_
     - `peci1 <https://github.com/peci1>`_
     - CET (UTC+1) / CEST (UTC+2)
   * - Michael (Robert) Carlstrom
     - `CivRobotics <https://www.civrobotics.com/>`_
     - `InvincibleRMC <https://github.com/InvincibleRMC>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - Nadav Elkabets
     - Independent
     - `nadavelkabets <https://github.com/nadavelkabets/>`_
     - N/A
   * - Steve Peters
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `scpeters <https://github.com/scpeters>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - Tim Clephas
     - `Nobleo <https://nobleo-technology.nl/autonomousrobotsolutions/>`_
     - `Timple <https://github.com/Timple>`_
     - CET (UTC+1)/CEST (UTC+2)
   * - Tully Foote
     - `Intrinsic <https://www.intrinsic.ai/>`_
     - `tfoote <https://github.com/tfoote>`_
     - PST (UTC-8)/PDT (UTC-7)
   * - Yuyuan Yuan
     - `Zettascale <https://www.zettascale.tech/>`_
     - `YuanYuYuan <https://github.com/YuanYuYuan>`_
     - TST (UTC+8)

历任 ROS PMC 成员
^^^^^^^^^^^^^^^^^^^^^^^^^

ROS PMC 感谢以下历任成员曾作出的贡献：

.. list-table::
   :header-rows: 1

   * - 姓名
     - PMC role
     - GitHub handle (optional)
   * - None yet
     - 暂无
     - 暂无

由 ROS PMC 管理的代码仓库
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

以下代码仓库由 ROS PMC 管理：

.. list-table::
   :header-rows: 1

   * - 仓库地址
   * - https://github.com/ament/ament_cmake
   * - https://github.com/ament/ament_index
   * - https://github.com/ament/ament_lint
   * - https://github.com/ament/ament_package
   * - https://github.com/ament/google_benchmark_vendor
   * - https://github.com/ament/googletest
   * - https://github.com/ament/uncrustify_vendor
   * - https://github.com/gazebo-release/gz_cmake_vendor
   * - https://github.com/gazebo-release/gz_math_vendor
   * - https://github.com/gazebo-release/gz_utils_vendor
   * - https://github.com/osrf/osrf_pycommon
   * - https://github.com/osrf/osrf_testing_tools_cpp
   * - https://github.com/ros-infrastructure/rep
   * - https://github.com/ros-infrastructure/rosdoc2
   * - https://github.com/ros-perception/image_common
   * - https://github.com/ros-perception/laser_geometry
   * - https://github.com/ros-perception/point_cloud_transport
   * - https://github.com/ros-perception/pointcloud_to_laserscan
   * - https://github.com/ros-planning/navigation_msgs
   * - https://github.com/ros-tooling/keyboard_handler
   * - https://github.com/ros-tooling/libstatistics_collector
   * - https://github.com/ros-visualization/interactive_markers
   * - https://github.com/ros-visualization/python_qt_binding
   * - https://github.com/ros-visualization/qt_gui_core
   * - https://github.com/ros-visualization/rqt
   * - https://github.com/ros-visualization/rqt_action
   * - https://github.com/ros-visualization/rqt_bag
   * - https://github.com/ros-visualization/rqt_console
   * - https://github.com/ros-visualization/rqt_graph
   * - https://github.com/ros-visualization/rqt_msg
   * - https://github.com/ros-visualization/rqt_plot
   * - https://github.com/ros-visualization/rqt_publisher
   * - https://github.com/ros-visualization/rqt_py_console
   * - https://github.com/ros-visualization/rqt_reconfigure
   * - https://github.com/ros-visualization/rqt_service_caller
   * - https://github.com/ros-visualization/rqt_shell
   * - https://github.com/ros-visualization/rqt_srv
   * - https://github.com/ros-visualization/rqt_topic
   * - https://github.com/ros-visualization/tango_icons_vendor
   * - https://github.com/ros-visualization/visualization_tutorials
   * - https://github.com/ros/angles
   * - https://github.com/ros/class_loader
   * - https://github.com/ros/console_bridge
   * - https://github.com/ros/eigen_stl_containers
   * - https://github.com/ros/geometry_tutorials
   * - https://github.com/ros/kdl_parser
   * - https://github.com/ros/pluginlib
   * - https://github.com/ros/resource_retriever
   * - https://github.com/ros/robot_state_publisher
   * - https://github.com/ros/ros_environment
   * - https://github.com/ros/ros_tutorials
   * - https://github.com/ros/rosdistro
   * - https://github.com/ros/urdf_parser_py
   * - https://github.com/ros/urdfdom
   * - https://github.com/ros/urdfdom_headers
   * - https://github.com/ros2/ament_cmake_ros
   * - https://github.com/ros2/common_interfaces
   * - https://github.com/ros2/console_bridge_vendor
   * - https://github.com/ros2/demos
   * - https://github.com/ros2/design
   * - https://github.com/ros2/eigen3_cmake_module
   * - https://github.com/ros2/example_interfaces
   * - https://github.com/ros2/examples
   * - https://github.com/ros2/geometry2
   * - https://github.com/ros2/launch
   * - https://github.com/ros2/launch_ros
   * - https://github.com/ros2/libyaml_vendor
   * - https://github.com/ros2/message_filters
   * - https://github.com/ros2/mimick_vendor
   * - https://github.com/ros2/orocos_kdl_vendor
   * - https://github.com/ros2/performance_test_fixture
   * - https://github.com/ros2/pmc_scripts
   * - https://github.com/ros2/pybind11_vendor
   * - https://github.com/ros2/rcl
   * - https://github.com/ros2/rcl_interfaces
   * - https://github.com/ros2/rcl_logging
   * - https://github.com/ros2/rclcpp
   * - https://github.com/ros2/rclpy
   * - https://github.com/ros2/rcpputils
   * - https://github.com/ros2/rcutils
   * - https://github.com/ros2/realtime_support
   * - https://github.com/ros2/rmw
   * - https://github.com/ros2/rmw_connextdds
   * - https://github.com/ros2/rmw_cyclonedds
   * - https://github.com/ros2/rmw_dds_common
   * - https://github.com/ros2/rmw_fastrtps
   * - https://github.com/ros2/rmw_implementation
   * - https://github.com/ros2/rmw_zenoh
   * - https://github.com/ros2/ros_testing
   * - https://github.com/ros2/ros2
   * - https://github.com/ros2/ros2_documentation
   * - https://github.com/ros2/ros2_tracing
   * - https://github.com/ros2/ros2cli
   * - https://github.com/ros2/ros2cli_common_extensions
   * - https://github.com/ros2/rosbag2
   * - https://github.com/ros2/rosidl
   * - https://github.com/ros2/rosidl_core
   * - https://github.com/ros2/rosidl_dds
   * - https://github.com/ros2/rosidl_defaults
   * - https://github.com/ros2/rosidl_dynamic_typesupport
   * - https://github.com/ros2/rosidl_dynamic_typesupport_fastrtps
   * - https://github.com/ros2/rosidl_python
   * - https://github.com/ros2/rosidl_runtime_py
   * - https://github.com/ros2/rosidl_typesupport
   * - https://github.com/ros2/rosidl_typesupport_fastrtps
   * - https://github.com/ros2/rpyutils
   * - https://github.com/ros2/rviz
   * - https://github.com/ros2/spdlog_vendor
   * - https://github.com/ros2/sros2
   * - https://github.com/ros2/system_tests
   * - https://github.com/ros2/test_interface_files
   * - https://github.com/ros2/tinyxml_vendor
   * - https://github.com/ros2/tinyxml2_vendor
   * - https://github.com/ros2/tlsf
   * - https://github.com/ros2/unique_identifier_msgs
   * - https://github.com/ros2/urdf
   * - https://github.com/ros2/yaml_cpp_vendor

.. _Working Groups:

工作组（WG）
^^^^^^^^^^^^^^^^^^^^

ROS PMC 根据 `ROS 项目章程 <https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_charter.md>`__ 第 9 条设立正式工作组，以推进特定主题的工作。
每个正式工作组都有一份经 ROS PMC 批准的章程，其中定义工作组的目标、任务、预期产出、会议频率和完成日期。
经批准的章程会发布在 `OSRA 政策与流程仓库 <https://github.com/openrobotics/osra-policies-and-procedures>`__ 中。

工作组会议公开举行，欢迎任何人参与。
会议通知会发布在 `Open Robotics Discourse <https://discourse.openrobotics.org/>`__，并列入 `OSRA 官方 Google 日历 <https://calendar.google.com/calendar/u/0/embed?src=agf3kajirket8khktupm9go748@group.calendar.google.com&ctz=Etc%2FUTC>`__。
如需自动接收会议邀请，请加入相应工作组的 Google 群组。
每个工作组的主席会在 ROS PMC 会议上汇报工作进展。

目前由 ROS PMC 批准成立的工作组如下：

.. list-table::
   :header-rows: 1

   * - 工作组
     - Chair
     - Charter
     - Resources
   * - Accelerated Memory Transport
     - `Alejandro Hernández Cordero <https://github.com/ahcorde>`_
     - `章程 <https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_accelerated_memory_transport.md>`__ (expires 2027-10-07)
     - * `会议议程与纪要 <https://docs.google.com/document/d/1merWB_caagNoTsgCvCjx14uxUebHqk1nLhigJR8PVpk/edit>`__
       * `Discourse 启动公告 <https://discourse.openrobotics.org/t/accelerated-memory-transport-working-group-announcement/52357>`__
       * Zulip 频道： `#Accelerated Memory Transport Working Group <https://openrobotics.zulipchat.com/#narrow/channel/561011-Accelerated-Memory-Transport-Working-Group>`__
   * - Client Libraries
     - `Alberto Soragna <https://github.com/alsora>`_
     - `章程 <https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_client_libraries.md>`__ (expires 2027-09-04)
     - * 会议邀请群组： `ros-2-client-library-wg <https://groups.google.com/g/ros-2-client-library-wg>`__
       * `会议议程与纪要 <https://docs.google.com/document/d/1-tU2AKoHKLCVHPBz0QchYownmZZvYjHmVUQXT2WBMOw/edit>`__
       * Discourse 标签： `wg-client-libraries <https://discourse.openrobotics.org/tag/wg-client-libraries>`__
   * - ROSGraph
     - `Emerson Knapp <https://github.com/emersonknapp>`_
     - `章程 <https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_rosgraph.md>`__ (expires 2026-11-03)
     - * 会议邀请群组： `rosgraph-wg <https://groups.google.com/g/rosgraph-wg>`__
       * `会议议程与纪要 <https://docs.google.com/document/d/1xFqQECOKVCR3sZIUHGCPUi2huXw6nvgMxu6G3qBuQDU/edit>`__
       * `Discourse 启动公告 <https://discourse.openrobotics.org/t/rosgraph-working-group-kickoff/50846>`__
       * `项目看板 <https://github.com/orgs/ros-tooling/projects/2>`__

如果希望加入现有工作组，请加入其会议邀请群组，或直接联系工作组主席。
如果希望提议成立新的工作组，请使用 `工作组章程模板 <https://github.com/openrobotics/osra-policies-and-procedures/blob/main/templates/PROJECT_project_working_group_charter_WORKING_GROUP_NAME.md>`__ 起草章程，向 OSRA 政策与流程仓库提交 Pull Request，并请一位 :ref:`ROS PMC 成员 <ROS PMC Constituents>` 将提案提交至 ROS PMC 会议审批。
请注意，正式工作组的主席必须是 ROS PMC 成员。

由 ROS 社区组织、面向 ROS 社区，但未获得 ROS PMC 正式章程批准的社区小组不会列在此处。
这些小组的会议可以在 `Discourse 工作组标签页 <https://discourse.openrobotics.org/tag/working-group>`__ 以及下方的非官方 ROS 社区日历中查找。

即将举行的 ROS 活动
-------------------

即将举行的 Open Source Robotics Foundation 官方活动可在此 `Google 日历 <https://calendar.google.com/calendar/embed?src=agf3kajirket8khktupm9go748%40group.calendar.google.com&ctz=America%2FLos_Angeles>`__ 中查看。
也可以通过 `iCal <https://calendar.google.com/calendar/ical/agf3kajirket8khktupm9go748%40group.calendar.google.com/public/basic.ics>`__ 订阅。

.. raw:: html

    <!--
    The below code comes from https://www.mpking.com/2021/04/making-google-calendar-embeddable.html.
    The basic idea is that if we are on a desktop device (defined as anything that has more than 767 pixels),
    then we show the monthly version of the calendar. If we are on a device with 767 or less, show the agenda
    version, which is much narrower.
    -->
    <style>
      .responsiveCal {
        position: relative; padding-bottom: 75%; height: 0; overflow: hidden;
      }

      .responsiveCal iframe {
        position: absolute; top:0; left: 0; width: 100%; height: 100%;
      }

      @media all and (min-width: 768px) {
        .deskContent {display:block;}
        .phoneContent {display:none;}
      }

      @media all and (max-width: 767px) {
        .deskContent {display:none;}
        .phoneContent {display:block;}
      }
    </style>
    <div class="responsiveCal">
      <div class="deskContent">
        <iframe src="https://calendar.google.com/calendar/embed?src=agf3kajirket8khktupm9go748%40group.calendar.google.com" style="border: 0" width="800" height="600" frameborder="0" scrolling="no"></iframe>
      </div>
      <div class="phoneContent"><iframe src="https://calendar.google.com/calendar/embed?mode=AGENDA&amp;height=400&amp;wkst=1&amp;src=agf3kajirket8khktupm9go748%40group.calendar.google.com" style="border: 0" width="280" height="500" frameborder="0" scrolling="no"></iframe>
      </div>
    </div>
    <br>

即将举行的非官方 ROS 社区活动可在此 `Google 日历 <https://calendar.google.com/calendar/embed?src=c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0@group.calendar.google.com>`__ 中查看。
也可以通过 `iCal <https://calendar.google.com/calendar/ical/c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0@group.calendar.google.com/public/basic.ics>`__ 订阅。
如果希望发布单个活动或系列活动，请使用`此表单提交 <https://bit.ly/OSRFCalendarForm>`_。

.. raw:: html

    <div class="responsiveCal">
      <div class="deskContent">
        <iframe src="https://calendar.google.com/calendar/embed?src=c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0@group.calendar.google.com" style="border: 0" width="800" height="600" frameborder="0" scrolling="no"></iframe>
      </div>
      <div class="phoneContent"><iframe src="https://calendar.google.com/calendar/embed?mode=AGENDA&amp;height=400&amp;wkst=1&amp;src=c_3fc5c4d6ece9d80d49f136c1dcd54d7f44e1acefdbe87228c92ff268e85e2ea0@group.calendar.google.com" style="border: 0" width="280" height="500" frameborder="0" scrolling="no"></iframe>
      </div>
    </div>
    <br>
