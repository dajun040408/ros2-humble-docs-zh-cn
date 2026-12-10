Lyrical Luth 发行时间线
=============================

有关 Lyrical Luth 的开发进度，请参阅 `项目看板 <https://github.com/orgs/ros2/projects/70>`__。
有关 Lyrical Luth 遵循的整体发行流程，请参阅 :doc:`发行流程说明 <../Release-Process>`。

**尽快完成** - 将 ROS Rolling 迁移到 ROS Lyrical 的目标平台
    * RHEL 10 和 Ubuntu 26.04：核心软件包一旦能够在这两个平台上成功构建，即开始迁移。
    * Windows 11：一旦构建通过，即开始迁移。

**2026 年 4 月 13 日，星期一** - Alpha 阶段及 RMW 冻结（*延期，原定于 4 月 6 日*）
    * 对 ROS Base 软件包进行初步测试。
    * 冻结 RMW 提供方软件包的 API 和功能。

**2026 年 4 月 20 日，星期一** - 冻结（*延期，原定于 4 月 13 日*）
    * 冻结 Rolling Ridley 中 ROS Base 软件包的 API 和功能。
    * 此后仅允许发布缺陷修复版本。
    * 新软件包仍可独立发布。

**2026 年 4 月 21 日，星期二** - 分支（*延期，原定于 4 月 20 日*）
    * 从 Rolling Ridley 创建发行分支。
    * 重新开放 ``rosdistro``，允许提交面向 Rolling 的 ROS Base 软件包 PR。
    * Lyrical 开发从 ``ros-rolling-*`` 软件包切换到 ``ros-lyrical-*`` 软件包。

**2026 年 4 月 27 日，星期一** - Beta 阶段
    * 提供更新后的 ROS Desktop 软件包。
    * 开始征集社区进行全面测试。

**2026 年 4 月 30 日，星期四** - 教程测试活动启动
    * 开放教程，供社区测试。

**2026 年 5 月 11 日，星期一** - 发布候选版本（RC）
    * 构建覆盖 ROS Desktop 的发布候选软件包。

**2026 年 5 月 18 日，星期一** - 发行版冻结
    * 冻结所有 ROS Desktop 软件包的 Lyrical 分支。
    * 不再合并针对任何 Lyrical 分支，或针对 ``rosdistro`` 仓库中 ``lyrical/distribution.yaml`` 的 Pull Request。

**2026 年 5 月 22 日，星期五** - 正式发布（GA）
    * 发布发行公告。
    * 解除 ROS Desktop 软件包的源码冻结，并重新开放 ``rosdistro`` 中针对 Lyrical 的 Pull Request。

**2031 年 5 月** - 生命周期结束（EOL）
    * ROS Lyrical 将停止接收所有更新，包括安全更新。
