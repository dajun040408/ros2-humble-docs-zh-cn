.. redirect-from::

    Developer-Guide
    Contributing/Developer-Guide

ROS 2 开发者指南
================

.. contents:: 目录
   :depth: 2
   :local:

本页面定义了 ROS 2 开发过程中采用的实践和政策。

.. _general-principles:

通用原则
--------

以下原则适用于所有 ROS 2 开发工作：

* **共同所有权：** 每个参与 ROS 2 开发的人都应对系统的所有部分具有主人翁意识。某段代码的原作者并不因此拥有对该代码的特殊控制权，也不承担唯一的维护义务。任何人都可以提出任何位置的修改、处理各种类型的任务，并审查任何 Pull Request。
* **愿意承担任何工作：** 这是共同所有权原则的延伸。每个人都应愿意承担任何可用任务，并为系统的任何部分做出贡献。
* **主动寻求帮助：** 如果遇到困难，应根据情况通过 Issue、评论或电子邮件等方式向其他开发者寻求帮助。

质量实践
--------

根据 `REP 2004：功能包质量类别 <https://reps.openrobotics.org/rep-2004/>`_ 中的指南，功能包可以根据其遵循的开发实践归入不同质量等级。不同类别在版本管理、测试、文档等方面具有不同要求。

以下章节列出了确保 ROS 2 核心功能包达到最高质量等级（Level 1）所遵循的具体开发规则。建议所有 ROS 开发者尽量遵循这些政策，以确保整个 ROS 生态系统的质量。

更具体的代码建议请参阅 :doc:`质量指南 <Quality-Guide>`。

生成式 AI 的使用
^^^^^^^^^^^^^^^^

向 ROS 代码或文档提交任何类型的贡献时，都必须遵循 `OSRF 关于在贡献中使用生成式工具和生成式 AI 的政策 <https://osralliance.org/wp-content/uploads/2025/05/OSRF-Policy-on-the-Use-of-Generative-Tools-Generative-AI-in-Contributions.pdf>`__。

该政策涵盖使用基于现有人类创作内容训练的模型，自动生成贡献中任何部分的工具。通过标准算法生成内容的工具，以及使用获得适当授权的内容库的工具，不属于该政策所指的范围。

.. _semver:

版本管理
^^^^^^^^

版本管理采用 `语义化版本规范 <http://semver.org/>`__（``semver``）。

此外，还需遵循以下基于 ``semver`` 完整含义制定的 ROS 专用规则：

* 已发布的 ROS 发行版中，不应增加主版本号（即不应引入破坏性变更）。

  * 补丁版本变更（保持接口不变）和次版本变更（不破坏兼容性）不会破坏兼容性，因此允许在发行版发布后进行。

  * ROS 主版本发行版是发布破坏性变更的最佳时机。如果核心功能包需要进行多项破坏性变更，应先将这些变更合并到集成分支（例如 ``rolling``），以便尽早通过 CI 发现问题；随后再集中发布，从而减少 ROS 用户需要经历的主版本升级次数。

  * 主版本号增加需要对应新的 ROS 发行版，但新的 ROS 发行版并不一定要求主版本号增加（如果开发和发布过程可以在不破坏 API 的情况下完成）。

* 对于编译型代码，ABI 被视为公共接口的一部分。任何要求依赖该代码的程序重新编译的变更，都被视为主版本级别的破坏性变更。

  * 在发行版发布之前（即将变更加入 rolling 发行版时），允许通过次版本号升级引入 ABI 破坏性变更。

* 尽管 Dashing 和 Eloquent 核心功能包的主版本号仍为 ``0``，我们仍会强制要求其 API 保持稳定。这与 `SemVer 关于初始开发阶段的规范 <https://semver.org/#spec-item-4>`_ 不同。

  * 后续功能包应努力达到成熟状态，并将版本号提升至 ``1.0.0``，以符合 ``semver`` 规范。

注意事项
~~~~~~~~

上述规则属于*尽力遵循（best-effort）*规则。在极少数特殊情况下，可能有必要在同一主版本或同一 ROS 发行版内破坏 API。对于计划外的破坏性变更应增加主版本号还是次版本号，需要逐案评估。

例如，假设已经发布的 X-turtle 对应主版本 ``1.0.0``，而已经发布的 Y-turtle 对应主版本 ``2.0.0``。

如果发现 X-turtle 中有一个 API 破坏性修复绝对必要，那么将其版本升级到 ``2.0.0`` 显然不可行，因为 ``2.0.0`` 已经存在。

在这种情况下，处理 X-turtle 版本号有两种方案，但两者都不理想：

#. 将 X-turtle 的次版本号增加。这不理想，因为它违反了 SemVer 关于破坏性变更必须增加主版本号的原则。
#. 将 X-turtle 的主版本号提升到高于 Y-turtle 的版本（即 ``3.0.0``）。这也不理想，因为较旧发行版的版本号会高于已经发布的较新发行版，从而使依赖版本号进行条件判断的代码失效或产生错误。

开发者必须决定采用哪种方案；更重要的是，必须决定愿意违反哪项原则。我们无法建议选择其中一种，但无论采用哪种方案，都要求采取明确措施，主动向用户说明此次变更造成的影响及其原因，而不能仅依靠版本号升级来传达信息。

如果不存在 Y-turtle，那么即使该修复从技术上看只是补丁，X-turtle 也必须将版本升级到 ``2.0.0``。这种情况符合 SemVer，但违反了我们自己关于不应在已发布发行版中引入主版本号升级的规则。

这就是为什么我们将版本管理规则视为尽力遵循的规则。尽管上述情况极不可能发生，但准确说明版本管理体系仍然十分重要。

公共 API 声明
~~~~~~~~~~~~~~

根据 ``semver``，每个功能包都必须清楚声明其公共 API。我们将使用功能包质量声明中的“公共 API 声明”（Public API Declaration）部分，列出属于公共 API 的符号。

对于大多数 C 和 C++ 功能包，公共 API 声明通常包括该功能包安装的所有头文件。不过，也可以定义一组被视为私有的符号。在头文件中避免暴露私有符号有助于保持 ABI 稳定，但这并非强制要求。

对于 Python 等其他语言，必须显式定义公共 API，以明确哪些符号可以依据版本管理规则被依赖。公共 API 还可以扩展到构建产物，例如配置变量、CMake 配置文件、可执行程序、命令行选项及其输出等。公共 API 的所有组成部分都应在功能包文档中明确说明。如果某项内容没有在功能包文档中明确列为公共 API，就不能假定它在次版本或补丁版本之间保持不变。

弃用策略
~~~~~~~~

在条件允许时，主版本升级还将采用“tick-tock”式弃用和迁移策略。新的弃用项会在新的 ROS 发行版中引入，并伴随编译器警告，明确提示相关功能已被弃用。到了下一个发行版，该功能将被完全移除，不再产生弃用警告。

例如，函数 ``foo`` 被弃用，并由函数 ``bar`` 替代：

=========  ========================================================
版本       API
=========  ========================================================
X-turtle   void foo();
Y-turtle   [[deprecated("use bar()")]] void foo(); <br> void bar();
Z-turtle   void bar();
=========  ========================================================

发行版发布后不得再新增弃用项。不过，弃用并不一定要求增加主版本号。如果在发行版发布之前进行次版本升级（类似 ABI 破坏性变更），就可以引入弃用项。

例如，如果 X-turtle 以 ``2.0.0`` 开始开发，那么在 X-turtle 正式发布之前，可以在 ``2.1.0`` 中增加弃用项。

我们会尽可能维持不同发行版之间的兼容性。不过，与 SemVer 的注意事项类似，在某些情况下，tick-tock 策略乃至一般的弃用策略也可能无法完全遵循。

变更控制流程
^^^^^^^^^^^^

* 所有变更都必须通过 Pull Request 提交。

* ROSCore 仓库中的 Pull Request 必须遵循 `开发者来源证明（DCO）<https://developercertificate.org/>`_。

  * DCO 要求所有提交消息都包含 ``Signed-off-by`` 行，其中的电子邮件地址必须与提交作者的电子邮件地址一致。

  * 可以在 ``git commit`` 命令中添加 ``-s`` / ``--signoff`` 参数，也可以手动填写符合要求的消息，例如 ``Signed-off-by: Your Name Developer <your.name@example.com>``。

  * 如果 Pull Request 仅涉及删除空白字符、修正拼写错误以及其他 `简单修改 <http://cr.openjdk.java.net/~jrose/draft/trivial-fixes.html>`_，则不要求 DCO。

* 每个 Pull Request 都必须在所有 `Tier 1 平台 <https://reps.openrobotics.org/rep-2000/#support-tiers>`_ 上运行 CI 作业，并在 Pull Request 中附上作业链接。如果你没有访问 Jenkins 作业的权限，可以请其他人代为触发。

* 至少需要一名未参与该 Pull Request 编写的其他开发者批准，才能认为该 Pull Request 已获批准。合并前必须获得批准。

  * 功能包可以自行要求更多批准。

PR 回移植指南
~~~~~~~~~~~~~~

修改较旧版本的 ROS 时：

* 在向较旧版本提交回移植 Pull Request 之前，确保相关功能或修复已经在 rolling 分支中被接受并合并。
* 将变更回移植到较旧版本时，还应考虑回移植到其他所有 :doc:`仍受支持的版本 <../../Releases>`，包括非 LTS 版本。
* 如果完整回移植单个 Pull Request，请将回移植 PR 的标题设为 ``[Distro] <原始 PR 名称>``。
* 在回移植 PR 的描述中，链接所有被回移植变更所对应的原始 PR。
* 功能包维护者通常使用 `Mergifyio <https://mergify.com/>`_，在需要时自动将 PR 回移植到下游发行版。不过，必要时开发者仍可以按照上述说明手动执行回移植。

文档
^^^^

每个功能包都应在 README 中包含以下文档内容，或从 README 链接到这些内容：

* 功能包的描述和用途。
* 公共 API 的定义和说明。
* 示例。
* 如何构建和安装（应引用外部工具或工作流）。
* 如何构建并运行测试。
* 如何构建文档。
* 如何进行开发（例如说明 ``python setup.py develop`` 等工作流）。
* 许可证和版权声明。

每个源文件都必须包含许可证和版权声明，并通过自动化代码检查器验证。

每个功能包都必须包含 LICENSE 文件，通常使用 Apache 2.0 许可证；如果功能包已有其他宽松许可证（例如 rviz 使用三条款 BSD 许可证），则可以保留现有许可证。

每个功能包都应尽可能清楚地介绍自身及其用途，并假设读者可能是在不了解 ROS 或相关项目的情况下偶然找到该功能包。

每个功能包都应定义并说明其公共 API，使用户能够合理判断哪些内容受到语义化版本管理策略的保护。即使对于可以通过 API 和 ABI 检查强制执行公共 API 的 C 和 C++ 项目，这也是介绍代码布局及各部分功能的好机会。

用户应当能够仅通过功能包自身的文档，了解如何构建、运行、构建并运行测试，以及构建文档。对于在工作空间中构建功能包等常见工作流，应避免重复编写，但至少应描述或引用这些基本工作流。

最后，功能包还应包含面向开发者的文档。这可能包括使用 ``python setup.py develop`` 等方式测试代码的工作流，也可能包括如何使用功能包提供的扩展点。

示例：

* `capabilities <https://docs.ros.org/hydro/api/capabilities/html/>`_

  * 该示例展示了如何编写说明公共 API 的文档。

* `catkin_tools <https://catkin-tools.readthedocs.org/en/latest/development/extending_the_catkin_command.html>`_

  * 该示例展示了如何说明功能包的扩展点。

ROS 功能包的 API 文档
~~~~~~~~~~~~~~~~~~~~~

所有已发布 ROS 功能包的 API 文档均可在 `此处 <https://docs.ros.org/en/{DISTRO}/p/>`__ 找到。建议使用 `index.ros.org <https://index.ros.org/>`_ 搜索可用 ROS 功能包及其文档。

如果你是 ROS 功能包开发者，并希望了解如何编写功能包文档，请参阅 :doc:`功能包级文档编写指南 <../../How-To-Guides/Documenting-a-ROS-2-Package>`。所有已发布 ROS 2 功能包的文档都会自动托管在 `docs.ros.org <https://docs.ros.org/en/{DISTRO}/p/>`_ 上。

测试
^^^^

所有功能包都应包含一定程度的 :ref:`系统测试、集成测试和/或单元测试 <TestingMain>`。

**单元测试** 应始终放在被测试的功能包中，并使用 ``Mock`` 等工具，在构造的场景中测试代码库中范围较小的部分。单元测试不应引入非测试工具类依赖项，例如 gtest、nosetest、pytest、mock 等。

**集成测试** 可以测试代码不同部分之间，或代码与系统之间的交互。它们通常以用户预期的方式测试软件接口。与单元测试一样，集成测试也应放在被测试的功能包中。除非绝对必要，否则不应引入非测试工具类依赖项；所有非工具类依赖项都应经过严格审查，因此应尽可能避免。

**系统测试** 用于测试跨功能包的端到端场景，应放在独立功能包中，以避免功能包膨胀、耦合以及循环依赖。

一般而言，应尽量减少外部测试依赖或跨功能包测试依赖，以防止循环依赖和测试功能包之间的紧密耦合。

所有功能包都应包含单元测试，并可根据需要包含集成测试。具体测试要求取决于功能包的质量类别。以下子章节适用于 Level 1 功能包：

代码覆盖率
~~~~~~~~~~

应提供行覆盖率，并将行覆盖率保持在 95% 以上。如果有充分理由采用较低的目标值，必须在文档中显著说明。可以提供分支覆盖率，也可以将某些代码排除在覆盖率统计之外（例如测试代码、调试代码等）。合并变更前，要求覆盖率提高或保持不变。不过，如果有充分理由（例如删除了此前已覆盖的代码，导致覆盖率百分比下降），也可以接受覆盖率降低的变更。

性能
~~~~

我们强烈建议进行性能测试，但也承认某些功能包并不适合进行此类测试。如果存在性能测试，可以选择在每次变更时、每次发布前，或在这两个时机进行检查。对于合并导致性能下降的变更或发布，也必须提供合理说明。

代码检查器和静态分析
~~~~~~~~~~~~~~~~~~~~

我们将采用 :doc:`ROS 代码风格 <Code-Style-Language-Versions>`，并使用 `ament_lint_common <https://github.com/ament/ament_lint/tree/{REPOS_FILE_BRANCH}/ament_lint_common/doc/index.rst>`_ 中的代码检查器强制执行。``ament_lint_common`` 中包含的所有代码检查器和静态分析工具都必须使用。

``ament_lint_auto`` 的 `文档 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_lint_auto/doc/index.rst>`_ 介绍了如何运行 ``ament_lint_common``。

通用实践
--------

以下实践适用于所有 ROS 2 开发工作。

这些实践不会影响 REP 2004 所定义的功能包质量等级，但仍强烈建议在开发过程中遵循。具体参阅 `REP 2004 <https://reps.openrobotics.org/rep-2004/>`_。

Issue
^^^^^

提交 Issue 时，请确保提供以下信息：

* 提供足够的信息，使其他人能够理解问题。对于 ROS 2，以下信息有助于缩小问题原因范围。尽可能针对每一类信息尝试多种可行配置，会更有帮助。

  * **操作系统及其版本。** ROS 2 支持多个平台，有些缺陷只会在特定操作系统或编译器版本中出现。
  * **安装方式。** 有些问题只会在通过二进制归档包或 deb 软件包安装 ROS 2 时出现。这有助于判断问题是否来自打包流程。
  * **ROS 2 的具体版本。** 某些缺陷可能存在于某个 ROS 2 发行版中，并在后续版本中得到修复。因此需要知道当前安装是否包含这些修复。
  * **正在使用的 DDS/RMW 实现。** 如何确定所使用的实现，请参阅 `此页面 <../../Concepts/Intermediate/About-Different-Middleware-Vendors>`_。通信问题可能与底层 ROS 中间件实现有关。
  * **正在使用的 ROS 2 客户端库。** 这有助于缩小问题可能出现的软件栈层级。

* 列出能够复现问题的操作步骤。
* 如果是缺陷，建议提供一个 `简短、独立、正确且可编译的示例 <http://sscce.org/>`__。如果其他人能够轻松复现问题，问题通常更容易得到解决。
* 说明已经尝试过的故障排查步骤，包括：

  * 将代码升级到最新版本，其中可能包含尚未正式发布的缺陷修复。请参阅 :ref:`从源码构建 <building-from-source>` 章节，并按照说明获取 ``rolling`` 分支。
  * 尝试使用不同的 RMW 实现。具体操作请参阅 `此页面 <../../How-To-Guides/Working-with-multiple-RMW-implementations>`_。

分支
^^^^

.. note::
    以下内容仅为建议。功能包维护者可以根据自己的工作流选择合适的分支名称。

良好的实践是在功能包的源代码仓库中，为其面向的每个 ROS 发行版维护**独立分支**。这些分支通常以目标发行版命名。例如，专门面向 Humble 发行版开发的分支可以命名为 ``humble``。

发布也应从这些分支进行，并面向相应的发行版。针对某个 ROS 发行版的开发工作应在对应分支上进行。例如，面向 ``foxy`` 的开发提交应进入 ``foxy`` 分支，``foxy`` 功能包的发布也应从同一分支完成。

.. note::
    这种方式要求功能包维护者在适当情况下执行回移植（backport）或前向移植（forwardport），以确保所有分支都能获得相应功能。维护者还必须对仍用于发布功能包的所有分支进行常规维护，例如缺陷修复。

    例如，如果某项功能已合并到专门面向 Rolling 的分支（如 ``rolling`` 或 ``main``），并且该功能也适用于 Humble（不会破坏 API 等），那么良好的实践是将该功能回移植到专门面向 Humble 的分支。

    如果较旧发行版有新功能或缺陷修复可用，维护者也可以为这些发行版发布新版本。

**那么** ``main`` **和** ``rolling`` **呢？**

``main`` 通常面向 :doc:`Rolling <../../Releases/Release-Rolling-Ridley>`（也就是下一个尚未发布的 ROS 发行版），不过维护者也可以决定改为从 ``rolling`` 分支进行开发和发布。

库版本管理
^^^^^^^^^^

同一功能包中的所有库将统一进行版本管理。这意味着库继承其所属功能包的版本号。这样可以避免库版本与功能包版本发生分歧，也与同一仓库中的功能包一起发布的策略保持一致。如果确实需要让不同库使用不同版本号，应考虑将它们拆分为不同功能包。

开发流程
^^^^^^^^

* 默认分支（大多数情况下为 rolling 分支）必须始终能够成功构建、通过所有测试，并且编译时没有警告。如果任何时候出现回归问题，首要任务就是至少恢复到之前的状态。
* 始终启用测试进行构建。
* 修改后、提交 Pull Request 前，始终在本地运行测试。除了自动化测试，还应手动运行修改涉及的代码路径，确认补丁按预期工作。
* 每个 Pull Request 都应在所有平台上运行 CI 作业，并在 Pull Request 中附上作业链接。

有关推荐的软件开发工作流，详见 `软件开发生命周期`_ 章节。

RMW API 变更
^^^^^^^^^^^^

更新 `RMW API <https://github.com/ros2/rmw>`__ 时，还必须同步更新 Tier 1 中间件库对应的 RMW 实现。例如，在 RMW API 中新增函数 ``rmw_foo()`` 后，以下功能包必须实现该函数（以 ROS Galactic 时期为例）：

* `rmw_connextdds <https://github.com/ros2/rmw_connextdds>`__
* `rmw_cyclonedds <https://github.com/ros2/rmw_cyclonedds>`__
* `rmw_fastrtps <https://github.com/ros2/rmw_fastrtps>`__

如果可行，也应考虑更新非 Tier 1 中间件库（例如根据变更规模进行评估）。中间件库及其等级列表请参阅 `REP-2000 <https://reps.openrobotics.org/rep-2000/>`__。

任务跟踪
^^^^^^^^

为了帮助组织 ROS 2 开发工作，ROS 2 核心开发团队使用看板式 `GitHub 项目板 <https://github.com/orgs/ros2/projects>`_。

不过，并非所有 Issue 和 Pull Request 都会在项目板上跟踪。一个项目板通常对应即将发布的某个版本或特定项目。也可以通过浏览 `ROS 2 各个仓库 <https://github.com/ros2>`_ 的 Issue 页面，按仓库查看任务。

不同 ROS 2 项目板的列名称和用途可能不同，但通常遵循以下结构：

* **To do（待办）：** 与项目相关且已准备好分配的 Issue。
* **In progress（进行中）：** 当前正在处理的活动 Pull Request。
* **In review（审查中）：** 已完成工作并等待审查，或正在接受审查的 Pull Request。
* **Done（已完成）：** 已合并/关闭的 Pull Request 及相关 Issue（供参考）。

如果希望获得修改权限，只需在感兴趣的任务上发表评论。根据任务复杂程度，也可以说明计划如何解决问题。如果你没有权限，我们会更新任务状态，然后你就可以开始创建 Pull Request。如果你持续参与贡献，我们通常会直接授予你管理标签等内容的权限。

功能包命名约定
^^^^^^^^^^^^^^

名称在 ROS 中发挥着重要作用。遵循命名约定有助于学习和理解大型系统。

ROS 功能包使用扁平命名空间，因此应谨慎且一致地命名。功能包命名标准参见 `REP-144 <https://reps.openrobotics.org/rep-0144/>`__。

* 功能包名称应遵循常见的 C 变量命名约定：使用小写字母，以字母开头，并使用下划线分隔，例如 ``laser_viewer``。
* 功能包名称应足够具体，能够说明功能包的用途。例如，运动规划器不应简单命名为 ``planner``；如果它实现的是波前传播算法，可以命名为 ``wavefront_planner``。命名需要在足够具体与避免过于冗长之间取得平衡。

  * 应避免使用 ``utils`` 等包罗万象的名称，因为这类名称无法明确功能包的职责范围，也无法说明哪些内容应当或不应当放入该功能包。

* 检查名称是否已被占用，请查询 `<https://index.ros.org/packages/>`__。如果希望将自己的仓库加入该列表，请参阅 `rosdistro 贡献指南 <https://github.com/ros/rosdistro/blob/master/CONTRIBUTING.md>`__。
* 我们的目标是开发一套规范的工具集，让机器人能够完成各种有趣的任务。功能包名称应说明它的用途，而不是说明它来自哪里。社区应能够共同实现这一目标。例如，Ubuntu 发行版提供约 33,000 个功能包，但并不会在名称中加入来源或作者信息。
* 只有当功能包不打算广泛使用时，才建议添加名称前缀（例如 PR2 机器人专用功能包使用 ``pr2_`` 前缀）。在 fork 现有功能包时也可以添加前缀，但前缀应尽可能说明发生了什么变化，而不是说明是谁进行了修改。
* 对 ROS 功能包而言，在名称前添加 ``ros`` 是多余的。除少数非常核心的功能包外，不建议这样做。

度量单位与坐标系约定
^^^^^^^^^^^^^^^^^^^^

ROS 中使用的标准单位和坐标约定已在 `REP-0103 <https://reps.openrobotics.org/rep-0103/>`__ 中正式规定。除非有非常充分且明确记录的理由，否则所有消息都应遵循这些指南，以避免混淆。

ROS 中距离测量的特殊状态表示方式，例如“过近”或“过远”，已在 `REP-0117 <https://reps.openrobotics.org/rep-0117/>`__ 中正式规定。

编程约定
^^^^^^^^

* **防御式编程：** 尽早验证所有假设。例如，检查每个返回码；在问题得到更妥善处理之前，至少应抛出异常。
* 所有错误消息都必须输出到 ``stderr``。
* 变量应声明在尽可能小的作用域内。
* 对同一组元素（依赖项、导入项、include 等）应按字母顺序排列。

C++ 专用约定
~~~~~~~~~~~~

* 避免直接使用流操作符 ``<<`` 向 ``stdout`` / ``stderr`` 输出，以防多个线程的输出相互交错。
* 避免对 ``std::shared_ptr`` 使用引用，因为这会绕过引用计数。如果原始实例离开作用域，而引用仍被使用，就会访问已经释放的内存。

文件系统布局
^^^^^^^^^^^^

功能包和仓库的文件系统布局应遵循一致的约定，为浏览源代码的用户提供统一体验。

功能包布局
~~~~~~~~~~

* ``src``：存放所有 C 和 C++ 代码。
  * 也存放不需要安装的 C/C++ 头文件。
* ``include``：存放所有需要安装的 C 和 C++ 头文件。
  * ``<package name>``：所有已安装的 C 和 C++ 头文件都应放在以功能包名称命名的子目录中。
* ``<package_name>``：存放所有 Python 代码。
* ``test``：存放所有自动化测试及测试数据。
* ``config``：存放配置文件，例如 YAML 参数文件和 RViz 配置文件。
* ``doc``：存放所有文档。
* ``launch``：存放所有启动文件。
* ``msg``：存放所有 ROS Message 定义。
* ``srv``：存放所有 ROS Service 定义。
* ``action``：存放所有 ROS Action 定义。
* ``package.xml``：遵循 `REP-0140 <https://reps.openrobotics.org/rep-0140/>`_（原型开发期间可以更新）。
* ``CMakeLists.txt``：仅用于使用 CMake 的 ROS 功能包。
* ``setup.py``：仅用于只包含 Python 代码的 ROS 功能包。
* ``README``：可以在 GitHub 上作为项目入口页面显示。
  * 内容可以简短，也可以详细，但至少应链接到项目文档。
  * 可以考虑在 README 中添加 CI 或代码覆盖率徽章。
  * 文件也可以使用 ``.rst`` 或 GitHub 支持的其他格式。
* ``CONTRIBUTING``：描述贡献指南。
  * 其中可以包括许可证影响说明，例如使用 Apache 2 许可证时的相关要求。
* ``LICENSE``：存放该功能包使用的一个或多个许可证副本。
* ``CHANGELOG.rst``：符合 `REP-0132 <https://reps.openrobotics.org/rep-0132/>`_ 的变更日志。

仓库布局
~~~~~~~~

每个功能包都应放在与功能包同名的子目录中。如果仓库只包含一个功能包，也可以选择将该功能包直接放在仓库根目录。

上游功能包
^^^^^^^^^^

Debian 和 Ubuntu 上游仓库中的功能包
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

感谢 Jochen Sprickerhof 和 Leopold Palomo-Avellaneda 的持续努力，部分 `ROS 2 功能包现已可从 Debian 和 Ubuntu 主仓库获取 <https://wiki.debian.org/DebianScience/Robotics/ROS2/Packages>`_。Jochen 在 ROSCon 2015 上介绍了 `这一流程的简要概况 <https://vimeo.com/142151399#t=29m15s>`_。原始 ROS 功能包经过修改，以符合 Debian 指南，包括将功能包拆分为多个部分、在某些情况下更改名称、按照 FHS 指南安装到 ``/usr``，以及为共享库使用 soversion。

此外，一些引导依赖项也已打包到上游仓库中，例如 ``vcstool`` 和 ``colcon`` 等命令行工具，以及 ``osrf-pycommon`` 和 ``ament`` 等库。

与 OSRF 通过 http://packages.ros.org 提供的 ROS 功能包不同，上游仓库中的功能包并不绑定到某个特定的 :doc:`ROS 发行版 <../../Releases>`。它们代表某个时间点的软件快照，会在 Debian unstable 中定期更新，并在不同时间点同步到下游 Debian 和 Ubuntu 发行版。

不要混用软件包来源
~~~~~~~~~~~~~~~~~~

我们强烈建议不要在同一台系统上混用来自 Debian/Ubuntu 上游仓库和 http://packages.ros.org 的 ROS 功能包。在某些情况下，混合安装的系统可能正常工作，但两组功能包之间可能产生负面交互。我们正与 Jochen 及其他贡献者合作，通过文档和软件包冲突声明降低问题发生概率，但预计仍会存在一些风险，其中包括较为隐蔽的问题。

因此，建议选择从上游仓库或从 http://packages.ros.org 安装功能包，二者不要同时使用。不仅不应同时安装来自两个来源的功能包，如果打算使用上游功能包，还不应在 apt 软件源中保留 http://packages.ros.org 条目（即 ``/etc/apt/sources*`` 中的任何文件）。同时启用两个来源可能导致名称重叠的软件包发生混装，例如 ``python3-rospkg``。

已知差异
~~~~~~~~

与来自 packages.ros.org 的 ROS 功能包相比，用户应了解上游 ROS 功能包存在以下差异：

* 功能包集合并不完整。
* 功能包可能使用不同名称，并采用不同的拆分方式。
开发者工作流
------------

我们使用 `GitHub 项目板 <https://github.com/orgs/ros2/projects>`_ 跟踪与即将发布的版本和大型项目相关的未解决任务及活动 Pull Request。

通常的工作流如下：

* 讨论设计（在相应仓库中创建 GitHub Issue；如有需要，还应向 https://github.com/ros2/design 提交设计 PR）。
* 在 fork 仓库的功能分支上编写实现。

  * 有关指南和最佳实践，请参阅 `开发者指南 <Developer-Guide>`_。

* 编写测试。
* 启用并运行代码检查器。
* 在本地使用 ``colcon test`` 运行测试（参阅 :doc:`colcon 教程 <../../Tutorials/Beginner-Client-Libraries/Colcon-Tutorial>`）。
* 当本地构建没有警告且所有测试均通过后，在功能分支上运行 CI：

  * 打开 ci.ros2.org。
  * 登录（页面右上角）。
  * 点击 ``ci_launcher`` 作业。
  * 点击左侧的“Build with Parameters”。
  * 在第一个输入框 ``CI_BRANCH_TO_TEST`` 中填写功能分支名称。
  * 点击 ``build`` 按钮。

  如果你不是 ROS 2 提交者，则没有访问 CI 构建集群的权限。这种情况下，请联系 Pull Request 的审查者，请其代为运行 CI。

* 如果你的使用场景需要运行代码覆盖率分析：

  * 打开 ci.ros2.org。
  * 登录。
  * 点击 ``ci_linux_coverage`` 作业。
  * 点击左侧的“Build with Parameters”。
  * 确保 ``CI_BUILD_ARGS`` 和 ``CI_TEST_ARGS`` 保持默认值。
  * 点击 ``build`` 按钮。
  * 页面末尾提供了如何 :ref:`解读报告结果 <read-coverage-report>` 和 :ref:`计算覆盖率 <calculate-coverage-rate>` 的说明。

* 如果 CI 作业构建时没有警告、错误或测试失败，请将作业链接发布到你的 PR，或发布到汇总所有 PR 的高级 Issue 中（参见 `示例 <https://github.com/ros2/rcl/pull/106#issuecomment-271119200>`__）。

  * 注意：这些徽章对应的 Markdown 位于 ``ci_launcher`` 作业的控制台输出中。

* PR 获得批准后：

  * 提交 PR 的人员应使用“Squash and Merge”选项合并，以保持提交历史整洁。

    * 如果某些提交值得保留为独立提交，则应将所有细节修正、代码检查和拼写修正提交压缩合并在一起，再合并其余提交。

      * 注意：每个 PR 都应针对一个特定功能，因此在 99% 的情况下，使用 Squash and Merge 都是合理的。

* 合并后删除该分支。

Git 配置优化
^^^^^^^^^^^^

要向仓库推送代码，需要在系统上配置 SSH 密钥。不过，仓库默认使用 HTTPS URL，因为 HTTPS 可以匿名访问。你可以在系统的 ``gitconfig`` 中使用 ``insteadOf`` 选项，让 ``git`` 即使在远程地址声明为 HTTPS 时，也自动使用 SSH 密钥。

将以下内容添加到 ``~/.gitconfig``：

.. code-block:: ini

    [url "ssh://git@github.com/"]
      insteadOf = https://github.com/

如果你使用 GitLab 或 Bitbucket 上的仓库，也可以采用相同配置。

架构开发实践
------------

本节介绍对 ROS 2 进行大型架构变更时理想情况下应遵循的生命周期。

软件开发生命周期
^^^^^^^^^^^^^^^^

本节逐步介绍如何规划、设计和实现一项新功能：

#. 创建任务。
#. 编写设计文档。
#. 设计评审。
#. 实现。
#. 代码审查。

任务创建
~~~~~~~~

如果任务需要修改 ROS 2 的关键部分，应在发行周期的早期阶段进行设计评审。如果设计评审安排在发行周期的后期，则相关变更将纳入未来的发行版。

* 应在适当的 `ros2 仓库 <https://github.com/ros2/>`__ 中创建 Issue，清楚描述要完成的任务。

  * Issue 应具有明确的成功标准，并突出预期实现的具体改进。
  * 如果该功能面向某个 ROS 发行版，请确保在 ROS 发行版跟踪 Issue 中记录该任务（参见 `示例 <https://github.com/ros2/ros2/issues/607>`__）。

编写设计文档
~~~~~~~~~~~~

设计文档绝不能包含机密信息。是否需要设计文档，取决于变更的规模。

#. 如果只是进行小规模修改或修复缺陷：

   * 不需要设计文档，但应在相应仓库中创建 Issue，以跟踪工作并避免重复劳动。

#. 如果正在实现新功能，或希望为 OSRF 所有的基础设施（例如 Jenkins CI）做贡献：

   * 必须编写设计文档，并将其贡献到 `ros2/design <https://github.com/ros2/design/>`__，使其能够通过 https://design.ros2.org/ 访问。
   * 应 fork 该仓库，并提交详细说明设计的 Pull Request。

   在 Pull Request 或提交消息中注明相关 ROS 2 Issue，例如 ``Design doc for task ros2/ros2#<issue id>``。详细说明请参阅 `ROS 2 贡献指南 <https://design.ros2.org/contribute.html>`_。设计评论会直接发布在 Pull Request 中。

如果任务计划随某个特定 ROS 版本发布，则应在 Pull Request 中注明该信息。

设计文档评审
~~~~~~~~~~~~

设计文档准备好接受评审后，应创建 Pull Request，并指定适当的审查者。建议将项目负责人以及所有受影响功能包的维护者列为审查者。维护者信息可通过 ``package.xml`` 中的 maintainer 字段确定，参见 `REP-140 <https://reps.openrobotics.org/rep-0140/#required-tags>`__。

* 如果设计文档较复杂，或审查者的日程难以协调，可以选择召开设计评审会议。此时：

  **会议之前**

  * 至少提前一周发送会议邀请。
  * 建议会议时长为一小时。
  * 会议邀请应列出评审期间需要作出的所有决定，尤其是需要功能包维护者批准的决定。
  * 必须参会人员：设计 PR 的审查者。可选参会人员：适用情况下的所有 OSRF 工程师。

  **会议期间**

  * 任务负责人主持会议、介绍自己的想法并管理讨论，确保及时达成一致意见。

  **会议之后**

  * 任务负责人应将会议纪要发送给所有参会者。
  * 如果设计只收到一些次要问题：

    * 任务负责人应根据反馈更新设计文档 PR。
    * 不需要再次评审。

  * 如果设计收到重大问题：

    * 可以删除尚未达成明确共识的章节。
    * 有争议的设计部分可以在未来作为独立任务重新提交。
    * 如果无法删除有争议的部分，应直接与功能包负责人合作以达成一致。

* 达成共识后：

  * 如果适用，确保 `ros2/design <https://github.com/ros2/design/>`__ 中的 Pull Request 已合并。
  * 更新并关闭与该设计任务关联的 GitHub Issue。

实现
~~~~

开始之前，请先阅读 :doc:`Contributing-to-code/Making-a-PR`，了解 Pull Request 的最佳实践。

* 对于每个需要修改的仓库：

  * 修改代码。完成后进入下一步；如果尚未完成，则应定期备份工作。
  * 使用 ``git add -i`` 对变更进行 `自我审查 <https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging>`__。
  * 使用 ``git commit -s`` 创建新的签名提交。

    * Pull Request 应包含数量尽可能少、语义明确的提交（例如，不应包含大量只有一行改动的提交）。根据反馈迭代时，应创建新的 fixup 提交；如果不希望每次都创建新提交，也可以使用 ``git commit --amend`` 修改已有提交。
    * 每个提交都必须具有格式正确且有意义的提交消息。更多说明参见 `此处 <https://chris.beams.io/posts/git-commit/>`__。
    * 文件移动必须放在单独的提交中，否则 Git 可能无法准确跟踪文件历史。
    * Pull Request 描述或提交消息中必须包含相关 ROS 2 Issue 的引用，以便 PR 合并后自动关闭该 Issue。更多详情参阅 `此文档 <https://help.github.com/articles/closing-issues-using-keywords/>`__。
    * 推送新提交。

构建集群简介
------------

构建集群位于 `ci.ros2.org <https://ci.ros2.org/>`__。

我们每晚都会运行夜间作业，在不同平台和不同场景下构建代码并运行所有测试。此外，在合并之前，还会针对这些平台测试所有 Pull Request。

请查看 :ref:`当前目标平台和架构列表 <binary-package-platforms>`，注意该列表会随时间变化。

构建集群中的作业分为以下几类：

* **手动作业**（由开发者手动触发）：

  * ``ci_linux``：在 Ubuntu 上构建并测试代码。
  * ``ci_linux-aarch64``：在 ARM 64 位（aarch64）Ubuntu 计算机上构建并测试代码。
  * ``ci_linux_coverage``：构建、测试代码并生成测试覆盖率。
  * ``ci_linux-rhel``：在 Red Hat Enterprise Linux 上构建并测试代码。
  * ``ci_windows``：在 Windows 上构建并测试代码。
  * ``ci_launcher``：触发上述所有作业。

* **夜间作业**（每晚运行）：

  * **Debug：** 使用 ``CMAKE_BUILD_TYPE=Debug`` 构建并测试代码。

    * ``nightly_linux_debug``
    * ``nightly_linux-aarch64_debug``
    * ``nightly_linux-rhel_debug``
    * ``nightly_win_deb``

  * **Release：** 使用 ``CMAKE_BUILD_TYPE=Release`` 构建并测试代码。

    * ``nightly_linux_release``
    * ``nightly_linux-aarch64_release``
    * ``nightly_linux-rhel_release``
    * ``nightly_win_rel``

  * **重复测试：** 构建后，每项测试最多运行 20 次，或直到测试失败（也称为不稳定测试检测器）。

    * ``nightly_linux_repeated``
    * ``nightly_linux-aarch64_repeated``
    * ``nightly_linux-rhel_repeated``
    * ``nightly_win_rep``

  * **覆盖率：**

    * ``nightly_linux_coverage``：构建并测试代码，同时分析 C/C++ 和 Python 代码覆盖率。

      * 结果会导出为 Cobertura 报告。

* **打包作业**（每晚运行，结果会打包为归档文件）：

  * ``packaging_linux``
  * ``packaging_linux-rhel``
  * ``packaging_windows``

另外还有两个构建集群为 ROS / ROS 2 生态系统提供支持，包括源码包和二进制包构建、持续集成、测试及分析。

有关详情、常见问题和故障排查，请参阅 :doc:`构建集群 <Build-Farms>`。

覆盖率运行说明
^^^^^^^^^^^^^^

ROS 2 功能包的组织方式决定了：某个功能包的测试代码不一定全部位于该功能包内部，也可能位于其他功能包中。换句话说，在测试阶段，一个功能包可能会执行属于其他功能包的代码。

为了达到 ROS 2 核心功能包全部可用代码的覆盖率，建议使用一组固定的推荐仓库进行构建。该仓库集合定义在 Jenkins 覆盖率作业的默认参数中。

.. _read-coverage-report:

如何读取构建集群报告中的覆盖率
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

查看某个功能包的覆盖率报告：

* ``ci_linux_coverage`` 构建完成后，点击 ``Coverage Report``。
* 向下滚动到 ``Coverage Breakdown by Package`` 表格。
* 查看表格第一列 ``Name``。

构建集群中的覆盖率报告包含 ROS 工作空间中使用的所有功能包。同一个功能包可能对应不同路径：

* 名称格式为 ``src.*.<repository_name>.<package_name>.*`` 的条目，对应功能包针对自身源代码运行的单元测试。
* 名称格式为 ``build.<repository_name>.<package_name>.*`` 的条目，对应功能包针对构建或配置期间生成文件运行的单元测试。
* 名称格式为 ``install.<package_name>.*`` 的条目，对应其他功能包测试运行产生的系统测试/集成测试。

.. _calculate-coverage-rate:

如何根据构建集群报告计算覆盖率
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

使用自动脚本获取合并后的单元测试覆盖率：

* 从 ``ci_linux_coverage`` Jenkins 构建中复制构建 URL。
* 下载 `get_coverage_ros2_pkg <https://raw.githubusercontent.com/ros2/ci/master/tools/get_coverage_ros2_pkg.py>`__ 脚本。
* 执行脚本：``./get_coverage_ros2_pkg.py <jenkins_build_url> <ros2_package_name>``（参阅 `README <https://github.com/ros2/ci/blob/master/tools/README.md>`__）。
* 从脚本输出的最后一行 ``Combined unit testing`` 中获取结果。

另一种方法是从覆盖率报告中手动计算合并后的单元测试覆盖率：

* ``ci_linux_coverage`` 构建完成后，点击 ``Cobertura Coverage Report``。
* 向下滚动到 ``Coverage Breakdown by Package`` 表格。
* 在第一列 ``Name`` 中，查找以下条目（其中 ``<package_name>`` 是正在测试的功能包名称）：

  * 对于所有符合 ``src.*.<repository_name>.<package_name>.*`` 模式的目录，记录 ``Lines`` 列中的两个绝对数值。
  * 对于所有符合 ``build/.<repository_name>.*`` 模式的目录，记录 ``Lines`` 列中的两个绝对数值。

* 对于选中的每一行，第一个数值表示已测试的代码行数，第二个数值表示代码总行数。汇总所有行，分别计算已测试代码行数总和和待测试代码行数总和，再用前者除以后者即可得到覆盖率。

.. _measure-coverage-locally:

如何在本地使用 lcov 测量覆盖率（Ubuntu）
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

要在自己的计算机上测量覆盖率，请安装 ``lcov``：

.. code-block:: console

     $ sudo apt install -y lcov

本节其余内容假设你正在 colcon 工作空间中操作。使用覆盖率标志以 Debug 模式编译。可以使用 colcon 参数将构建范围限定到特定功能包：

.. code-block:: console

     $ colcon build --cmake-args -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="${CMAKE_CXX_FLAGS} --coverage" -DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} --coverage"

``lcov`` 需要一个初始基线，可以通过以下命令生成。请根据需要修改输出文件位置：

.. code-block:: console

     $ lcov --no-external --capture --initial --directory . --output-file ~/ros2_base.info

运行与你的覆盖率测量相关的功能包测试。例如，同时测量 ``rclcpp`` 和 ``test_rclcpp``：

.. code-block:: console

     $ colcon test --packages-select rclcpp test_rclcpp

使用类似命令捕获 lcov 结果，但这次去掉 ``--initial`` 标志：

.. code-block:: console

     $ lcov --no-external --capture --directory . --output-file ~/ros2.info

合并跟踪文件 ``.info``：

.. code-block:: console

     $ lcov --add-tracefile ~/ros2_base.info --add-tracefile ~/ros2.info --output-file ~/ros2_coverage.info

生成 HTML 报告，以便直观查看并标注已覆盖的代码行：

.. code-block:: console

    $ mkdir -p coverage
    $ genhtml ~/ros2_coverage.info --output-directory coverage
