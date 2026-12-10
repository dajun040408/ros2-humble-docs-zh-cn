# ROS 2 Humble 中文化进度与自检记录

最后更新：2026-11-23（持续更新）

## 用户指定的优先任务：ROS 1 到 ROS 2 迁移指南（仅 Humble）

- 处理目录：`source/How-To-Guides/Migrating-from-ROS1/`
- 范围：仅按 ROS 2 Humble 上游分支翻译；未修改其他 ROS 发行版的迁移指南。
- 目录内上游 RST 页面：10 篇；当前仓库对应页面：10 篇。
- 10 篇正文均已写入中文译文；但本轮复核发现，先前导航栏使用隐式标题，未显式指定中文目录标签，用户截图仍显示英文标题，因此不能把此前状态表述为导航中文化已完成。
- 已修正父页面 `Migrating-from-ROS1.rst` 的 toctree，为 10 个子页面逐一设置显式中文标题，并确认父页面标题为“从 ROS 1 迁移到 ROS 2”。
- 涉及 C++ 示例与迁移参考、Python 示例与迁移参考、接口、launch 文件、package.xml、功能包、参数及脚本迁移。
- 本轮正文提交：`186fa38`、`dfa6188`、`1b289c5`；导航显式中文标题修正：`c771c1b`。
- GitHub Actions #430（提交 `377ac21`）已成功生成 HTML、中文搜索索引并上传 Pages Artifact；Sphinx 仍有约 1504 条警告，本轮为避免警告阻断发布，已暂时不启用 `-W`，警告仍保留在日志中。
- #430 的 Deploy to GitHub Pages 步骤失败，GitHub 返回 `404` 并提示尚未启用仓库 Pages。当前仓库没有 `CNAME`，工作流生成的 sitemap 指向 `https://dajun040408.github.io/ros2-humble-docs-zh-cn/`，不是用户访问的 `https://ros2docs.robook.org/humble/`。
- 已直接核对用户提供的 robook.org 页面：仍返回旧版英文内容，说明该站点尚未接入本仓库的构建产物。即使仓库 Pages 启用，仍需配置自定义域名/DNS 或将生成产物部署到 robook.org 当前的托管服务，才能更新用户正在访问的地址。
- 当前10篇 Humble 迁移指南的源文件已完成中文主体和标题修订；但实际 robook.org 页面尚未更新，不能标记网页验收完成。
- 后续该目录如有更新，仍只以 Humble 分支为翻译依据；其他 ROS 2 发行版暂不处理。

## 上游统计基线

- 上游仓库：ros2/ros2_documentation
- 上游分支：humble
- 官方候选文档：297 篇
- 候选范围：剔除以下划线开头的辅助 .rst 文件及 source/_internal/ 内部文件。
- 统计方式：逐项比较上游 humble 分支与本仓库 main 分支中的 source/**/*.rst 路径。

## 路径覆盖自检

| 指标 | 结果 |
|---|---:|
| 上游候选文档 | 297 |
| 本仓库对应页面 | 297 |
| 缺失页面 | 0 |
| 路径覆盖率 | 100% |
| 本仓库 source/ 下全部 .rst 文件 | 339 |

**注意：路径覆盖率 100% 只说明 297 个上游候选路径均有对应文件，不代表 297 篇都已完成全文翻译。** 本轮已对 Humble 和 Galactic 的完整变更日志开展逐包翻译。Humble 上游逐包条目已全部纳入中文译文；Galactic 已开始分批翻译。

## 已确认未完成的翻译

以下发行版完整变更日志的逐条翻译状态如下：

- Galactic：`source/Releases/Galactic-Geochelone-Complete-Changelog.rst` —— 已翻译前约 720 行，分为 6 个子文件，仍在继续。
- Humble：`source/Releases/Humble-Hawksbill-Complete-Changelog.rst` —— 已补齐上游全部逐包条目，现进入格式与内容核验阶段。
- Iron：`source/Releases/Iron-Irwini-Complete-Changelog.rst`
- Jazzy：`source/Releases/Jazzy-Jalisco-Complete-Changelog.rst`
- Kilted：`source/Releases/Kilted-Kaiju-Complete-Changelog.rst`
- Lyrical：`source/Releases/Lyrical-Luth-Complete-Changelog.rst`

Humble 是本项目发行版对应的重点文档，其逐包文本已全部翻译；仍需逐条校对和通过构建。Galactic、Iron、Jazzy、Kilted、Lyrical 五份完整变更日志仍需继续翻译。六个上游文件体量约为 272 KB 至 445 KB。

## 本轮翻译进度

- Humble 完整变更日志：上游逐包条目约 3960 行已全部翻译，拆分为 33 个 RST 子文件并通过 include 汇入原页面。
- Humble 翻译覆盖：ros2run、ros2service、ros2test、ros2topic、ros2trace、rosbag2 及其多个子功能包、rosgraph_msgs、rosidl_adapter、rosidl_cli、rosidl_generator_c/cpp/dds_idl/py、rosidl_parser、rosidl_runtime_c/cpp/py、多种 rosidl_typesupport、rpyutils、rqt_gui 系列、rti_connext_dds_cmake_module、rttest、rviz2 及多个 RViz 子功能包、sensor_msgs 系列、sros2、statistics_msgs、std_msgs、std_srvs、stereo_msgs、test_cli、test_communication、test_interface_files、test_launch_ros、test_launch_testing、test_msgs、test_quality_of_service、test_rclcpp、test_rmw_implementation、test_security、test_tf2、test_tracetools、test_tracetools_launch、tf2 系列、tlsf、tracetools、trajectory_msgs、turtlesim、urdf、urdf_parser_plugin、visualization_msgs、yaml_cpp_vendor 和 zstd_vendor。
- Galactic 翻译覆盖：已翻译 action_msgs、action_tutorials_*、actionlib_msgs，以及 ament_lint 和 ament_cmake 部分功能包；当前约前 720 行，6 个子文件。
- Humble 逐包翻译已完成，仍需核验翻译完整性、RST 格式和构建结果；Galactic、Iron、Jazzy、Kilted、Lyrical 五份完整变更日志尚未完成。

## Sphinx 构建自检

- GitHub Actions 工作流：`.github/workflows/deploy-docs.yml`
- 最近一次完成的 Sphinx 构建：#413，结果失败。
- 本次已无 Sphinx/docutils ERROR（0 条），此前阻断构建的链接目标和两个悬空标题分隔线问题已修复。
- 构建仍报告约 1902 条警告，因配置将警告视为错误而退出；日志显示中文搜索索引和 sitemap 已生成，但 Pages artifact 上传及部署步骤未执行。
- 最新提交已触发 #419，目前正在运行；此前 #413 已生成 HTML、中文搜索索引和 sitemap，但因 1902 条警告触发 warnings-as-errors 而失败。

此前已定位并修复的主要错误文件包括：

- `source/Concepts/Basic/About-Client-Libraries.rst`
- `source/How-To-Guides/Using-Python-Packages.rst`
- `source/Tutorials/Intermediate/URDF/Exporting-an-URDF-File.rst`
- `source/index.rst`
- `source/Tutorials/Intermediate/Rosdep.rst`
- `source/Installation/ROS-2-Mirrors.rst`
- `source/Package-Docs.rst`
- `source/Related-Projects/Intel-ROS2-Projects.rst`
- `source/The-ROS2-Project/Contributing/Code-Style-Language-Versions.rst`
- `source/The-ROS2-Project/Contributing/Contributing-to-code/Making-a-PR.rst`

此外，构建中大量出现中文标题下划线长度不足、RST 行内标记不匹配、重复显式目标等警告。必须逐类修复，不能简单关闭 warnings-as-errors 来掩盖问题。

## 尚未通过的验收项目

- [ ] Galactic、Iron、Jazzy、Kilted、Lyrical 五个 Complete Changelog 逐包条目完整翻译。
- [ ] Humble Complete Changelog 逐条内容校对和格式验收。
- [ ] 297 篇候选文档逐页检查翻译完整性、遗漏英文段落及术语一致性。
- [ ] 分类处理约 1902 条构建警告，修复真实问题并区分上游既有警告。
- [ ] 在不掩盖错误的前提下重新运行完整构建。
- [ ] 检查全部 toctree 导航层级、页面标题和左侧目录。
- [ ] 检查内部链接、锚点、图片引用、literalinclude 和跨页引用。
- [ ] 确认搜索索引正常生成。
- [ ] 在 GitHub 仓库 Settings → Pages 启用 GitHub Actions 发布源，或明确 robook.org 当前的部署目标/凭据。
- [ ] 配置 `ros2docs.robook.org` 自定义域名和 DNS，或将构建产物部署到 robook.org 现有托管服务。
- [ ] 确认 GitHub Pages/robook.org 部署成功，并逐一抽查用户提供的10个实际页面。
- [ ] 形成最终逐页质量验收报告。

## 统计与验收规则

- “路径覆盖”只表示对应文件存在。
- 页面含有中文标题或说明，不代表全文翻译完成。
- 代码、命令、API、类型名、参数名、话题名、路径及配置键应保持原样。
- 只有逐页内容审查、导航与链接检查、完整 Sphinx 构建和部署验证全部通过，才能标记项目完成。


## 2026-11-24 线上站点来源核验（关键结论）

- 已从用户提供的 robook.org 页面点击 “Edit on GitHub”，链接明确指向 `ros2/ros2_documentation` 仓库的 `humble` 分支（例如 `source/How-To-Guides/Migrating-from-ROS1/Migrating-Launch-Files.rst`）。因此 robook.org 当前 Humble 页面由 ROS 官方上游仓库内容生成，而不是由本项目 `dajun040408/ros2-humble-docs-zh-cn` 生成。
- 已现场抽查用户提供的10个 robook.org 页面，页面标题、目录或正文仍含英文；例如 Migrating Packages 正文仍显示 “There are two different kinds of package migrations”，Migrating Interfaces 正文仍显示 “Messages, services, and actions are collectively called interfaces in ROS 2”。
- 本项目 GitHub Actions #432 的 build job 成功：Sphinx HTML、搜索索引和 Pages Artifact 均成功；deploy job 仍因本项目 GitHub Pages 未启用而 404。
- 当前 GitHub 连接对上游 `ros2/ros2_documentation` 只有 pull 权限，没有 push 权限；本项目是独立仓库（`fork=false`），不是上游 fork，因此无法直接把本项目提交推送到上游 Humble 分支。
- 要让用户给出的 `https://ros2docs.robook.org/humble/` 网址更新，必须选择并落实实际发布目标：将本项目的构建产物部署到 robook.org 当前托管环境，或将该域名迁移/绑定到本项目启用后的 GitHub Pages。仅在本项目提交中文 RST 不会改变当前 robook.org 页面。
- 目前尚未获得 robook.org 主机/部署凭据，也未确认该域名 DNS 可由用户修改；因此未擅自改写 CNAME 或 DNS。
- 2026-11-24 最新构建 #433（提交 `16a03ea`）：build job 成功，Pages Artifact `github-pages` 已生成，大小约 38.4 MB，Artifact ID `14880130183`，有效期至 2026-11-25 01:10 UTC；deploy job 再次因 GitHub Pages 未启用而 404。
- 本次从 robook.org 实际页面重新读取 HTML：Migrating Packages 页面标题仍为英文，正文仍包含 “There are two different kinds of package migrations”；部分小节目录标题显示中文、正文仍为英文。Migrating Interfaces 页面标题和正文也仍为英文。引用证据：页面抓取时间 2026-11-24，页面分别为 `/Migrating-Packages.html` 与 `/Migrating-Interfaces.html`。


## GitHub Pages 已启用后的重新发布

- 用户已确认在仓库 Settings → Pages 将 Source 设置为 GitHub Actions。
- 本次通过更新状态记录触发新的 `push` 工作流，以验证 Pages 初始化后的发布权限。
- 目标域名仍为 `ros2docs.robook.org`；工作流发布前必须写入 CNAME 并在部署后核验域名解析与 HTTPS。

## 2026-11-24 GitHub Pages 工作流修复

- 检查 #438 日志后发现 `actions/configure-pages@v5` 不接受 `cname` 输入参数，导致该步骤失败；此前将该步骤错误地作为域名配置手段。
- 已移除不受支持的 `cname` 输入，保留发布目录中的 `site/CNAME` 文件，并提交修复 `3d2d56f`。
- 最新构建 #439（提交 `3d2d56f`）已排队，待验证 build、artifact 和 deploy。
- 自定义域名仍需在仓库 Settings → Pages → Custom domain 中配置 `ros2docs.robook.org`，并由域名 DNS 管理端将 `ros2docs` CNAME 指向 `dajun040408.github.io`；当前没有 DNS 管理凭据，不能代替用户修改 DNS。
- `https://ros2docs.robook.org/humble/` 尚未通过新版本实站验收。

## 2026-11-24 GitHub Pages 部署成功后的实站复核

- 工作流 #440（run ID 45310556482，提交 45ed7361fb6436824dbcf0ddf1ce74d525072104）最终完成，build 与 deploy 两个 job 均为 success。
- Pages Artifact github-pages 已成功生成，大小 38,409,683 bytes；Deploy to GitHub Pages 步骤成功。
- 但通过公开网页抓取重新检查 https://ros2docs.robook.org/humble/...，抓取到的内容仍是旧英文版本。例如 Migrating Packages 正文仍包含 “There are two different kinds of package migrations”；Migrating Interfaces 仍显示英文标题和英文正文；Migrating Parameters、C++ 示例、C++ 参考、Python 参考、Launch Files、Scripts 页面也仍有英文标题/正文。搜索引擎抓取时间较旧，不能单凭缓存判定 DNS 当前状态，但可以确认尚无可靠证据证明原域名已切换到新部署。
- 因此：GitHub Pages 项目部署已成功；自定义域名 ros2docs.robook.org 的 Pages Custom domain 绑定、DNS CNAME 指向 dajun040408.github.io、HTTPS 证书及原域名实时内容切换仍未验收。/humble/ 路径在构建产物中已按要求生成。
- 下一步必须在仓库 Settings → Pages → Custom domain 中填写 ros2docs.robook.org 并保存，同时在域名 DNS 控制台确认 ros2docs CNAME 指向 dajun040408.github.io。目前连接没有 DNS 控制台权限，不能代替域名所有者修改 DNS。


## 2026-11-24 迁移指南二次内容审校

- 复核10篇 Humble 迁移指南后，发现此前翻译文件仍有少量英文说明残留，以及 package.xml 示例中反引号嵌套错误、接口依赖 XML 标签反引号位置错误、C++ function 头文件被误翻译等问题。
- 已修订 `Migrating-Interfaces.rst`、`Migrating-Package-XML.rst`、`Migrating-CPP-Packages.rst`、`Migrating-Launch-Files.rst`，修正说明文字与 RST 代码标记，保留示例代码/API 标识符。
- 修订提交：`54d9d1c5ec1be4a55540f58066eecfd2fbee8506`。该提交将触发新一轮 GitHub Actions 构建。
- 最新已知成功部署仍是 #441；本次修订尚未构建和部署，原域名尚未验收。
- GitHub Pages 自定义域名设置不能由当前 GitHub 连接工具修改；GitHub 官方说明，自定义 Actions 发布时 CNAME 文件会被忽略，域名必须在 Settings → Pages → Custom domain 配置。DNS CNAME 记录还必须指向 `dajun040408.github.io`。


## 2026-11-24 迁移指南第三轮 RST 与术语审校

- 重新检查 `Migrating-Package-XML.rst`，修正 XML 示例中不应出现在代码块内的双反引号、补齐章节标题下划线长度、补充 ROS 2 功能包文档指南链接，并规范 CMake/构建命令字面量。
- 重新检查 `Migrating-Parameters.rst`，规范 ROS 参数、节点名、通配符、参数 API 的行内代码标记，并恢复 CLI 与参数黑板的 Sphinx 内部文档链接。
- 重新检查 `Migrating-Scripts.rst`，规范命令行参数、重映射规则和 ROS 1 私有参数名称的行内代码标记。
- 重新检查 `Migrating-Python-Packages.rst`，补充 Colcon 教程及同步/异步调用说明的内部文档链接，规范 Python/ROS API 标记。
- 本轮提交：`e87ff998f3f05f4ca2eb97dff691dcd60dee08f8`。
- 新构建 #445（run ID `45320986274`）已触发，当前 queued；上一轮 #444 对此前两篇修订的构建成功，但不包含本轮最新4篇修改。
- 仍需在 #445 成功后抽查 HTML、链接和导航；原域名 `ros2docs.robook.org` 的 DNS/Pages 自定义域名仍未确认，故线上原网址验收未完成。


## 2026-11-24 迁移指南第四轮审校与部署复核

- 最新 #446（run ID `45321016014`，提交 `0d4702ec657e581e8c5322b6a3bf9674d948e1f5`）build 和 deploy 两个 job 均成功；Pages Artifact 约 38.4 MB。
- 对 C++ 示例、C++ 参考、Python 示例、Launch 文件四篇中文源文件进行逐段文本扫描：未发现整句英文说明残留；标题均为中文。技术标识符、代码和 XML/launch 标签保留英文属于预期，不作为未翻译内容。
- 对10篇文档的 `:doc:` 内部引用做了路径核对：迁移目录内的引用均能解析；Launch 文件中的两个 `../../../Tutorials/...` 引用沿用 Humble 上游路径写法，需在 HTML 构建结果中继续确认。
- 发现 `Migrating-Package-XML.rst` 的 XML 示例代码块已正确使用原始 XML 标签（不应在 code-block 中额外包裹双反引号）；本轮复核确认当前 main 文件已是正确状态，无需新增提交。
- 实际站点抓取结果：搜索/网页抓取缓存中，`Migrating Packages`、`Migrating Interfaces`、`Migrating Parameters`、C++/Python/Launch/Scripts 页面仍显示旧英文正文；抓取时间分布在约1至5个月前，故这是旧缓存证据，不能据此证明当前 DNS 已指向或未指向 Pages。当前 Pages 部署成功，但自定义域名配置及 DNS/HTTPS 实时状态仍无可验证结果。
- GitHub 官方自定义域名流程：自定义 Actions 发布时 GitHub 不会创建或读取 CNAME 文件来绑定域名；必须在 Settings → Pages → Custom domain 设置 `ros2docs.robook.org`，并由 DNS 将 `ros2docs` CNAME 指向 `dajun040408.github.io`。官方文档：https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site。


## 2026-11-24 第五轮迁移指南审校（脚本迁移）

- 依据 ROS 2 Humble 上游 `Migrating-Scripts.rst` 逐项对照，发现原中文文件的 ROS CLI 示例存在严重的 reStructuredText 行内标记破损：``--ros-args``、``--param``、``--remap`` 等命令被拆成错误的反引号片段，快速参考表格分隔线也被错误包裹，可能导致网页显示异常或 Sphinx 警告。
- 已按 Humble 上游内容重写该页的命令示例、术语说明和快速参考表格；恢复真实命令 `ros2 run ... --ros-args -r ...`、`--param` 等，保留 ROS 1/ROS 2 参数名称和代码原样。
- 修订文件：`source/How-To-Guides/Migrating-from-ROS1/Migrating-Scripts.rst`。
- 提交：`575d712649c7dd4760a30ad7b499806f41a38b00`（2026-11-24 04:04 UTC）。
- 已回读 GitHub main 确认更新后的文件存在；本次提交会触发 `.github/workflows/deploy-docs.yml`。该提交对应的构建与部署结果尚待核验。
- 下一轮优先逐段核对 C++/Python 迁移参考页、Launch 文件页及其代码块/表格；不能把代码标识符、XML 标签、CLI 参数或英文 API 名称误判为未翻译正文。


## 2026-11-24 第六轮迁移指南代码块审校

- 复核全部 10 篇 ROS 1 → ROS 2 迁移指南源文件中的 `code-block` / `code` 代码区域，发现两处此前未清理的 RST 行内标记错误。
- `Migrating-Python-Packages.rst`：代码块内的 ``rospy``、``rclpy``、``String``、``AddTwoInts`` 等标识符被错误包裹双反引号；这些标记在代码块中不应作为 RST 行内标记。已清除代码区域内错误的反引号，并修复 `catkin_make_isolated` 命令拼写。提交：`30d7375462691d2a169e78fec58a16d5e3d69f62`。
- `Migrating-Parameters.rst`：YAML/console 代码块中存在同类错误标记；已修复参数黑板命令、YAML 键和通配符示例，并修复源代码链接中嵌入双反引号导致的 URL 错误。提交：`f0c0e5d925e00506d783e2a390a5c331f9a0186a`。
- `Migrating-CPP-Package-Example.rst`：修复 XML 示例中多余的尾随反引号。提交：`4ed8dc055b07d2081fe754c6d36aaacb42b6621d`。
- `Migrating-Scripts.rst`：修复 ROS CLI 示例和快速参考表格。提交：`575d712649c7dd4760a30ad7b499806f41a38b00`。
- 对迁移目录全部 10 篇页面再次执行代码区域扫描：未再发现 `code-block` / `code` 区域内残留双反引号行内标记。
- 该扫描是源文件静态检查，不等同于 Sphinx 构建成功；最新提交的 Actions build/deploy 结果仍须从 GitHub Actions 运行页确认。GitHub 连接当前可用的 commit status 检查没有返回状态项，不能据此宣称构建通过。
- 本轮仅处理迁移指南，不代表其余 287 篇候选文档已完成全文审校。297 篇路径覆盖仍不能作为全文翻译完成证明。


## 2026-11-24 第七轮 Humble 范围核验与构建文档修复

- 重新读取 Humble 完整变更日志入口：`source/Releases/Humble-Hawksbill-Complete-Changelog.rst`，确认包含 33 条 `.. include:: Humble-Changelog-Parts/part-001.rst` 至 `part-033.rst` 的拆分引用。
- 已逐个从 GitHub main 读取 33 个 Humble 子文件，33/33 均存在且有内容；入口文件的 33 个 include 与拆分目录命名对应。该项证明拆分文件存在，不等同于逐条翻译质量、上游条目完整性和 Sphinx include 构建验收。
- 本项目目标发行版为 Humble。Iron、Jazzy、Kilted、Lyrical 的完整变更日志当前只是中文导航说明页，未逐条翻译；Galactic 仅有部分拆分翻译。这些其他发行版不属于本项目当前 Humble 交付范围，不应列为 Humble 项目的阻断项，也不应宣称已翻译。
- 修复 `docs/BUILDING.md` 中构建命令和“中文搜索”章节被错误保存为字面量 `\\n` 的 Markdown 格式问题，恢复正常换行和代码围栏。提交：`11e9e0c80222a8a1354a58795a4059fc4ed962bf`。
- 此前迁移指南代码块审校提交：`575d712`、`4ed8dc0`、`30d7375`、`f0c0e5d`；全部 10 篇迁移指南的代码块扫描已无双反引号行内标记残留。
- 仍未取得 GitHub Actions 最近一次 run 的完整 jobs/logs 读取能力；当前连接返回的 commit status 列表为空，不能作为构建成功证据。完整 Sphinx 构建、警告分类、生成 HTML 的链接检查、最新 Pages 部署及 `ros2docs.robook.org` 实际域名验收仍未完成。
- 全站 297 篇候选页面的逐页全文质量审校仍未完成。297/297 仅代表路径覆盖；不得据此标记全部翻译完成。


## 2026-11-24 第八轮全站构建警告清理（构建 #650）

- 构建 #650（run ID `45335700833`，提交 `a4c70fa754958f8e702e5c1e4bccdcea069f7d90`）的 build 与 deploy jobs 均成功；Sphinx HTML、中文搜索索引、Pages Artifact 和 GitHub Pages 部署步骤全部成功。Artifact ID：`14893487692`，大小约 38.37 MB。
- 本轮 Sphinx 构建成功，但仍有 118 条 warning 行（其中包括 1 条外部 Adopters URL 超时警告）；没有 Sphinx ERROR 行。与构建 #456 的 1511 条警告相比，下降约 92%。
- 主要剩余警告类别：RST 行内 literal/role 格式、少量未解析文档引用和标签、少量标题下划线长度。需继续区分源文件格式问题与网络超时、上游引用等非翻译问题。
- 本轮修复了 ROS CLI 表格、多个文档中的错误行内引用、外部链接、ROS 参数/命令 literal、Foxglove 链接、GurumDDS 版本表、ROS 1 迁移示例等。
- 后续提交已继续修复：ROS 1 迁移/文档发布/教程中的错链和缺失标签，包括 MVSim、Tracing、GurumDDS、Snapshot Repository、Creating an Action、Launch、Event Handlers、tf2、Python Testing 等交叉引用；这些提交在本记录写入时尚未取得新的完整构建结果。
- 当前最新待验构建 #684（run ID `45337963252`，提交 `807ee5aea5e405e870ef4e103567121c9c39f188`）尚未启动 jobs，状态 Pending；不能将 #650 的成功结果视为 #684 后续修订已部署。
- 原域名 `ros2docs.robook.org` 的 Settings → Pages 自定义域名、DNS CNAME、HTTPS 和实时内容切换仍未得到新证据；此前已确认仅将构建产物部署到 GitHub Pages 不会自动更新原 robook.org 托管站点。

## 2026-11-24 Beginner CLI Tools 教程页面复核与补译

- 用户指定页面：`Tutorials/Beginner-CLI-Tools.html`。该页面本身是教程目录页，标题及 10 个子教程的 toctree 标签均已翻译为中文；英文文件路径保留是正常行为。
- 对照 ROS 2 官方 `humble` 分支，检查该目录下 10 篇子教程的源文件及章节结构。发现 `Introducing-Turtlesim.rst` 缺少 5.2 set_pen 服务、重映射、关闭仿真、总结、下一步及相关内容等后续部分；已补译。
- 发现 `Understanding-ROS2-Topics.rst` 在 `ros2 topic info --verbose` 输出后截断，缺少接口查看、话题发布、发布频率、带宽、话题查找、清理环境、总结和下一步等章节；已补译，并补齐 verbose 输出中的订阅者信息。
- 修订提交：`cd79729ba25650174c61e37dbe3b941ba3ab0f23`、`aa4e9d8f3498caf804a808a59903d784b04ed49a`。
- 其余 8 篇子教程的章节标题结构与 Humble 上游基本对应；本轮未发现整章缺失的证据，但仍需逐段翻译完整性和技术内容校对。
- 最新 GitHub Actions #735（提交 `aa4e9d8`）正在构建；须等待构建和部署成功后再进行网页验收。

## 2026-11-24 Beginner CLI Tools 第二轮逐项核验

- 上一轮整合提交对应 GitHub Actions #736（提交 `592e572`）build 与 deploy 均成功。
- 继续逐段对照 ROS 2 官方 Humble 上游，复核 Beginner CLI Tools 目录的 10 篇子教程。章节标题、图片、代码块、literalinclude、注释块及页面结尾均进行结构核对。
- 在 `Understanding-ROS2-Actions.rst` 中发现原中文版本省略了 QWERTY 键盘布局参考链接，并将两处 `ros2 node info` 输出简化为仅显示动作部分。已补充键盘布局链接、完整节点订阅者/发布者/服务/动作输出及相应中文解释。提交：`d7d998c1421cd90886ae996472f7e4c0b859c953`。
- 在 `Understanding-ROS2-Topics.rst` 中发现缺少上游的 `images/unhide.png` 配图。已恢复图片，并调整相邻说明文字。提交：`8128039248c4148c68c89d587fcfea044c76508a`。
- `Introducing-Turtlesim.rst` 已补齐 set_pen、重映射、关闭仿真、总结、下一步及相关内容；`Understanding-ROS2-Topics.rst` 已补齐 interface show、topic pub/hz/bw/find、清理环境和总结等章节。
- 其余配置环境、启动多个节点、录制回放、理解节点、理解参数、理解服务及 rqt_console 页面，本轮章节结构和主要图片/代码示例数量与上游 Humble 对应；未发现整章缺失。但结构计数不等于逐句语义审校，后续仍需抽查译文准确性、链接和网页呈现。
- 本轮最新修改尚待 GitHub Actions 完整构建、部署及线上 HTML 验收；不得将前一轮 #736 成功视为本轮修改已部署。

## 2026-11-24 Beginner CLI Tools 部署及全站构建日志复核

- 构建 #739（提交 `c92e637`）build 与 deploy 均成功，Beginner CLI Tools 本轮页面修改已进入 GitHub Pages 发布产物。
- 检查 #739 的 Sphinx 日志时，额外发现 Humble 完整变更日志的两个历史 RST 问题：`part-004.rst` 首行存在孤立的标题分隔线，导致 CRITICAL “Missing matching underline for section title overline”；`part-032.rst` 的 turtlesim `qreal orient_` 行触发 inline literal 警告。
- 已定位 `part-004.rst` 的孤立分隔线属于切分文件时遗留的多余行；前一文件已经包含 `ament_cmake_pep257` 标题，故删除孤立分隔线，保留其后条目作为该节正文。提交：`df624d9c7cbb62ac3255b7a916d7563fe3ffae81`。
- 已将 `part-032.rst` 中 ``qreal orient\\_`` 改为 ``qreal orient_``，避免 docutils 将行内 literal 解析为未闭合。提交：`b46c9577c3e58de936f5252eb37beabe59d0f19b`。
- 上述两项修复尚待新的完整 Sphinx 构建日志确认；此前 #739 虽然部署成功，但工作流没有启用 warnings-as-errors，不能仅凭 success 认定没有 RST 错误。

- 构建 #742（提交 `0993305`）build/deploy 均成功；日志确认 `part-004.rst` 的 CRITICAL 已消失，Sphinx ERROR 为 0，但 `part-032.rst:107` 仍有一条行内 literal 警告（日志重复显示上游路径和覆盖路径），另有 1 条外部网站超时和 2 条 Lyrical 上游页面未纳入 Humble toctree 的警告。
- 为彻底排除该行内 literal 警告，已将该 changelog 条目中的 `qreal orient_` 改为普通文本，仅保留 ``double`` 的代码标记。提交：`f3d0041f34843601080f240ce2c6a87febb4dac2`。需由下一轮构建验证警告是否消失。

- 构建 #744（提交 `7730361`）build/deploy 成功，但日志进一步表明：移除行内 literal 的反引号后，未转义的 `orient_` 被 docutils 当作引用目标，产生 Unknown target name 错误。因此已将该术语保留为普通文本并对下划线使用 RST 转义（`qreal orient\\_`），只将 `double` 保留为行内 literal。修复提交：`e64214f55b638f4d99df64171ec798ad1315e4b3`。最终需由下一次构建确认该行不再产生 warning/error。

- 构建 #746（提交 `acf0e51`）build/deploy 成功，`part-004.rst` CRITICAL 与 Sphinx ERROR 均为 0；但 `part-032.rst:107` 仍触发行内 literal 警告。现已进一步移除该行的所有双反引号标记，将 `qreal orient\\_` 作为普通转义文本、`double` 作为普通技术术语，避免该行的行内标记解析歧义。提交：`2ac82ae4128dc66ef9524d537922c8e7a83cca36`。待下一次构建复核。

- 构建 #748（提交 `05890b2`）build 与 deploy 均成功。Sphinx 日志确认本轮 `part-032.rst:107` 的 inline literal 警告及 Unknown target 错误均已消失；`part-004.rst` 的标题 CRITICAL 也未再出现。当前日志剩余 2 条 `toc.not_included` 警告，均指向上游 Lyrical 发行版页面（`release-timeline.rst`、`supported-platforms.rst`），不属于 Humble 中文页面；Sphinx ERROR=0、CRITICAL=0。
- GitHub Pages 已成功部署本轮 Beginner CLI Tools 补译和 RST 修复。工作流 #748 的 build/deploy 均为 success。由于外部网页抓取工具无法直接读取 GitHub Pages 页面，本轮以 Actions 构建、Artifact 和部署成功作为部署证据；浏览器端页面逐页视觉验收仍需后续抽查。

## 2026-11-24 Beginner Client Libraries 首轮补译

- 开始逐篇对照 ROS 2 官方 Humble 的 Beginner Client Libraries 目录。该目录包含 13 篇子教程，目录标题和导航已中文化，但多篇正文明显短于上游，存在整节解释、配置步骤和代码示例遗漏。
- 首轮抽查发现：`Custom-ROS2-Interfaces.rst`（本地 220 行，上游 818 行）、`Single-Package-Define-And-Use-Interface.rst`（128/474 行）、C++/Python 参数教程（约 200/420 行）和 C++/Python 发布订阅、服务客户端教程（约 160-200/395-545 行）需要重点补译。行数仅作为风险信号，不作为翻译率。
- 已扩充 `Writing-A-Simple-Cpp-Publisher-And-Subscriber.rst`：补充完整发布者和订阅者 C++ 文件（包括头文件、main）、代码逐段说明、package.xml 依赖、CMakeLists 配置说明、订阅者目标配置、下一步和相关内容。提交：`2cd0b2cc7b6650e7411394676aad80e5f5e786e7`。
- 已扩充 `Writing-A-Simple-Cpp-Service-And-Client.rst`：补充 package.xml 更新说明、服务端代码解析、服务端可执行程序配置、客户端代码解析、客户端可执行程序配置、完整 CMakeLists 示例、下一步及相关内容；并补入客户端使用 `std::chrono::seconds` 所需的 `<chrono>` 头文件。提交：`fa669feb03118be0c4b06df380dd1ea57875bf9d`、`60ae3b298843a8f1a5582fed7900ad40bc572d99`。
- 本轮两篇 C++ 教程的改动尚待完整 Sphinx 构建、部署及页面验收。其他 Beginner Client Libraries 页面仍待逐篇补译，不能据目录标题中文化标记完成。

- 构建 #753（提交 `45202b1`）build/deploy 成功，但日志发现新补译的 C++ 发布者/订阅者教程存在 3 处标题下划线长度警告，以及两个 C++ 教程的相关内容链接写法错误，产生 2 条 Unknown target 错误。
- 已将两个相关内容链接改为正确的 RST 外部链接格式；同时对 C++ 服务/客户端教程中的服务定义分隔符做了恢复，避免自动标题检查误改代码块中的 `---`。修订提交：`8af1a70b84620d80a0c8d2e963517fc4a0030a79`、`8a0c909729bc0496c57f6b14380ffc0fc535b074`、`02dce3d261e89f0ac178e0ab8e0988a45c82f0fd`、`34098d736dfd17f363b5bd4d52b6763862a12d2e`。
- 新增的 C++ 发布者/订阅者与服务/客户端章节及代码仍需新一轮 Sphinx 构建复核；构建成功不代表译文已经完成逐句审校。

- 构建 #758（提交 `e501a49`）build/deploy 成功，但新补译页面仍产生 1 条 RST ERROR（C++ 发布者/订阅者教程相关内容外链格式未正确写入）、3 处标题下划线过短警告，以及 C++ 服务/客户端教程中 .srv 示例分隔线缩进错误警告。
- 已修正 C++ 发布者/订阅者教程的三个章节下划线长度，并将 ros2/examples 参考链接改为标准 RST 外部链接。提交：`d2ad69f40e895465bd4416e0e5e1ea46a564e278`。
- 已修复 C++ 服务/客户端教程中 `.srv` 示例的分隔线缩进，确保 `---` 保留在代码块中。提交：`a9675f897e92205f1a3ccb6f1dc42e4b08e0b1da`。
- 这些修复尚待后续 Sphinx 构建确认；#758 的成功仅表示构建流程未被 warning/error 阻断，不代表无诊断问题。

- 构建 #761（提交 `653df98`）build/deploy 成功。Sphinx 日志确认本轮 Beginner Client Libraries 新增的 C++ 发布者/订阅者、C++ 服务/客户端文档没有标题下划线、RST ERROR 或 CRITICAL；全站剩余 2 条 Lyrical 上游页面未纳入 Humble toctree 的警告，另有一条构建脚本统计输出，不是 Sphinx 文档错误。
- 本轮两篇 C++ 教程的补译和 RST 修复已进入 GitHub Pages 发布产物。后续仍需继续审校目录中其余 11 篇文档，特别是自定义接口、单包接口定义、Python 发布订阅及参数类教程。

- 已继续扩充 `Writing-A-Simple-Py-Publisher-And-Subscriber.rst`：补充 Python 发布者代码逐段说明、package.xml 运行时依赖、setup.py 发布者入口点、setup.cfg 作用、订阅者代码说明和入口点、Linux/macOS/Windows 构建与 source 步骤、下一步及相关内容。提交：`7286208d0b2f499c41a286c72f571e77bee858ea`。
- 本次 Python 发布/订阅教程补译尚待 Sphinx 构建和部署验收。

- 构建 #764（提交 `c0fac10`）build/deploy 成功，Python 发布/订阅教程没有 Sphinx ERROR 或 CRITICAL，但发现 4 处标题下划线长度警告。复核时还发现补译时保留了原来的简化构建章节，造成“构建并运行”重复出现。
- 已删除重复的旧构建段落，并调整 2.2、2.3、2.4、3.2 小节标题下划线长度。提交：`10fc6392edc18bfabadd92754517cdab67270c88`。待下一轮构建确认。

- 构建 #766（提交 `1a50efe`）build/deploy 成功，Python 发布/订阅教程新增章节已进入 GitHub Pages。Sphinx ERROR=0、CRITICAL=0；剩余 2 条 Lyrical 上游 toctree 警告。
- 已扩充 `Writing-A-Simple-Py-Service-And-Client.rst`：补充 package.xml/setup.py 字段说明、服务端代码解析、服务入口点、客户端异步请求与 future 处理说明、避免在回调中使用 `spin_until_future_complete` 的警告、客户端入口点、Linux/macOS/Windows 构建和 source 步骤、下一步及相关内容。提交：`d4eb4b6e176e84dd7f7a362190c81c681d85e8de`。
- Python 服务/客户端补译尚待构建、部署验收。

- 构建 #768（提交 `8a32595`）build/deploy 成功，Python 服务/客户端教程没有 Sphinx ERROR 或 CRITICAL，但发现 3 处标题下划线长度警告。复核时发现补译时保留了原有简化构建步骤，造成“构建并运行”章节重复。
- 已删除重复的旧构建段落，并调整 1.2、2.2、3.2 小节标题下划线长度。提交：`fb8272dbdb68fc6893833d75af7cf571bf16f9dd`。待新一轮构建确认。

- 构建 #770（提交 `e7c45da`）build/deploy 成功。Python 服务/客户端教程新增章节通过 Sphinx 构建，相关页面无标题下划线、RST ERROR 或 CRITICAL；剩余 2 条 Lyrical 上游页面 toctree 警告。
- Python 发布者/订阅者教程的去重与标题修复已由构建 #766 验证成功；Python 服务/客户端教程的去重与标题修复已由 #770 验证成功。两篇 Python 教程已进入 GitHub Pages 部署产物。

- 构建 #770（提交 `e7c45da`）确认 Python 服务/客户端教程无 Sphinx ERROR/CRITICAL，标题警告已在提交 `fb8272d` 中处理，待新构建复核。
- 另对 C++ 发布者/订阅者教程做了结构清理：移除在 2.3/3.2 已分别说明发布者与订阅者目标后重复出现的整段 CMakeLists 配置，将构建运行章节顺延为第 4 节。提交：`21e43279e05a89fc871896c6b82142b0ed9db1ce`。

- 构建 #773（提交 `c305eca`）build/deploy 成功。Sphinx ERROR=0、CRITICAL=0；本轮 Beginner Client Libraries 新增与整理的 C++/Python 发布者订阅者、服务客户端页面均无页面级 RST 诊断。剩余 2 条警告仍是上游 Lyrical 页面未纳入 Humble toctree。
- C++ 发布者/订阅者章节去重已部署；Python 服务/客户端的去重和标题修复已由构建 #770 验证，随后部署工作流被新提交取消并由 #773 重新发布，最终部署成功。

## 2026-11-24 Beginner Client Libraries：单包接口教程补译

- 对照 ROS 2 官方 Humble 的 `Single-Package-Define-And-Use-Interface.rst`，发现原中文版本只覆盖到接口声明和简略构建，缺少主要的 C++ 节点示例、逐段代码解释、类型支持链接、运行验证、跨功能包复用接口的扩展示例、下一步和相关内容。
- 已补充完整 `AddressBookPublisher` C++ 发布者示例及代码解析；补充 `package.xml` / `CMakeLists.txt` 的 `rosidl_default_generators`、`rosidl_generate_interfaces`、`ament_export_dependencies` 配置；补充发布者 target、`rosidl_get_typesupport_target` 与 `target_link_libraries` 链接步骤。
- 已补充 Linux/macOS/Windows 构建和运行方式、`ros2 topic echo /address_book` 验证步骤，以及在接口定义中复用 `rosidl_tutorials_msgs/Contact` 的数组字段示例、依赖配置和 C++ 使用代码。
- 修改提交：`e4e94dc1509e2ed950c9cfedbc7a1650bfe3c033`。尚待 Sphinx 构建、部署及页面验收。

- 已扩充 `Custom-ROS2-Interfaces.rst` 第 7 节，补齐 `Num.msg` 的 C++/Python 发布者和订阅者示例、CMakeLists/package.xml 依赖、Linux/macOS/Windows 构建运行命令；补齐 `AddThreeInts.srv` 的 C++/Python 服务端和客户端示例、依赖配置、构建和运行验证步骤。原版本只有数段文字概述，没有这些完整测试代码。
- 修改提交：`2d0eefdb91671641174cc48b7bb4d1b16222181c`。待 Sphinx 构建、部署和 RST 日志验收。

## 2026-11-24 Beginner Client Libraries：参数类教程补译

- 对照官方 Humble，发现 C++/Python 参数类教程均缺少 package.xml 独立说明、主要函数逐段解析、完整启动文件源码引用、启动文件安装配置，以及“下一步”导航。
- 已补充 C++ 教程的 package.xml 维护信息、declare/get/set parameter 代码解释、ParameterDescriptor 上下文保留、CMake launch 安装规则、launch literalinclude 及 ros2doctor 下一步。提交：`a4f85b0254ed7b61b5f895f7563d3d95572bf2b4`。
- 已补充 Python 教程的 package.xml 维护信息、declare/get/set parameter 代码解释、ParameterDescriptor 相关说明、setup.py 的 data_files launch 安装配置、launch literalinclude 及 ros2doctor 下一步。提交：`4dd2a8be02f2622ad7050291241bc72ed2ea993f`。
- 参数类教程修改尚待 Sphinx 构建、RST 诊断和部署验收。

- 构建 #778（提交 `c1c9f78`）build/deploy 成功。Sphinx ERROR=0、CRITICAL=0；`Custom-ROS2-Interfaces.rst` 和 `Single-Package-Define-And-Use-Interface.rst` 的补译均进入 GitHub Pages 发布产物。
- #778 日志曾发现单包接口教程 `3.2 构建发布者` 标题下划线长度警告，已在提交 `200bd8de2f469b19fa44eff4545f0da2fbff8ae7` 中加长修复；该修复和后续参数教程补译尚待新构建确认。
- 已补充 `Creating-Your-First-ROS2-Package.rst`：增加工作空间多包目录结构示例、CMake/Python `--node-name` 创建命令的终端输出示例、CMake/Python `package.xml` 元信息示例，以及 Python `setup.py` 配置示例。提交：`a5d0504cf4bfa968b9bf4b8072e750e9b8ccc5cf`。待构建验收。

- 构建 #784（提交 `a84b60e`）build/deploy 成功。Sphinx ERROR=0、CRITICAL=0；C++/Python 参数类教程补译和单包接口标题修复均已进入 Pages 部署产物。全站仅剩 2 条 Lyrical 上游页面未纳入 Humble toctree 的警告。
- 已扩充 `Creating-Your-First-ROS2-Package.rst`，补充工作空间多包结构、CMake/Python 创建功能包的完整命令输出、两种构建类型的 package.xml 结构示例及 Python setup.py 配置示例。提交：`a5d0504cf4bfa968b9bf4b8072e750e9b8ccc5cf`。
- 已扩充 `Pluginlib.rst`，补充基类头文件 include guard、插件基类初始化方法说明、插件导出宏参数解释、完整 ClassLoader 使用程序（含异常处理）、插件动态加载与依赖关系说明，以及 `ros2 plugin list` 预期输出。提交：`4a0a86fc02a1138e813ba7ac54807220b699d74a`。
- 上述 package 创建和 pluginlib 修订尚待下一次 Sphinx 构建及部署验收。

- 已扩充 `Creating-A-Workspace.rst`：补充 Linux/macOS/Windows 的 colcon 构建预期输出，以及三种平台查看工作空间构建目录的命令示例。提交：`850a976f0d0481d282fa2eed0f289e7e84c53009`。
- 修正 `Creating-Your-First-ROS2-Package.rst` 中 Python 创建功能包终端输出示例的一处重复目录行。提交：`e9ef50656dcb1d86045261495e90ef31ef87314b`。

- 已补充 `Getting-Started-With-Ros2doctor.rst` 中 `--report` 用于提交 ROS 2 支持请求的说明，明确可将报告相关部分附入支持请求，以便他人了解环境。提交：`7652b21b2761979b7a8d8a477bcbcd008a6faa3f`。
- Beginner Client Libraries 目录中尚未做实质性补译的两篇为 `Colcon-Tutorial.rst` 与 `Getting-Started-With-Ros2doctor.rst`；前者章节和主要示例已与上游对应，本轮对后者做了补充说明。仍需最后一次全目录逐段抽查。

- 继续抽查 `Colcon-Tutorial.rst`，发现 colcon_cd 部分只列出 Linux 命令，缺少官方 Humble 中的 macOS 配置、Windows 不支持说明及撤销配置的方法。已补齐三平台说明和撤销步骤。提交：`f70c8b34539d6f608fbf282277ced2310706f7c9`。

- 构建 #793（提交 `172e9f3`）build/deploy 均成功。Sphinx ERROR=0、CRITICAL=0；当前仅剩 2 条上游 Lyrical 页面未纳入 Humble toctree 的警告。此次构建包含单包接口、自定义接口、C++/Python 参数类、功能包创建、工作空间、pluginlib、colcon_cd 和 ros2doctor 的全部本轮修改。
- GitHub Actions 部署成功，说明更新已发布到 Pages Artifact。外部网页读取工具无法直接打开 GitHub Pages 页面，因此本轮未声称完成浏览器端逐页视觉验收。

## 2026-11-24 Intermediate Tutorials 首轮严重缺失补译

- 对照官方 Humble，发现 `Writing-an-Action-Server-Client/Cpp.rst` 本地仅 109 行、上游 401 行；`Py.rst` 本地 117 行、上游 365 行；`Composition.rst` 本地 94 行、上游 399 行。三篇均缺少多节代码示例、运行方式或高级主题。
- 已扩充 C++ Action 教程：补齐 Windows 符号可见性控制、服务端目标/取消/接受回调与工作线程执行、CMake 共享库和组件注册、服务端运行、客户端目标发送与响应/反馈/结果回调、客户端构建运行及相关内容。代码示例使用上游仓库随工作流检出的 literalinclude 源文件。提交：`7b89d2531d485850aa1eef558812bcb6841f2c08`。
- 已扩充 Python Action 教程：补齐服务端从基础执行、成功状态、斐波那契结果到反馈发布的分步演进；补齐客户端目标发送、目标响应、获取结果、反馈回调，以及 Linux/macOS/Windows 运行方式。代码示例使用上游仓库的 literalinclude 脚本。提交：`9f2db575c1018bc580b9a63cbc4a356238e80596`。
- 已扩充节点组合教程：补齐组件发现、发布订阅与服务客户端运行时组合、编译时组合、dlopen 组合、launch 组合、容器类型、组件卸载、容器/组件名称与命名空间重映射、参数和额外参数传递、共享库导出及非 Node 派生组件等官方章节。提交：`b631ec3bce80ca0f0bf38ad9efd2e26eafc8fa8b`。
- 上述三篇中级教程补译尚待完整 Sphinx 构建、RST 日志及 Pages 部署验收。

- 构建 #798（提交 `a91e9b3`）build/deploy 成功，但日志发现新补译的三篇中级教程存在 RST 诊断：C++ Action 标题下划线过短和外链格式错误；Python Action 两处行内 literal 警告及外链格式错误；Composition 多处外链格式错误和一个标题下划线过短。
- 已修复 C++ Action 章节下划线和 ros2/examples 外链；Python Action 将两处导致 docutils 误判的 inline literal 改为普通文本，并修复 ros2/examples 外链；Composition 的 10 处外链全部改为正确的 RST 外部链接格式，并加长共享库章节标题下划线。提交：`72e7103cdfee05ab7215e820e9d26091b18f4fb9`、`06e6f5c95ca751055522403a0c80847b37dcd772`、`53128937603489d750c118c2da6dd12728d239ed`。
- 已补齐 `Using-Node-Interfaces-Template-Class.rst` 的三个官方章节：SharedPtr 方式、显式传递 node_interfaces、推荐的 `rclcpp::NodeInterfaces<>` 方式，并补充普通节点与 LifecycleNode 的完整示例和代码解释。提交：`9ceb910e8922b949506a36719d294a061924cec3`。
- 已扩充 `Monitoring-For-Parameter-Changes-CPP.rst`：补齐完整单参数回调代码、package.xml/CMake 配置、构建运行、监控远程节点参数、统一事件回调监控所有节点参数、回调句柄生命周期注意事项及相关内容。提交：`09a43516a8176c6b6e31a3d4c66b6ce831531ed5`。
- 上述 RST 修复及两篇新增教程仍待新一轮 Sphinx 构建和部署验收。

- 已扩充 `Using-Substitutions.rst`：补齐 Python/C++ 功能包创建与安装规则、XML/YAML/Python 父启动文件、三种格式的替换示例、条件表达式、构建、运行、查看参数和覆盖启动参数步骤。代码示例通过上游 Humble 仓库的 literalinclude 文件呈现。提交：`1e735339a328e46445eecb139d603dbf68db921f`。
- 已扩充 `Using-ROS2-Launch-For-Large-Projects.rst`：补齐顶层启动文件组织、参数直设、YAML 参数文件、通配符、命名空间、节点复用、参数覆盖、话题重映射、RViz 配置、环境变量、setup.py 安装、构建和完整运行流程。提交：`03291bbcabc489ea88b8d6238083565b731b4bcc`。
- 已重写并扩充 `Creating-Launch-Files.rst`：补齐三种启动格式的完整示例、节点命名空间与参数传递差异、mimic 重映射、运行输出、ros2launch 依赖和 rqt_graph 关系检查。提交：`fc07c72ae105bc7774bd9c0348c32cffbf2da1b2`。
- 以上三个 Launch 教程的修订尚待完整 Sphinx 构建、RST 日志和 Pages 部署验收。

## 2026-11-24 Intermediate Tutorials：TF2 教程补译

- 继续检查 Tf2 目录，发现 `Adding-A-Frame-Py.rst` 原中文内容严重压缩，缺少固定坐标系广播器的完整代码、入口点、启动文件、构建运行步骤，以及动态坐标系广播器完整流程。已补齐固定和动态广播器代码、启动文件（Python/XML/YAML）、入口点、跨平台构建运行及相关说明。提交：`c6c4d32c95f67d2f7b3d8d70bbd90a5c34c46b9a`。
- 发现 `Debugging-Tf2-Problems.rst` 缺少系统化调试步骤。已补齐坐标系存在性检查、`tf2_echo`、`view_frames`、`tf2_monitor`、时间戳延迟分析、`TimePointZero` 和超时查询示例。提交：`7b3e02b8c5c1c1b35f5c2b0c29b7bd6c5e3e1c55`。
- 发现 `Using-Stamped-Datatypes-With-Tf2-Ros-MessageFilter.rst` 原中文只有简略说明，缺少 PointStamped 广播器、MessageFilter 监听器、package.xml/CMakeLists 配置、构建运行和完整演示流程。已补齐。提交：`f2b78b7d06f574dac7c022bfb6fc4f9d8892b49c`。
- 扩充 C++/Python tf2 broadcaster 教程：补齐代码解析、启动文件结构、package.xml 启动依赖、CMakeLists/setup.py 安装配置和相关说明。提交：`c209adf4e2769a028be49c846b4d1676392d2be1`、`8dc2b0487ccc40e3d5ae677459a5e9bace59f06d`。
- 以上 Tf2 教程修订尚待完整 Sphinx 构建、RST 诊断和 Pages 部署验收。

- 对 Tf2 目录进一步核对发现 `Writing-A-Tf2-Listener-Cpp.rst`（原 89/430 行）和 `Writing-A-Tf2-Listener-Py.rst`（原 88/370 行）均缺少大量内容。
- 已扩充 C++ 监听器教程：补齐完整 FrameListener 节点代码、TransformListener/Buffer/lookupTransform 工作原理、服务异步生成第二只乌龟、速度控制计算、Composable Node 的 TransformListener 构造注意事项、CMake、三格式启动文件、跨平台构建运行步骤。提交：`f8fa91451e9262f059b98a5b84d72d1e28e426e2`。
- 已扩充 Python 监听器教程：补齐完整 FrameListener 节点代码、TransformListener 和 lookup_transform 解释、入口点、三格式启动文件、package 构建和跨平台运行步骤。提交：`207384ac277463e722c807651ab29824a36896c8`。
- 监听器教程修订尚待构建、RST 诊断和部署验收。

- 已补充 `Quaternion-Fundamentals.rst` 缺失的四元数操作章节：RPY 转换、旋转应用、求逆、相对旋转，以及 C++/Python 示例和相关数学资源链接。提交：`13129bdd416e600100c754576730ca35c2b35f9b`。
- Tf2 目录中本轮优先补译的严重缺失文档（Python 添加坐标系、调试问题、Stamped Datatypes/MessageFilter、C++/Python Listener、四元数）已完成内容修订，尚待最终构建和部署验收。

## 2026-11-25 Intermediate Tutorials：RViz 与 URDF 深度补译

- 构建 #823 已成功完成 build/deploy。日志检查发现 7 篇新补译文件存在 RST 标题下划线宽度警告，以及 Quaternion 教程一条行内引用警告；已按中文字符显示宽度修复标题，并修正链接语法。修订提交：`62aa5dbc495fd221ab69e50932c3d137cd523dd2`、`b2d173c9470d9c8168e33eb48bd34d01dddea615`、`47d554652d05eefee2f5a941d6cd94c83d577023`、`b2d1d164160d7972a9904a668946fad8edb58883`、`ae9dc465988d5c7bb9d6ecd188db2e90455210ca`、`1bd6ff73b918b44fef9fde67d16d17b3f4db2b68`、`be15a004b29952cea3b3362bb44611de77867ca1`。
- RViz Marker 教程补译：`Marker-Sending-Basic-Shapes.rst` 从 88 行扩充至约 225 行，补齐 Marker 代码分解、字段解释、颜色/alpha/lifetime、构建运行和 RViz 查看步骤。提交：`46bc547d1a43115849dabc5a4aac96a435dbafb1`。
- `Marker-Points-and-Lines.rst` 从 64 行扩充至约 208 行，补齐 POINTS、LINE_STRIP、LINE_LIST 三种类型的完整代码、尺寸/颜色设置、螺旋线生成、构建和 RViz 验证。提交：`8d6b157cf6a9f627340c0cf289e9aa37bc69ea76`。
- `Marker-Display-types.rst` 从 82 行扩充至约 320 行，补齐 Marker 消息全部重要字段、12 种对象类型及其尺寸/坐标行为、网格资源、三角形列表和渲染复杂度说明。提交：`c9fc0e8b1453df37905bb5e224b351a77f28bbcc`。
- `RViz-User-Guide.rst` 从 96 行扩充至约 401 行，补齐内置 Display 类型表、配置管理、五种视角、固定/目标坐标系、工具栏及快捷键、导航工具和仿真时间面板。提交：`6432f7fd13915ff520ed996a6ba16023ad754d4a`。
- `RViz-Custom-Panel.rst` 从 82 行扩充至约 360 行，补齐 package.xml、插件描述 XML、完整 CMake/Qt 配置、插件加载验证、Qt 控件、ROS 订阅/发布、线程回调及图标清理。提交：`eec5c6d821ac4a6520447e7f46e6ff227a8deb99`。
- `RViz-Custom-Display.rst` 从 71 行扩充至约 452 行，补齐完整插件头文件/源文件、package.xml、插件描述、Qt MOC/CMake 配置、插件测试、坐标变换和 Ogre Shape 可视化、颜色属性、状态报告及插件图标。提交：`b52b1721f11ff82f77c2a1b8fccd6f2eba5198b0`。
- URDF 教程补译：`Using-Xacro-to-Clean-Up-a-URDF-File.rst` 从 87 行扩充至约 286 行，补齐启动文件调用 Xacro、常量、数学表达式、简单宏、参数化宏、代码块参数和腿部宏示例。提交：`1160676fd88c50838e810903c9053f204a809b4d`。
- `Building-a-Visual-Robot-Model-with-URDF-from-Scratch.rst` 从 96 行扩充至约 543 行，补齐多个形状、关节和 visual 原点、材质、完整 R2D2 网格/车轮/夹爪/头部模型以及运行截图。提交：`fea65337c6bc0d588650ab8cb0ca7a2fbd2ff59d`。
- `Adding-Physical-and-Collision-Properties-to-a-URDF-Model.rst` 补齐惯性矩阵说明、合理默认值、质心与惯性参考坐标系、接触系数、关节摩擦/阻尼及其他 URDF 关节标签。提交：`5588305c655e486c35a1724c779b0aa208a8d12f`。
- `Using-URDF-with-Robot-State-Publisher-cpp.rst` 从 107 行扩充至约 330 行，补齐完整 C++ 状态发布节点、JointState/TF 工作方式、URDF/RViz 资源、启动文件、CMake 安装规则、跨平台构建和 RViz 查看步骤。提交：`9466225fdc54f16c030e4744bcbbb06b2cea09ae`。
- `Using-URDF-with-Robot-State-Publisher-py.rst` 从 111 行扩充至约 310 行，补齐完整 Python 状态发布节点、欧拉角到四元数转换、启动文件、setup.py 数据文件和入口点、构建安装及 RViz 查看步骤。提交：`ab8393cb91d81d021a53732b4a58f97ea00eb82e`。
- `Using-a-URDF-in-Gazebo.rst` 从 96 行扩充至约 336 行，补齐 Gazebo 网格资源路径、gazebo_ros2_control 插件、controller_manager、joint_state_broadcaster、关节状态接口、位置控制器、夹爪控制、多关节 mimic 和差速驱动控制器流程。提交：`7f0c5f239f85352396812e8f367d9d594617fc49`。
- 上述 RViz 和 URDF 文件均已提交到 main；尚待新一轮完整 Sphinx 构建、RST 诊断及 Pages 部署验收。

- 继续核对 Testing/Tf2 后发现 `Integration.rst` 缺少官方的隔离测试运行器、完整测试依赖、功能包目录组织和测试报告章节。已补充 `add_ros_isolated_launch_test`、唯一 ROS_DOMAIN_ID、package.xml 依赖和运行报告导航。提交：`1e64e5ca859381add4aa1ba95e07de2b5099fba8`。
- `Adding-A-Frame-Cpp.rst` 原有 C++ 固定/动态广播器只有片段代码，缺少完整节点实现、动态广播器的定时器和构建运行分节。已补齐完整静态广播器与动态广播器代码、时间驱动的 sin/cos 解释、平台构建和运行步骤。提交：`39d40159caf50e011be58b2da1126bc6b68c4681`。
- `Introduction-To-Tf2.rst` 补齐了 tf2_echo 实际输出示例、变换随海龟运动变化的说明，以及 Linux/Windows 启动 RViz 并加载演示配置文件的完整步骤和截图。提交：`651c5e8b64ac9726473134204646b52a2eb08f73`。
- `Writing-A-Tf2-Static-Broadcaster-Cpp.rst` 补齐完整 C++ 节点代码（包括参数校验、四元数转换和 main），并补充 `/tf_static` 话题的预期输出。提交：`37ff507772471be56c805bf7386a55423e4be387`。
- `Writing-A-Tf2-Static-Broadcaster-Py.rst` 检查发现原示例引用了未定义的 `quaternion_from_euler`，也缺少 main 入口函数。已补齐 numpy/math/sys 导入、四元数计算函数、命令行参数校验和节点启动入口。提交：`7da171c85c4190fb76675231a858a181d1397125`。
- 上述新增修改尚待完整 Sphinx 构建、RST 诊断和 GitHub Pages 部署验收。

## 2026-11-25 Advanced Tutorials：继续补译

- `Creating-An-RMW-Implementation.rst` 从 53 行扩充至 393 行，补齐 RMW 示例实现、运行时/构建时选择机制、Topic/Service/Node、Wait Set、数据获取、元数据、类型支持、Domain ID、QoS、ROS Graph、安全、实现骨架、CMake/package.xml、接口函数、类型支持和测试策略。提交：`5229f7f93f2d31a7ab8cb80b991383484c096753`。
- `ROS2-Tracing-Trace-and-Analyze.rst` 从 67 行扩充至 178 行，补齐 LTTng/Babeltrace 安装、Humble 源码工作空间、rosdep、colcon 构建参数、tracetools 状态检查、ros2 trace 会话、performance_test 实时/非实时运行命令、CTF 数据查看、Jupyter/Bokeh 回调耗时分析及结果说明。提交：`7fe4215ce877071ccb986d20e1f31c2db3ac005c`。
- `Reading-From-A-Bag-File-CPP.rst` 补齐 package.xml 说明和 rclcpp 头文件注意事项，完善包创建、Reader 反序列化、CMake 可执行程序、跨平台构建运行步骤。提交：`7f3083f72fd0691141f963f39dc57afa4e551261`。
- `Topic-Statistics-Tutorial.rst` 从 88 行扩充至 309 行，补齐完整 C++ 订阅者源码、SubscriptionOptions 统计参数、CMake 配置、构建运行、话题列表、RQt 查看、/statistics 消息示例、五种统计量类型及 message_age/message_period 解释。提交：`ed0b5567aede50782fa9f59404d722911d3b38f4`。
- `Supplementing-Custom-Rosdep-Keys.rst` 补充 rosdep key 贡献场景、sources list 与本地缓存索引机制、libopencv-dev 规则来源、apt/pip 自定义源扩展背景。提交：`1a84894876638f1c6f793f442e828e4c4bb11b06`。
- 上述新增提交会触发 GitHub Actions；前序独立运行因后续提交触发新构建而被取消，不能将其视为构建失败。需要以最新 main 提交对应的完整 build/deploy 结果作为最终验收依据。

## 2026-12-04 Advanced Tutorials：Fast DDS 文档补译

- `Discovery-Server/Discovery-Server.rst` 从原中文摘要 65 行扩充至 733 行，按官方 Humble 内容补齐 Discovery Server v2、启动服务器和 talker/listener、服务器冗余、备份服务器、发现分区、大量 Participant 的端口配置、Super Client、ROS 2 Daemon/CLI 内省及 Simple Discovery 对比实验。保留原有 SVG 图、脚本下载入口和外部官方文档链接。提交：`242c659ecf9863c6a274952195073f53affd6403`。
- `FastDDS-Configuration.rst` 从原中文摘要 51 行扩充至 698 行，补齐同步/异步发布模式、完整 C++ 发布者与订阅者节点、CMake 配置、XML profile、环境变量、profile 选择和优先级、historyMemoryPolicy 注意事项、匹配订阅者数量限制、DDS partition、服务/客户端 profile 及完整运行示例。提交：`84594e622a4b0bc3b3d178debc4b3f0c727d5202`。
- 本轮修改已提交 main；待最新 GitHub Actions 完成 build/deploy 后再记录部署验收结果。

## 2026-12-04 Advanced Tutorials：rosbag2 自定义录制教程补译

- `Recording-A-Bag-From-Your-Own-Node-CPP.rst` 从 316 行扩充至 597 行，补齐合成数据节点的代码解析、CMake 可执行程序、跨平台构建运行步骤，并新增完整的非 ROS 节点 C++ 可执行程序录制流程：自定义时间戳、批量生成 100 条样本、注册话题、构建和回放验证。提交：`c9e7eac2dd7f401b141f8a5b2e648b86342ca2d7`。
- `Recording-A-Bag-From-Your-Own-Node-Py.rst` 从 325 行扩充至 481 行，补齐非 ROS 节点 Python 可执行程序的完整示例，使用 `Clock`、`Duration`、`serialize_message` 和 `SequentialWriter` 生成带自定义时间戳的合成数据，并补齐 setup.py 入口点、跨平台构建运行和 bag 回放验证。提交：`d4499ce2f305698b49a73d9047365fa1034bb88e`。
- 本轮新修改仍需等待统一 GitHub Actions build/deploy 验收。

## 2026-12-04 Advanced Tutorials：安全与 Gazebo 补译

- `Security/Introducing-ros2-security.rst` 从 110 行扩充至 210 行，补齐使用安全 enclave 的 ros2cli 配置、节点/话题查询示例、Daemon 使用注意事项，以及未启用安全、仅启用但未配置密钥、Enforce 强制执行三种场景的行为测验和进一步学习资源。提交：`72c10cb4b40c5777fbd4809520df717ffde673f1`。
- `Simulators/Gazebo/Gazebo.rst` 从 89 行扩充至 190 行，补齐通过 `ros2 topic pub` 控制差速机器人、使用 `teleop_twist_keyboard` 键盘遥控、Gazebo 激光雷达到 ROS 2 LaserScan 的桥接、RViz2 固定坐标系与显示配置步骤及完整总结。提交：`946ca13cfbe1ad7636c40bafefd1a7461e712198`。
- 上述文件已提交 main；本轮统一构建和 Pages 部署验收仍在等待最新 GitHub Actions。

- `Security/Deployment-Guidelines.rst` 从 164 行补充至 225 行，补齐 listener/talker 两个容器中部署后的密钥库目录树示例、各文件用途差异说明和教程总结，明确 `private/` 保留在组织内部、目标设备仅包含公开证书与最小 enclave 文件集合。提交：`ba82bf6d727dc15fc6fab5f68ed23e4c75d8610e`。

## 2026-12-04 Webots 仿真教程补译

- `Simulators/Webots/Setting-Up-Simulation-Webots-Basic.rst` 从 100 行扩充至 484 行，补齐 Python/C++ 功能包创建、目录结构、世界文件、Python/C++ 自定义驱动插件、URDF、launch 文件、setup.py/CMakeLists.txt 配置、Linux/Windows/macOS 构建运行、速度命令测试及碰撞现象说明。保留全部 literalinclude、图片和下载资源引用。提交：`9633c63598354799fbf87ee5aee6aaff5059f97e`。
- `Simulators/Webots/Setting-Up-Simulation-Webots-Advanced.rst` 从 57 行扩充至 223 行，补齐 Python/C++ DistanceSensor URDF 配置、ObstacleAvoider 节点、传感器订阅与速度命令逻辑、setup.py/CMake 配置、launch 集成、Linux/Windows/macOS 构建运行、避障效果验证及后续步骤。保留代码资源引用和图片。提交：`ffd0c2054e03bbf222e11f428854b61667350539`。
- 上述两篇文档已提交 main；待统一 GitHub Actions 构建和部署验收。

## 2026-12-04 MVSim 仿真教程补译

- `Simulators/MVSim/Getting-Started-MVSim.rst` 从 118 行扩充至 142 行，补齐 RViz2 手动可视化说明、仓库演示传感器图像、无头模式启动命令及教程总结/下一篇链接。提交：`0c37b75d7e9c144f9af9cd9970f228d1feefa219`。
- `Simulators/MVSim/Defining-Worlds-MVSim.rst` 从 125 行扩充至 330 行，按 Humble 上游补齐环境元素（占据栅格、高程图、纹理平面、刚体）、车辆动力学模型和控制器、IMU/LiDAR 噪声参数、多机器人、属性区域、动画角色、关节、XML 高级功能、光照阴影、无头模式、与其他仿真器比较及进一步资源。保留完整 XML 配置示例和链接。提交：`cee2ee7891f1f5ef13eb87c5228bb113b471fd12`。
- 上述修改已提交 main，待统一 GitHub Actions build/deploy 验收。

## 2026-12-04 Webots 安装文档补译

- `Simulators/Webots/Installation-MacOS.rst` 从 55 行扩充至 222 行，补齐 UTM 虚拟机创建、Ubuntu 镜像选择、9p 共享目录挂载、`WEBOTS_SHARED_FOLDER` 配置、deb/源码两种安装方式、主机 TCP 仿真服务器、universal_robot 示例和预配置镜像下载资源。提交：`5abe01dc6ff303a5d3984f4be06234f9c6486113`。
- `Simulators/Webots/Installation-Windows.rst` 从 108 行扩充至 191 行，补齐 Webots 多版本查找顺序、WSL2/ROS 2 安装、deb/源码安装方式、Windows 主机与 WSL 的 Webots_HOME 路径配置、universal_robot 示例，以及 RViz2 故障排查和 X11 转发。提交：`da18733bc4423a43b6d7a422c1308dfe8f164883`。
- 两篇文件均保留 Humble 上游命令、代码块、官方资源链接和平台区分；待统一 Actions 验收。

- `Simulators/Webots/Installation-Ubuntu.rst` 补齐从源码安装后的工作空间加载步骤，以及启动 `webots_ros2_universal_robot` 的完整 launch 命令。提交：`6c52899634495a9aac699996e9489cd7fee20886`。

- `Security/Examine-Traffic.rst` 从 140 行扩充至 211 行，补充官方教程中的代表性 tcpdump 原始数据包示例，包括未加密发现报文、含明文 `Hello World` 的 RTPS 数据报、包含 DDS 身份验证/权限信息的加密发现报文，以及加密后的 RTPS 数据报。保留原有命令、传输说明和安全策略解释。提交：`924b59cdc876ad717ddd970b66d94f84cf621e48`。

- `Security/The-Keystore.rst` 从 73 行扩充至 237 行，补齐 CA 公共证书的 X.509 输出示例、私钥保护和椭圆曲线密钥检查、域治理策略及 S/MIME 签名验证、enclave 六个必需文件的作用，以及修改权限文件导致签名失效的知识测验。提交：`7d0bd3c53357e043b695216b94c12fcbba7b734b`。

- `Simulators/Webots/Simulation-Reset-Handler.rst` 从 103 行扩充至 191 行，补齐单驱动节点的 `respawn` 机制、多节点场景的 `OnProcessExit` 事件处理、ros2_control spawner 重启逻辑，以及 Nav2/RViz 等需要先关闭节点的双启动文件方案和教程总结。提交：`0c7a942304d8946ae361b103b3940147558bfacc`。

- `Security/Introducing-ros2-security.rst` 从 210 行扩充至 326 行，重新按 Humble 上游结构补齐从源码构建的 OpenSSL 平台依赖、Fast DDS `SECURITY=ON` 构建参数、RMW 切换说明、Linux/macOS/Windows 三平台的目录创建/密钥库/enclave/环境变量完整步骤，以及 talker/listener 演示前后的安全配置说明。保留 ros2cli、安全发现、三道知识测验和进一步学习内容。提交：`bda2ee58eae1336ee7e06a8aaa9517e1b38be78e`。

- `Simulators/Webots/Simulation-Supervisor.rst` 从 84 行扩充至 144 行，补齐 `Ros2Supervisor` 组成与 launch 启用方式、`/clock` 仿真时钟、通过 `spawn_node_from_string` 服务动态导入 Webots 节点、通过 `remove_node` 话题移除节点，以及 HTML5 动画开始/停止录制服务的接口类型和调用示例。提交：`ba03479f468f71f6b7ad51486e784b6e34e34f17`。

- `Advanced/Reading-From-A-Bag-File-CPP.rst` 从 209 行扩充至 299 行，补齐官方原文中 Reader 实现的逐段代码讲解：节点和 10 Hz 定时器、ReaderWriterFactory 打开 bag、按话题筛选序列化消息、`SerializedMessage` 反序列化、发布消息和打印坐标、成员变量及 main 函数；同时补齐 Linux/macOS/Windows 三平台工作空间加载步骤。提交：`db172b505d8777d61255713697d58c579cd111da`、`86582a305dae56e0bf7fcd85b1c11271485a9e66`。

## 2026-12-04 Advanced 全目录复核与补译

- 复核 `Security/Access-Controls.rst`：权限 XML、DDS 话题映射、S/MIME 重新签名、Enforce 策略验证及模板生成流程均已覆盖；未发现需要追加的缺失段落。
- 复核 `Security/Security-on-Two.rst`：Linux/macOS/Windows 两机密钥库准备、`scp` 传输、talker/listener 跨机通信及密钥库共享风险说明均已覆盖。
- 复核 `Security/Security-Main.rst`：目录 toctree 与 Humble 上游一致。
- 复核 `Advanced/Ament-Lint-For-Clean-Code.rst`：版权、cppcheck、cpplint、flake8、uncrustify 和其他 Ament 工具各节均存在；与上游行数差异主要来自中文排版及段落合并，未发现缺失的章节标题。
- 复核 `Advanced/Create-An-Rqtbag-Plugin.rst`：测试数据、插件注册、TopicMessageView 两种实现、TimelineRenderer 两种实现及 Timeline Cache 均已覆盖；代码示例采用 `code-block` 指令，与上游 `code` 指令等价。
- `Simulators/Gazebo/Gazebo.rst` 补充 ROS REP-2000 默认 Gazebo 版本对应关系说明，并将 visualize_lidar.sdf 改为有效的文档链接。提交：`7d4b322b954057424bb453b61afb5060c859a3ad`。
- `Advanced/Reading-From-A-Bag-File-CPP.rst`、`Security/Introducing-ros2-security.rst`、`Webots/Simulation-Supervisor.rst` 的近期补译已分别记录于前序条目。

## 2026-12-04 Intermediate 教程抽查与补齐

- 复核 `Intermediate/Composition.rst`：组件发现、服务运行时组合、编译时组合、dlopen、launch、容器类型、卸载、名称/命名空间重映射、参数传递、共享库导出和非 Node 派生组件等 19 个章节标题均与 Humble 上游对应。
- 复核 `Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.rst`：顶层组织、参数/YAML/通配符、命名空间、节点复用、参数覆盖、重映射、配置、环境变量、setup.py 和构建运行等章节均已覆盖。
- 复核 `Intermediate/Monitoring-For-Parameter-Changes-CPP.rst`：本节点参数、远程节点参数、全局 ParameterEvent 回调、句柄生命周期、跨平台构建运行和原子参数更新说明均已覆盖。
- 复核 `Intermediate/URDF/Using-a-URDF-in-Gazebo.rst`：Gazebo 插件、网格路径、ros2_control 关节接口、控制器生成、关节控制、mimic 关节和差速驱动等章节均已覆盖。
- `Intermediate/Creating-an-Action.rst` 补充 colcon 官方文档链接，并将接口构建后的环境加载/验证命令补齐为 Linux、macOS、Windows 三个平台版本。提交：`71c0d93d8f4654d4ac81984f293d9e5cb57844b4`。

- `Intermediate/Writing-an-Action-Server-Client/Cpp.rst` 补齐创建 C++ Action 功能包的独立小节，加入 Linux/macOS/Windows 三平台命令，并说明 `ros2 pkg create` 自动添加的接口、rclcpp、rclcpp_action 和组件依赖；将后续符号可见性小节编号调整为 1.2，与 Humble 上游章节层级对应。提交：`eb9864f7e509eef4603ed3e1ab905300fb738e55`。
- `Intermediate/Launch/Creating-Launch-Files.rst`、`Using-Event-Handlers.rst`、`Using-Substitutions.rst` 和 `Writing-a-Composable-Node.rst` 的各章节标题均与 Humble 上游对应，暂未发现整节缺失。

## 2026-12-07 Intermediate / TF2 广播器教程复核与补译

- 重新对照 ROS 2 官方 Humble 上游，发现 `Tf2/Writing-A-Tf2-Broadcaster-Cpp.rst` 和 `Tf2/Writing-A-Tf2-Broadcaster-Py.rst` 虽然章节标题覆盖完整，但正文明显压缩：C++ 页面约 5.9 KB / 上游 15.5 KB，Python 页面约 6.9 KB / 上游 15.5 KB；缺少平台化下载步骤、完整代码讲解、启动文件结构分段引用、跨平台构建/加载命令和完整运行输出等内容。
- 已重写并补齐 C++ 广播器教程：恢复 Linux/macOS/Windows 下载方式、完整节点代码、参数/订阅/时间戳/坐标系/平移/四元数/广播的逐段解释、CMake 可执行程序和安装规则、XML/YAML/Python 启动文件及结构说明、package.xml 依赖、三平台 rosdep/colcon/source 步骤、运行输出和 tf2_echo 验证。提交：`dc94b84ebc5ac6a0c9bbe283222f623bfd0a4581`。
- 已重写并补齐 Python 广播器教程：恢复三平台下载步骤、完整 Python 节点及四元数计算函数、参数/订阅/TransformStamped/广播逐段解释、console_scripts 入口点、三种启动文件和 literalinclude 分段说明、package.xml/setup.py 安装依赖、三平台构建/加载/运行步骤及完整 tf2_echo 输出。提交：`c7fc81009170ad5e077636a209272e63d529e459`。
- 本轮新增提交已进入 main，GitHub Actions 构建与 Pages 部署待验收。
- Intermediate 目录静态路径核对：官方 Humble 上游 52 篇 RST 页面，本仓库对应 52 篇，未发现缺失路径。文件字节数差异只能用于发现风险，不能单独作为翻译完成率。
- 后续优先复核：`Tf2/Writing-A-Tf2-Static-Broadcaster-Cpp.rst`、`Tf2/Writing-A-Tf2-Static-Broadcaster-Py.rst` 的上下游段落和代码覆盖；此外还需对 Beginner CLI Tools、Beginner Client Libraries 和其余全站候选页面继续做逐页全文质量检查。

## 2026-12-07 Intermediate / TF2 静态广播器教程补译

- 对照 ROS 2 官方 Humble 上游，复核 `Tf2/Writing-A-Tf2-Static-Broadcaster-Cpp.rst` 和 `Tf2/Writing-A-Tf2-Static-Broadcaster-Py.rst`，发现原中文版本缺少上游的多平台源码下载步骤、完整代码讲解、包依赖说明、跨平台构建/环境加载步骤及运行输出等内容。
- 已重写 C++ 静态广播器教程：补齐功能包创建、Linux/macOS/Windows 下载步骤、完整 C++ 节点、头文件/StaticTransformBroadcaster/TransformStamped/六自由度位姿/四元数逐段说明、package.xml、CMakeLists.txt、跨平台 rosdep/colcon/source、`/tf_static` 输出，以及命令行和 XML/YAML/Python launch 文件中的 `static_transform_publisher` 用法。提交：`4f2c19f1c8fb6f6a37fd22ce2e616b89371bd15a`。
- 已重写 Python 静态广播器教程：补齐功能包创建、三平台下载步骤、完整 Python 节点与四元数转换函数、静态广播器和 TransformStamped 逐段说明、package.xml 依赖、setup.py 入口点、跨平台构建/环境加载、`/tf_static` 输出，以及 `static_transform_publisher` 命令行和三种 launch 格式。提交：`eadef455858439c543666b8a499899976d03dd92`。
- 上一轮 C++/Python 动态广播器补译提交分别为 `dc94b84ebc5ac6a0c9bbe283222f623bfd0a4581` 和 `c7fc81009170ad5e077636a209272e63d529e459`。本轮四篇广播器页面的完整构建与部署结果以最新 main 提交对应的 Actions 为准。
- 2026-12-07 本轮修改仍待 GitHub Actions 构建、RST 诊断及 Pages 部署验收；构建成功也不替代后续浏览器端抽查。

## 2026-12-07 TF2 静态广播器、添加坐标系与时间旅行补充审校

- C++ 静态广播器教程提交 `4f2c19f1c8fb6f6a37fd22ce2e616b89371bd15a`，随后修复示例代码中 usage 字符串的换行转义，提交 `f6440d727a741911444bd18cf05f4f82ea7e1f10`。
- Python 静态广播器教程提交 `eadef455858439c543666b8a499899976d03dd92`。两篇静态广播器教程均补齐了上游 Humble 的跨平台下载、完整节点代码、代码解释、依赖/构建/运行、静态变换输出和 `static_transform_publisher` 用法。
- `Intermediate/Tf2/Adding-A-Frame-Cpp.rst` 继续补齐三个启动格式的固定坐标系代码片段、固定/动态广播器的 Linux/macOS/Windows 构建与环境加载步骤、三种启动文件运行命令，以及动态广播器跨平台下载步骤。提交：`361a8a0b165487afeaa45dad8d3f0adaaa634fb8`。
- `Intermediate/Tf2/Time-Travel-With-Tf2-Cpp.rst` 补充启动后最初 5 秒内缺少历史位姿缓存、因此无法立即执行 5 秒回溯的说明。提交：`9ed318803b0890538549dc435e5bc7334377b32e`。
- 本轮动态广播器 C++/Python 翻译提交 `dc94b84ebc5ac6a0c9bbe283222f623bfd0a4581`、`c7fc81009170ad5e077636a209272e63d529e459` 已由工作流 #902（提交 `7499890`）成功构建并部署；#902 包含这两篇动态广播器及状态记录。
- 静态广播器、添加坐标系和时间旅行的最新修改仍待后续统一 Actions 构建与部署验收。连续 push 会取消前序运行，必须以包含全部修改的最新 main 提交对应工作流为准。
- TF2 目录下一步优先逐段审查 `Writing-A-Tf2-Listener-Cpp.rst`、`Writing-A-Tf2-Listener-Py.rst`、`Learning-About-Tf2-And-Time-Cpp.rst` 和 `Using-Stamped-Datatypes-With-Tf2-Ros-MessageFilter.rst`；目前章节结构基本对应上游，但仍需确认代码、参数、输出和说明无遗漏。

## 2026-12-07 Beginner Client Libraries / 类参数教程补译

- 对照 ROS 2 Humble 上游，复核 `Using-Parameters-In-A-Class-Python.rst` 与 `Using-Parameters-In-A-Class-CPP.rst`。发现两篇原中文页面存在重复说明、部分功能包创建背景和 setup/CMake 配置细节缺失，以及构建/环境加载步骤未按 Linux、macOS、Windows 分开呈现的问题。
- Python 类参数教程补齐工作空间与功能包创建步骤、`--dependencies` 自动写入依赖的说明、`ParameterDescriptor` 描述/约束用途、`rcl_interfaces` 依赖、setup.py 元数据和 console_scripts 入口点，以及三平台 rosdep/colcon/source/launch 操作；清理重复的参数回调说明和重复的 setup.py 代码段。提交：`21ea0786332642f1fd2a0460263bdaf8a24a079a`、`8592f40e08f85d26c21b182427f1da1ac679de29`。
- C++ 类参数教程补齐工作空间与功能包创建步骤、`ParameterDescriptor` 的头文件/依赖说明、`rcl_interfaces` 构建依赖，以及 Linux/macOS/Windows 的 rosdep、colcon、环境加载和 launch 运行步骤；清理重复的参数回调说明和重复的 CMake 安装代码。提交：`41ea1d97d393da8e675fe11f66a73bc9dc8226ea`、`f1f910c2027f374a51b866dbb5045a1472826d4e`。
- Beginner Client Libraries 目录静态路径核对为 13/13，未发现缺失的 RST 页面。文件大小比例仅用于风险筛查；仍需继续对照完整段落、代码块、依赖、构建平台和运行验证内容。
- 本轮 Beginner 类参数教程修改尚待统一 GitHub Actions 构建、RST 诊断和 Pages 部署验收。

## 2026-12-07 TF2 Listener 与 Beginner CLI Tools 复核

- 已重新核对上一轮提交 `dd6c55ef7a73cf3da01731c68818ad9ea243587e` 对应的 GitHub Actions #914，build 与 deploy 均成功。
- 复核 `Intermediate/Tf2/Writing-A-Tf2-Listener-Cpp.rst` 和 `Writing-A-Tf2-Listener-Py.rst`：章节、核心节点代码、lookupTransform/lookup_transform 参数、服务端生成第二只海龟的逻辑、入口点、三种 launch 文件、构建和运行步骤均已覆盖。进一步将示例代码中的关键英文注释翻译为中文，并为 launch literalinclude 恢复源教程使用的名称元数据。提交：`0eebbb98cb61628f4f4054e3edb20a1aec0f075d`、`1beedfc4629de531928d86f4e3ebabc2d851b502`，以及此前的 launch 元数据提交 `0a7be2342d3356e29713820d27e45f4bbb46ae0c`、`38d8ab1414a307ae6d972cdc7e4d83560276ff40`。
- 复核 `Intermediate/Tf2/Learning-About-Tf2-And-Time-Cpp.rst` 与 `Time-Travel-With-Tf2-Cpp.rst`：时间类型、TimePointZero、缓冲区缓存、当前时间查询、50ms 超时、跨时间查询高级 API 及初始 5 秒历史数据不足说明均已呈现；未发现需要整体重写的缺章情况。
- 复核 `Intermediate/Tf2/Using-Stamped-Datatypes-With-Tf2-Ros-MessageFilter.rst`：上下游章节、代码块、literalinclude 数量均对应，未发现明显缺失段落，暂不改写。
- Beginner CLI Tools 上游与本地路径核对为 10/10，无缺失页面。抽查 `Using-Rqt-Console.rst`、`Recording-And-Playing-Back-Data.rst`、`Understanding-ROS2-Actions.rst`，操作命令、关键概念、日志/动作结果和总结均有中文对应，未发现必须重写的核心段落。
- 本轮 Listener 注释和 literalinclude 元数据改动已提交 main，等待最新 GitHub Actions 对合并后的 main 统一构建、诊断与 Pages 部署验收。

## 2026-12-07 Beginner Client Libraries / 发布订阅与服务客户端教程补译

- C++ 发布者/订阅者教程 `Writing-A-Simple-Cpp-Publisher-And-Subscriber.rst`：补齐 Linux/macOS/Windows 发布者和订阅者源码下载命令、完整 CMakeLists.txt 示例、跨平台 rosdep/colcon/source 步骤及 talker/listener 实际输出；将示例中的英文说明注释翻译为中文。提交：`0ff49ca2cb7f59972fe34d3de9c80d8523b89888`。
- Python 发布者/订阅者教程 `Writing-A-Simple-Py-Publisher-And-Subscriber.rst`：补齐两份源码的 Linux/macOS/Windows 下载命令、检查 Python 包文件列表；删除重复的入口点章节，保留唯一的 talker/listener 入口点说明及跨平台构建/运行步骤。提交：`703535edf6a9b781708d4ecfb5a333f87b1fb175`。
- C++ 服务/客户端教程 `Writing-A-Simple-Cpp-Service-And-Client.rst`：统一服务端/客户端节点名称与示例，使用 chrono literals 等待服务；删除重复的构建/运行章节，补齐 Linux/macOS/Windows rosdep、colcon、环境加载、服务端/客户端运行命令及请求响应输出。提交：`236b657037ef999924a1fa1280ede9b7a98ffdc5`、`4f9018071e9554fc2e2824def84f0cd950a8a93c`。
- Python 服务/客户端教程 `Writing-A-Simple-Py-Service-And-Client.rst`：删除重复入口点章节，补齐服务端和客户端入口点后的实际构建、跨平台环境加载、运行命令及请求/响应输出。提交：`4ff5258486992272f950aced823b4fe00b6401d8`。
- 上述四篇教程原有章节路径均存在，但本轮发现若干平台下载命令、完整构建步骤、实际运行示例或重复章节问题；现已针对性补齐/清理。所有本轮修改仍待最新 GitHub Actions 统一构建、RST 诊断和 Pages 部署验收。

## 2026-12-07 Beginner Client Libraries / 服务接口与自定义接口抽查

- C++ 服务/客户端教程 `Writing-A-Simple-Cpp-Service-And-Client.rst`：统一服务端/客户端节点名称为教程示例名称，补齐 `std::chrono_literals`，删除重复的构建/运行章节，恢复完整的跨平台 rosdep/colcon/source 流程和服务请求/响应日志。提交：`236b657037ef999924a1fa1280ede9b7a98ffdc5`、`4f9018071e9554fc2e2824def84f0cd950a8a93c`。
- Python 服务/客户端教程 `Writing-A-Simple-Py-Service-And-Client.rst`：删除重复入口点章节，保留唯一的服务端/客户端 console_scripts 配置，并补齐实际运行命令和请求/响应结果示例。提交：`4ff5258486992272f950aced823b4fe00b6401d8`。
- `Custom-ROS2-Interfaces.rst` 进行了上下游结构、代码块数量、msg/srv 定义、CMake/manifest 依赖和 C++/Python pub-sub/service-client 使用流程的抽查；页面章节与主要操作均有中文对应，当前未发现必须整体重写的核心段落。
- Beginner Client Libraries 目录路径覆盖为 13/13。此前四篇发布订阅/服务客户端页面本轮针对缺失的平台下载、构建/运行命令、重复章节及示例节点命名问题做了修订，详见前一节记录。
- 本批修改后需以最新 main 提交对应 GitHub Actions 的 build、RST 警告诊断和 deploy 结果为最终验收；不能以中间提交的工作流成功或被取消状态代替最新版本验收。

## 2026-12-07 Beginner Client Libraries / Colcon、插件和工作空间教程复核

- 上一轮发布订阅、服务客户端等修改对应 GitHub Actions #926（提交 `6fb50b49a8f747f7725b3ef6528b94beab97f2ac`）已成功完成自动构建和部署。
- `Single-Package-Define-And-Use-Interface.rst` 与 Humble 上游逐节核对，章节、消息定义、接口生成、类型支持链接、跨平台构建/运行和扩展用法均已覆盖。修复 `std::cout` 示例中多余的反斜杠，使字符串换行转义与上游代码一致。提交：`863f4406674cd096f73962f0d3a9d0d488529275`。
- `Colcon-Tutorial.rst` 对照上游核对了安装、underlay/overlay、构建、测试、环境加载、演示、colcon_cd、命令补全、技巧和 mixin 等全部章节；主要操作和参数均有对应中文内容，暂未发现必须整体重写的缺章问题。
- `Pluginlib.rst` 发现并修复了重复的“使用插件”章节、重复的 `ros2 plugin list` 命令；修正 C++ printf 示例的换行转义，补齐 Linux/macOS/Windows 构建和环境加载步骤，并澄清基类头文件与 CMake 接口库说明。提交：`bddf4b9fd912dd216f151373d3d53358e13ebe13`。
- `Creating-A-Workspace/Creating-A-Workspace.rst` 核对了创建工作空间、克隆仓库、rosdep、构建、source overlay 和修改 overlay 的各节；修复 Windows 平台进入工作空间根目录时错误套用 Unix 路径的问题。提交：`8e3838a1b844b33a6c8f8d3c7afdb43ff78acdd1`。
- `Creating-Your-First-ROS2-Package.rst` 核对 CMake/Python 包结构、创建、构建、source、运行及 package.xml/setup.py 配置；修正 Python 功能包生成输出中的 resource 目录名称，删除重复的许可证/依赖说明，并补齐 Windows 返回工作空间根目录的命令。提交：`f67e8e5b08ead5816a37d28f7b4dda3b7b0bb40e`。
- `Getting-Started-With-Ros2doctor.rst` 的环境检查、运行系统检查、publisher/subscriber 警告、--report 分类和限制说明均与上游章节对应，暂未发现明显遗漏。
- Beginner Client Libraries 上游与本地 RST 路径覆盖仍为 13/13。以上新增修改及状态记录仍待最新 main 提交对应 GitHub Actions 完成 build、RST 诊断和 Pages deploy 验收。

## 2026-12-07 Intermediate Tutorials / 测试、子节点、参数事件与 rosdep 审校

- ROS 2 Humble `Intermediate` 目录与本地仓库路径清点：上游 52 篇 RST，本地 52 篇，缺失页面 0。文件大小比例仅作为抽查优先级，不作为翻译完成率。
- `Testing/Testing-Main.rst`：对照原文逐条检查自动化测试的 8 项收益、测试成本和可用教程 toctree；中文内容覆盖全部论点，虽比英文原文精炼，但没有发现整项缺失。
- `Using-Sub-Nodes.rst`：补齐 C++ 示例中父节点、IMU 子节点和 Camera 子节点的命名空间诊断日志，以及相对话题名称解析注释，使代码演示与正文所述的 effective namespace 对应。提交：`dc9ca201f9d759572b6c7a8add796a7ad1685bc6`。
- `Monitoring-For-Parameter-Changes-CPP.rst`：补齐 Windows 下 `--merge-install` 构建方式，并在远程参数监控和全局参数事件回调两处扩展步骤中增加重新构建后的新终端环境加载命令。提交：`dc3f08e4546fc79c1aeb30d151fc5c4038ef958d`。
- `Testing/Integration.rst`：清理上游章节之后额外重复的“构建并运行测试”段落；统一 CMake 测试注册文件名与目录示例；补充集成测试启动文件四个关键组成部分及唯一 `ROS_DOMAIN_ID` 隔离机制的总结。提交：`553438707651c2b26e1122495ab2411b0d01f570`。
- `Rosdep.rst`：补充独立安装 rosdep 时仍需准备 rosdep keys 的说明，并修复 `<distro>/distribution.yaml` 的 RST 行内代码标记。提交：`b9ada89709be766cf50c2d7e1e1f3b427025d13a`。
- `Using-Sub-Nodes.rst`、`Monitoring-For-Parameter-Changes-CPP.rst`、`Testing/Integration.rst` 和 `Rosdep.rst` 的上述修改仍待最新 main 提交对应 GitHub Actions 完成构建、RST 诊断和 Pages 部署验收。

- `URDF/Building-a-Movable-Robot-Model-with-URDF.rst`：核对 continuous/revolute/prismatic 关节、限位单位、GUI 位姿发布和后续步骤，补回 `urdf_tutorial`、`joint_state_publisher_gui`、`sensor_msgs/msg/JointState` 与 `robot_state_publisher` 的上游参考链接。提交：`aad066ffec0b7700e1a6f3a49d157891628b3c6b`。
- `Testing/Integration.rst` 最新修订将 CMake 测试注册名和包目录示例统一为 `test/test_integration.py`；额外重复的构建运行章节已移除，测试运行说明指向专门的 CLI 测试教程。

- `Testing/CLI.rst`、`Testing/Cpp.rst`、`Testing/Python.rst` 结构与主要代码块已对照上游抽查；GTest、Pytest、CTest/colcon 命令和测试结果查看步骤均有对应中文内容。CLI 页面补充 `colcon test` 官方命令文档链接，并修正 RST 链接标记。提交：`b81c8a2eb8478522c7497f019c37e32d8f361b16`、`13f6e0a536d169d33cf5f2a43a92176cdf4443fc`。
- `Testing/Integration.rst` 已统一示例测试文件名与包目录结构，并补齐集成测试四个核心组成部分的总结；最新相关提交为 `553438707651c2b26e1122495ab2411b0d01f570`。

- `Intermediate/Launch/Using-Substitutions.rst`、`Using-Event-Handlers.rst`：章节、代码块及 literalinclude 数量与上游对应，完成结构抽查，未发现缺失章节。
- `Intermediate/Composition.rst`：逐节核对运行时组合、编译时组合、dlopen、launch actions、容器类型、卸载、名称/命名空间重映射、参数和非 Node 派生组件。修复 dlopen Linux/macOS 示例中不可直接执行的占位路径，恢复通过 `ros2 pkg prefix composition` 查找实际共享库的命令。提交：`a00a57b864175567a081959cec83aeddfcba3a70`。

- `URDF/Adding-Physical-and-Collision-Properties-to-a-URDF-Model.rst`：复核发现原中文内容将关节动力学压缩成概述，遗漏 `dynamics` 标签中 `friction`、`damping` 的定义和不同关节类型对应单位；已补回摩擦/阻尼参数、单位及默认值 0，并补回上游物理 URDF 示例链接。提交：`0d77030073706027b7790e4353c9f437a3585f7e`。

## 2026-12-07 Intermediate Launch / 启动教程代码示例资源恢复

- `Creating-Launch-Files.rst`：补回上游对 `launch_ros` 与底层 `launch` 框架关系的说明，并恢复 ROS 2 启动系统设计文档链接。提交：`1a866eb2b54aaac17fae0e5005aeb995e4ea832f`。
- `Using-Event-Handlers.rst`：修复 `:kbd:` 角色标记，将无效的 `:kbd:``ctrl-c``` 改为有效的 `:kbd:`Ctrl+C`。提交：`4abe5adb790c4738a1eb04b43e2619f2613d6c1b`。
- 发现此前 Launch 四篇教程的 `literalinclude` 代码示例文件全部未进入中文仓库，导致正文虽有代码引用，构建时无法找到对应源文件。本轮从 ROS 2 Humble 上游恢复了 34 个 XML、YAML、Python 示例文件，覆盖 `Creating-Launch-Files`、`Using-Substitutions`、`Using-Event-Handlers` 和 `Using-ROS2-Launch-For-Large-Projects` 四篇教程。
- 代码资源恢复提交：`436534881da3aafbb0004cde9bc2af8232087fe8`、`0e60dd702f8e87805551e9914651a879b99d88da`、`b6e3cb2fa884dd586e2e10aeb46b061257347505`、`bd8c04b6d338a7c0a8c25547c1278bed23bbbe5e`、`612669b307fed3ec1e3271bac9eb8dc447fbc901`。
- 资源完整性复核：四篇教程共 68 处 `literalinclude` 引用，涉及 34 个唯一文件；当前仓库已全部存在，缺失数 0。代码示例沿用 Humble 上游原始实现，避免翻译时改动可执行代码行为。
- 本轮新增/恢复的启动文件资源仍待最新 main 提交对应 GitHub Actions 完成 Sphinx 构建、RST 警告检查及 GitHub Pages 部署验收。

- 追加核对 `Launch-system.rst` 后，又发现该页引用的 3 个 `my_script_launch` 示例文件缺失；已从 Humble 上游补回 XML、YAML、Python 三种格式。Intermediate Launch 目前共恢复 37 个 `literalinclude` 源文件。提交：`4c3662c5ad5af02b745def305b7ae87eea334374`。

## 2026-12-07 TF2 专项汉化与资源完整性验收

- 本轮按 ROS 2 Humble 上游 `source/Tutorials/Intermediate/Tf2/` 专项检查。上游该目录共 59 个文件：15 篇 RST 教程、11 张 PNG 图片和 33 个 launch 源文件。现已核对本地仓库 59/59 全部存在，缺失文件 0。
- 逐篇检查了 15 篇 RST 页面：`Tf2-Main`、`Introduction-To-Tf2`、`Quaternion-Fundamentals`、`Writing-A-Tf2-Broadcaster-Cpp/Py`、`Writing-A-Tf2-Static-Broadcaster-Cpp/Py`、`Writing-A-Tf2-Listener-Cpp/Py`、`Adding-A-Frame-Cpp/Py`、`Debugging-Tf2-Problems`、`Learning-About-Tf2-And-Time-Cpp`、`Time-Travel-With-Tf2-Cpp`、`Using-Stamped-Datatypes-With-Tf2-Ros-MessageFilter`。页面标题和主要章节均已中文化，技术标识符、命令和 API 保持原样。
- 补回缺失的 33 个 launch 示例源文件（Python/XML/YAML），以及 11 张 TF2 教程图片。示例文件直接取自 ROS 2 Humble 上游，保留原始代码，避免因翻译造成可执行代码偏差。图片和代码资源恢复提交包括：`ec95c6bdafa35d5e8cc8688b8c117b3f65baa512`、`f37364fd5b696d7758a439f7268ef634b042cc32`、`8ab99e6e4229345b230bd12106c337748d2499c7`、`6cb63cad6037d38b33d277abb7ae65041a13690f`、`62d7eb6db37ed37c59f332f22cd0658503909c24`、`e6c5c90f691ddbbf7897d82e167e9d706690839c`、`68de999d74e5b0bb7db8c9db294bb61b9d4e6b25`、`a4d73a46545d6f20d0f1dc983c67f268d5c90a32`、`b542132dedfaf4fc4227f4ed3b0e187d867c9bcb`、`e3022b48ed4e1c9b879640c3e7d0c7d6510922f4`、`26b6062257040bd087d8774773dd2ca266da3181`、`c9881d33fb458d860ec8e9992f674e7def5efaaa`。
- 资源引用检查：15 篇教程中共发现 73 处 `literalinclude`/`image` 引用（按本轮静态扫描计数），所有引用的相对路径均可在仓库中找到，缺失引用 0。各页引用检查记录已在本轮审校中完成。
- 动态广播器、静态广播器、Listener、添加坐标系、时间旅行、MessageFilter 和调试等教程均已对照上游检查章节结构；先前已补译 C++/Python 广播器与静态广播器正文、补充 Listener 代码注释、修正时间旅行历史缓存说明，并修复 TF2 launch 示例的源文件缺失。
- TF2 专项当前状态：页面覆盖 15/15；资源覆盖 44/44（11 图片 + 33 launch 文件）；RST 引用缺失 0。仍需以最新 main 对应 GitHub Actions 的 Sphinx 构建、警告诊断和 Pages 部署结果作为最终线上验收；浏览器端最终抽查尚未完成。

- 进一步的逐段复核发现 `Introduction-To-Tf2.rst` 中 `tf2_echo` 章节重复出现，且第二段示例少了一组变换输出；已删除重复章节并补齐上游的第二组 Translation/Quaternion/RPY/Matrix 输出。提交：`ff7e3d621a8e8d2df620409af2596efe1f8d4724`。
- `Debugging-Tf2-Problems.rst` 的调试终端输出此前被过度简化；已恢复不存在坐标系时的完整时间戳日志、`tf2_echo` 错误输出，以及三个启动格式下的 future extrapolation 诊断输出。提交：`c96e4743c5755f1b7a6bb4e2900c8f5c62971754`。
- `Quaternion-Fundamentals.rst` 的 Python 四元数乘法示例补回中文代码注释，解释分量提取、乘积逐项计算、结果数组和上一时刻四元数求逆。提交：`7d45cab636d5d478cc8c50f3a30c0e5c47ca545d`。

## 2026-12-07 TF2 全站范围扩展核对

- 按用户提出的“全部 TF2 相关内容”进一步扩大范围，不仅检查 `Tutorials/Intermediate/Tf2/`，还检查了上游所有路径名包含 `tf2` 的文件。发现 `Concepts/Intermediate/About-Tf2.rst` 已有完整中文正文，但正文引用的 `source/Concepts/images/ros2_tf2_frames.png` 原先缺失；现已从 ROS 2 Humble 上游恢复该图。提交：`8c2b1fc9dda0bd7ae686042178a6dd859bb1996a`。
- 全站路径核对结果：上游共 61 个路径名包含 `tf2` 的文件，本地现有 61 个，缺失 0、额外文件 0。其中 16 篇 RST（15 篇 Intermediate TF2 教程 + 1 篇 Concepts/About-Tf2）、12 张 PNG 图片和 33 个 launch 源文件。
- TF2 教程 15 篇 RST 的 `literalinclude`/`image` 引用静态检查为 73 处，均可在仓库中解析；另有 Concepts 页面引用的 TF2 框架图 1 处，现已补齐。所有 61 个 TF2 路径均存在。
- TF2 专项最终自动构建与 Pages 部署仍以包含上述所有修改的最新 main 提交对应 GitHub Actions 为准。

- 首次完整构建 #973 已成功构建并部署 15 篇 TF2 教程及资源，但日志显示新重写的 C++/Python 静态广播器页面存在单反引号行内代码标记，触发了 72 条 Sphinx `ref.any` 警告。已将两篇页面中的行内代码统一改为双反引号字面量，避免把 API/命令误解析为交叉引用。修复提交：`d25a506be254469c519206afd67bed376ace0824`、`9b27241d06be84044aa846b513f7d5d257521bb0`。最新构建需确认这部分警告已消失。

## 2026-12-08 未覆盖页面补齐与剩余内容审校

- 对照 ROS 2 Humble 上游 311 篇 RST 页面重新清点，本轮开始前有 300 篇对应文件，缺少 11 篇。本轮新增并翻译 11 篇：6 篇 Releasing 流程 include 片段、4 篇 Installation/Windows 与 RHEL/Linux Mint include 片段、1 篇 rclcpp 便利头文件说明。相关提交：`22b3c8970a3539d4013b9810d0c4e290e70a132d`、`43dbb91750c8d6f574ba684ba1957684ca8b5f76`。
- `Concepts/Intermediate/About-Domain-ID.rst` 从简略说明扩展为完整翻译，补齐域 ID 范围推导、Linux/macOS/Windows 临时端口限制、DDS participant 端口重叠示例和交互式 UDP 端口计算器。提交：`061523628dce0bfb821df1c10c146cf842aa120b`。
- `Tutorials/Demos/Quality-of-Service.rst` 补齐有损网络 QoS 演示的完整流程，包括 Linux/macOS/Windows 环境加载、摄像头发布与订阅、macOS UDP 缓冲区设置、命令行帮助、RTI Connext 限制、tc 丢包模拟、Best Effort 对比和清理命令。提交：`c57bbcd52a4d2041f8ca68ba68fa94accc3065b1`。
- 重新清点结果：官方 RST 311 篇，本地对应文件 311 篇，路径缺失 0。路径覆盖不等同于全文汉化完成；后续仍需重点审校已存在但内容明显短于上游的页面。
- 本轮发现的高优先级待补译页面包括：`How-To-Guides/Ament-CMake-Documentation.rst`、`The-ROS2-Project/Contributing/Developer-Guide.rst`、`The-ROS2-Project/ROSCon-Content.rst`、`Releases/Release-Humble-Hawksbill.rst`，以及其他发行说明与教程。它们的本地文件已存在，但与 Humble 上游相比内容明显精简，尚不能视为完整汉化。
- 本轮新增/扩展页面仍待最新 main 对应 GitHub Actions 完成 Sphinx 构建、RST 警告检查和 GitHub Pages 部署验收。

- `How-To-Guides/Ament-CMake-Documentation.rst`：此前中文文件仅覆盖基础结构、少量编译选项和简化的安装/测试摘要；本轮扩展为完整主题结构，补齐库与可执行程序 target、依赖链接、Windows 符号可见性、安装导出、GTest/GMock、lint、ament 扩展点、资源索引查询与注册、环境钩子、API 版本头文件和版本宏最佳实践。提交：`74458596e0d9777ac4701f569ee90b86edc44e12`。

## 2026-12-08 Developer Guide 全文汉化

- `The-ROS2-Project/Contributing/Developer-Guide.rst` 已按 ROS 2 Humble 上游完整覆盖 47 个标题层级，全文从原先约 1.7 KB 的摘要扩充为约 22.5 KB 中文内容。涵盖通用原则、质量实践、生成式 AI 政策、语义化版本、公共 API、弃用策略、变更控制、PR 回移植、文档要求、测试与覆盖率、Issue/分支/开发流程、RMW API、任务跟踪、命名约定、单位和坐标约定、代码规范、文件布局、上游软件包、开发工作流、架构生命周期、设计评审、构建集群和本地 lcov 覆盖率流程。
- 上下游结构核对：官方 47 个标题，本地 47 个标题；所有章节均已对应翻译。技术标识符、命令、REP 编号、链接和代码片段保留原始形式。
- 提交：`a1e6fab8efe79f8a95aadc6a3469993821db27ff`（前半部分）、`116810fdf20772ed5231e1be7f0824c18d094855`（通用实践及软件包规范）、`ef5058d34ee559e5281a2ade469bde973c140534`（开发工作流、架构流程及构建集群）。
- 上一批缺失 RST 文件补齐后，官方 311 篇 RST 与本地 311 篇路径覆盖一致，缺失路径 0。路径覆盖不代表所有页面正文均已完整翻译；后续仍继续审校短内容页面。
- 最新 Developer Guide 提交对应 GitHub Actions #992 正在排队；#991 对应前一提交，仍在运行。最终以最新 main 对应构建、RST 警告及 Pages 部署结果为验收依据。

## 2026-12-08 Intra-Process Communication 教程全文补译

- `Tutorials/Demos/Intra-Process-Communication.rst` 原中文版本约 1.5 KB，仅保留双节点演示的简化说明，缺少循环流水线、OpenCV 图像流水线、双图像查看器和进程间查看器等大段官方内容。本轮以 ROS 2 Humble 上游原文为基准重建页面，保留全部 8 个代码块、3 个演示命令输出区域、3 张图片引用和 10 个章节标题。
- 已补译：背景与安装说明、双节点生产者/消费者源码说明、消息地址验证与首条消息丢失原因、unique_ptr 所有权转移、循环流水线同一消息实例复用、OpenCV 三节点图像流水线、双查看器一对多订阅时的消息复制行为，以及进程间查看器不会破坏进程内零拷贝的验证。
- 发现原文引用的 3 张图片在本地仓库缺失，已从 ROS 2 Humble 上游恢复：`intra-process-demo-pipeline-single-window.png`、`intra-process-demo-pipeline-two-windows-copy.png`、`intra-process-demo-pipeline-inter-process.png`。图片恢复提交：`e9604cde54c5908796f3814fa26acf7d2d10f773`。
- 正文翻译提交：`1a08382cff3c22971f736028102051b3471adbc8`、`1c5ffda7d22c297efe816e7f1b73c8d130ad2c21`。图片资源现已补齐，页面中剩余英文仅为历史 redirect 标识符及代码/命令/API 名称。
- 本页引用的 3 张图片均已补入 `source/Tutorials/Demos/images/`。需由最新 GitHub Actions 确认 Sphinx 构建、图片解析和 GitHub Pages 部署成功后，才算线上验收完成。

## 2026-12-09 Humble Hawksbill 发行说明与完整变更日志审校

- `Releases/Release-Humble-Hawksbill.rst`：继续补齐平台支持说明、Tier 1/2/3 平台名称、RMW 支持表中的平台/架构字段、依赖项表格标签、包管理器名称、rcl 结构体后缀变更说明、rclcpp/rclpy 方法标题、launch_ros 新增 action 标题及 REP 2001 脚注。发行说明对照上游检查为 113 个标题层级、27 个代码块和 3 组 tabs，均与上游数量一致。相关提交：`d26a9db3b77fdf9450c9d4db5f57737dad084a31`、`bb6aa101b2af9bb1562d7da3102f45ab02ee8088`、`bb349c5b2a3450a8506417ea39590714df1fe01c`。
- `Releases/Humble-Hawksbill-Complete-Changelog.rst` 与 `Humble-Changelog-Parts/part-001.rst` 至 `part-033.rst`：复核完整变更日志的 33 个分片文件均已存在，并被主页面 include；内容覆盖按功能包组织的版本变更、缺陷修复、新功能、依赖更新和贡献者。对全部 33 个分片按英文长句进行抽查，未发现未翻译的英文说明句；功能包名称、API、PR/Issue 编号、链接及贡献者姓名保留原样。
- 官方完整变更日志包含 284 个标题层级；本地已采用 33 个 RST 分片承载逐包变更记录，避免将 316 KB 内容全部塞入单一 RST 文件。主页面导航和 include 结构均已保留。
- 本轮属于内容补译和结构审校；最新 release 文档提交仍需通过 GitHub Actions 的 Sphinx 构建、链接诊断和 Pages 部署验收。

- `The-ROS2-Project/ROSCon-Content.rst`：原中文页面仅包含少量 2026 年演讲摘要，缺少 2025 至 2014 年官方索引及大量 2026 演讲条目。本轮恢复 Humble 上游完整 ROSCon 列表，覆盖 2014—2026 共 13 个年份标签、339 个演讲条目、326 个视频链接和 25 个幻灯片链接；年份分组、表头和资源类型标签均已中文化。为确保可按官方标题在视频平台检索，演讲标题保留官方英文原文，并在页面说明中明确这一点。提交：`ba2eb98e105f4e477c00920fdf5dca5cd662507d`。

- `The-ROS2-Project/Contributing/Quality-Guide.rst`：原中文页面省略了多项上游实现步骤。本轮补齐 ament 静态分析的 CMake/package.xml 配置、rclcpp/rclcpp_lifecycle 示例链接；Clang 线程安全分析的实现背景、三种标准库差异、步骤 1—4（数据成员注解、修复警告、私有互斥锁模式、负能力分析）、本地/CI 运行命令；以及 ThreadSanitizer 的前置条件、插桩、条件编译、忽略列表和结果限制。提交：`e45ebae2218e23dc86fdc259c853da908b27019b`。

- `The-ROS2-Project/Governance.rst`：将原先仅含概述的中文页面扩展为完整治理页面，补齐 OSRA、TGC、ROS PMC 职责、会议安排、当前 PMC 成员表、Committer 名单、历任成员、PMC 管理仓库清单、工作组章程/会议/加入方式，以及官方和非官方 ROS 活动日历。成员姓名、组织、GitHub 账号、时区和外部链接保留原样，表格字段及说明文字已翻译。提交：`ce47f3795c0a389de8cdc9f903afcb3a01ecaa48`。

## 2026-12-09 Humble Hawksbill 发行说明扩充

- `Releases/Release-Humble-Hawksbill.rst` 原中文页约 1.9 KB，主要只有平台概要、安装链接和一条 ros2topic 更新。本轮补齐平台交付方式说明、RMW 实现支持表、C++/Python 最低版本要求、各平台 CMake/EmPY/Gazebo/NumPy/OpenCV/OpenSSL/Python/Qt/PCL 依赖版本矩阵。
- 补齐 Humble 补丁版本 1（2022-11-23）中 ros2topic 的 `now`/`auto` 关键字变化，以及 ament_cmake_gen_version_h、launch、launch_ros、SROS2、Content Filtered Topics、ros2cli、RViz 等新功能说明。
- 补齐自 Galactic 以来的重要变化：common_interfaces、rmw、rcl、rclcpp、rclcpp_lifecycle、rclpy、ros1_bridge、ros2cli、robot_state_publisher、rosidl_cmake、rviz2、geometry2 和 rosbag2。保留 API 名称、命令行参数、PR 链接及弃用行为说明。
- 补齐已知问题和 Humble 发行时间线，包括 Ubuntu 22.04 安装风险、ROS 1/ROS 2 apt 仓库冲突、Python setuptools 安装路径问题、分割 bag 播放问题，以及 Alpha、Freeze、Beta、Release Candidate、Distro Freeze 和 GA 日期。
- 页面当前采用中文正文，技术标识符和表格版本号保持原样。已删除旧页面中简略的重复补丁版本/新功能段落，避免重复标题。需继续通过 Sphinx 检查确认表格、RST 角色和内部链接无警告。
- 本轮提交：Humble 发行说明主体扩充及去重（以 GitHub main 最新提交记录为准）。构建和 Pages 部署待最新 Actions 验收。

- `The-ROS2-Project/Contributing/Contributing-To-ROS-2-Documentation.rst`：按 Humble 上游结构补齐完整贡献指南，包括本地构建、sphinx-autobuild 实时预览、doc8/pytest/sphinx-lint/codespell 检查、GitHub Actions 构建产物查看、multiversion 构建、链接检查、拼写词典维护、ROS Wiki 页面迁移步骤、Codespaces、Devcontainer，以及 reStructuredText 的目录/标题/列表/代码块/bash 与 console/图片/Mermaid/链接/宏规范。保留命令、参数、链接和代码示例。结构核对：32 个标题项（含代码示例中的标题语法示例）、44 个代码块、2 组 tabs、4 张上游图片资源；图片均从 ROS 2 Humble 上游恢复。提交：`722b273a10ef8c9309d4e9dac6c16b7b5fa294a1`、`35ddeedcf17fd4bbda977f2e12a6beb30c776c9c`、`17f39ecc4bce3af15d3069bd891a95bf70788942`、`f98d26ff29a214363d3da96290b0b086ea9b669e`。

- `Releases/Release-Iron-Irwini.rst`：本轮将原先约 2.6 KB 的简略中文页面扩展为完整发行说明。补齐 Tier 1/2/3 平台及交付方式、RMW 实现支持矩阵、C++17/Python 3.8 要求、依赖版本表、包管理器与构建系统；逐项翻译 Iron 新功能（Python API 文档、服务内省、参数 pre/set/post 回调、发现范围配置、匹配事件、日志服务、类型描述分发、动态类型/消息、launch、launch_ros、launch_testing、rclcpp Events Executor、rclpy）以及相较 Humble 的变更（ament、launch、message_filters、rclcpp/rclpy、rcutils、rmw、ros2cli、rosbag2、RViz、tracetools）、已知问题和发行时间线。对照上游核对：130 个标题层级、7 个代码块；保留所有版本号、API 标识、命令、Issue/PR 链接和代码示例。提交：`a17543b186e177e89091d728e171f90f06ef6bd1`、`3eaf316125b4ac92e40ad68dd2dddbd720587b95`、`1d178fc3ce9248248b12b8fbcce5714e53506e5d`、`3a87ac17ef56854d7f5066ebb28b82fa17728020`。

- `The-ROS2-Project/Contributing/Code-Style-Language-Versions.rst`：补齐原中文摘要中缺失的 C++ 命名、访问控制、异常、Lambda/Boost、注释、指针声明、类访问关键字、嵌套模板、花括号、格式示例与代码检查工具；补齐 Python PEP 8 细则和编辑器集成、CMake 版本/风格，以及 Markdown、RST、文档注释格式规范。保留所有示例代码、工具名和规范链接。对照上游检查：33 个标题层级、5 个代码块。提交：`7e0a4543c33b12c8a86eab22c2eeb99f0e1a20c4`。

- `Releases/Release-Jazzy-Jalisco.rst`：将原先约 1.5 KB 的简略页面扩展为完整发行说明的主要内容。补齐 Jazzy 支持平台、交付等级、RMW 支持矩阵、C++17/Python 3.8 要求、依赖版本表和包管理器；翻译 ROS 2 与 Gazebo Harmonic 集成方式，以及 common_interfaces、image_transport、message_filters、rcl/rclcpp/rclpy、ros2cli、rosbag2、rosidl、RViz、rcpputils、rcutils 新功能；补齐相较 Iron 的 geometry2、rcl、rclcpp、rclpy、rosbag2、rqt_bag 变更、开发进度、已知问题占位和发行时间线。提交：`38271e588de4a2fe6bf5acbcbdce6defab4ee475`、`8fea0c23634af10a537936eaf5004bf7553aa018`、`2a8f8dc6004a26ffd78b7deaef2e90d4cbeb0355`、`bb871cfec9b90bc0495e637330a20e04bfe06ea3`。


## 2026-12-10 About ROS 页面汉化复核

- 用户指定页面：`https://docs.ros.org/en/humble/About-ROS.html`，对应 ROS 2 Humble 上游源文件 `source/About-ROS.rst`。
- 已逐段对照 `ros2/ros2_documentation` 仓库 `humble` 分支原文，核对概述、生态系统、框架、工具、能力、社区、集成、ROS 发行版及支持系统等全部章节。
- 本项目原页面已有完整中文主体；本轮再次校订用语并保持上游章节结构、图片引用、内部链接及技术名称，未改动 GIF 等资源路径。
- 修订提交：`ac1baf31c1732501d12f88fa458308b0760d018e`。
- 本次修订已推送至 `main`，需以该提交触发的最新 GitHub Actions build/deploy 结果确认上线。页面在本站的对应地址为 `https://dajun040408.github.io/ros2-humble-docs-zh-cn/humble/About-ROS.html`。


## 2026-12-10 Humble 页面正文补译批次

- `source/The-ROS2-Project/Contributing/Source-Control-Best-Practices.rst`：对照 Humble 上游全文补齐 colcon 构建产物、Python/IDE/操作系统临时文件、仓库级与全局 `.gitignore`、凭据助手、共享机器人 SSH agent 转发和官方参考链接。保留命令、文件名、工具名及链接。提交：`ac799ce8b8f39e4bce0aff644faf8a0ebecdc90b`。
- `source/Tutorials/Demos/Content-Filtering-Subscription.rst`：将原先约 2.5 KB 的摘要扩展为完整教程，补齐 RMW 支持矩阵、DDS 过滤表达式说明、发布者/订阅者 C++ 示例、运行命令与输出、RMW 不支持时的行为和相关资源。提交：`1d38b9ded566701a1f7c4913bb7e0f5c93a685c5`。
- `source/How-To-Guides/Installation-Troubleshooting.rst`：补齐 Linux、macOS、Windows 的故障排查章节，包括组播、防火墙、rclpy 导入、Python 解释器、内存不足、conda/apt 冲突、Qt/OpenCV/Homebrew、Xcode、rosdep、DLL、CMake、Windows 长路径、Chocolatey、Fast RTPS、WSL2/RViz 等问题。保留命令、错误输出和平台专属条件。提交：`79b71ea5d94e8abae0ec1bab9801f5ee68b6a398`。
- `source/The-ROS2-Project/Adopters/Add-Your-Project.rst`：恢复此前摘要版遗漏的完整 HTML 表单，翻译表单标签、提示、占位文本、领域选项显示名称及按钮；保留表单字段 ID、YAML 枚举值、JavaScript 依赖的 DOM 标识和提交流程。提交：`a0ee1f240d356c62a87047300d56a768421fa2e5`。
- 本批修改已推送到 `main`。最新一次统一构建和 Pages 部署须以包含本批最后提交的 GitHub Actions 结果为准；中间提交触发的工作流若被取消，不视为构建失败或部署成功。
- 本批为基于页面内容缺口的优先补译，不代表全站 297 篇页面已完成逐句审校。仍需继续核对其他明显短于 Humble 上游的页面，并完成全站 Sphinx 警告、链接和资源验收。
- `source/Tutorials/Demos/Rosbag-with-ROS1-Bridge.rst`：将 ROS 1 bridge 与 rosbag 配合录制、回放数据的社区教程正文翻译为中文，保留 Linux/macOS 终端选项、ROS 1/ROS 2 环境加载命令、Python 模拟节点代码、录制/回放命令和原始输出。该教程使用 Ardent/Kinetic 等历史发行版命令，属于历史兼容性资料，未将其误改为 Humble 新命令。提交：`d78d730e3516d0df71db8e60b76825e3c5cbb56a`。
- `Content-Filtering-Subscription.rst`：再次对照上游，补齐示例输出中省略的日志行，并修正三处时间戳抄录偏差。提交：`8235fc8845d2157f0e7509806f571bdf98a0256f`。
- `source/How-To-Guides/Setup-ROS-2-with-VSCode-and-Docker-Container.rst`：恢复上游完整教程结构，补齐工作空间创建、Dev Container 扩展配置、VS Code 插件列表、挂载参数、postCreateCommand、完整 Dockerfile、用户权限、RViz/X11 显示测试和故障提示；保留 JSON、Dockerfile、shell 命令及配置键。提交：`29488e1616a53a0cd318a26adaaafd6e6e5ddaa1`、`cf8c85a44332af84fa5a05f4fd8881b25f51919d`。

- `source/The-ROS2-Project/Adopters/Add-Your-Project.rst`：复核恢复的 raw HTML 表单，修复链接和表单标签的结束分隔符，确认字段 ID、checkbox 的 YAML 原始值及按钮事件 ID 未改变。修复提交：`10361e4872170d4f946f109915c3f5e309fe08c7`、`287595ac1b34a1da8b1f425905911389c7aba5ca`、`7e66a65b1c528d48521f9247f541e58015649ffe`、`4bcebf84131d349cf7d9c5e7db9a57ae1ffddf82`。

- `source/Tutorials/Miscellaneous/Deploying-ROS-2-on-IBM-Cloud.rst`：将原约 1.6 KB 的摘要扩展为约 15 KB 的完整中文教程，补齐 Docker 基础镜像、Dockerfile 构建、本地运行、IBM Cloud Container Registry、上传镜像、自定义 overlay 功能包、多阶段 Docker 构建、镜像清理、Kubernetes 集群配置、Deployment YAML、Pod 内 CLI 操作和总结。保留原始命令、YAML/Dockerfile 代码结构、示例输出和外部链接；翻译 Dockerfile 注释及正文说明。提交：`30036c8ef61b188ce46d963066795dc7ad57cfcf`、`e89510345d73eb82f0c8f1961915e8f04b586a60`。

- `source/Tutorials/Demos/Logging-and-logger-configuration.rst`：对照 Humble 上游恢复完整日志教程，补齐仅记录一次、跳过首次、节流日志及跳过首次的节流日志，补充 C++/Python 示例、ROS_LOG_DIR/ROS_HOME、程序内/外 Logger 配置、LoggerConfig 组件、命令行级别配置、控制台格式/着色/stdout/stderr/缓冲配置。保留全部代码示例和 12 组平台 tabs，代码块 38 个与上游一致；修复原中文摘要中遗漏的部分 C++ 示例、Windows/macOS 配置和说明。提交：`3cb41b3cbbff89f6102daef918c5be355f55beef`、`90e2ba25432cc581693b717a06531162db7c77d8`。


## 2026-12-10 Humble 补译批次（续）

- `source/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.rst`：对照 Humble 上游完整恢复 Python bag 录制教程，补齐 `SequentialWriter`、`TopicMetadata`、订阅回调序列化说明、两种合成数据生成方式（定时器节点与非节点可执行程序）、全部入口点配置、Linux/macOS/Windows 构建和环境加载步骤、bag 回放与总结。保留全部 Python 代码和命令；代码块 49 个、tabs 6 个、标题层级 20 个，与上游一致。修正教程元数据翻译。提交：`70020f3313518bf525732f0dafd7eaadec9f9999`、`e8c3fd8727c0aa5535efadd6cc74031b0ca7073c`。
- `source/Tutorials/Miscellaneous/Eclipse-Oxygen-with-ROS-2-and-rviz2.rst`：对照上游恢复完整 Eclipse Oxygen / EGit 工作流，补齐 C++ 项目创建、Git 仓库导入、pluginlib 和 tinyxml2_vendor 依赖项目导入、Project Presentation、ament 构建命令、ROS 环境加载、索引器/Qt5 include 配置及调试配置说明。保留上游全部 35 张图片引用和 2 个代码块。提交：`e55934a1f1cb08813cb997a6b64322872ff4c3fe`。
- `source/How-To-Guides/Configure-ZeroCopy-loaned-messages.rst`：对照上游恢复完整零拷贝借用消息说明，补齐 POD 与非 POD 消息区别、借用内存及所有权转移的 C++ 代码注释、RMW 支持表、运行示例、RMW 不支持时的本地分配行为，以及发布者/订阅者通过 `ROS_DISABLE_LOANED_MESSAGES` 环境变量启用或禁用借用消息的 Linux/macOS/Windows 配置步骤。代码块 15 个、tabs 2 个、标题层级 7 个，与上游一致。提交：`8423a44641bf543f61619bd5fcd9081afabacdfb`、`570da8fa7287b2a1c9b76f6dcf6f7b2887b4f728`。
- 本批所有文件已推送至 `main`。中间提交触发的 Actions 可能被后续提交取消；最终上线状态须以包含本批最新提交的统一 Build/Deploy 工作流为准。
- 本批属于按上游内容缺口进行的重点补译，不代表全站 297 篇 Humble 页面已逐句验收。完整变更日志、发行说明和其他候选页面仍需继续核对。
- `source/index.rst`：对照 Humble 上游补齐首页内容，完整恢复 ROS 社区资源、ROS 基础设施、REP、ROS Robots、活动日历、社交媒体、捐赠和已弃用资源等条目；翻译顶部导航、入门链接、ROS 2 项目链接及所有首页说明。保留 Humble 专用 ROS Index 和包文档链接，保留原有 `Docs-Guide` 重定向及 `rep-index` 锚点。提交：`f054bed9a36e0d3b040c00ba42af9df8aebe5bcd`、`bbe40036d0f577c712e5a357fe34cb0a9645d4b8`、`83ff4b66cb08c65ab10ca69db98c07781c1e78bd`。

- `source/index.rst`：补齐 Humble 文档首页中此前遗漏的社区资源、ROS Build Farm、Bloom/Colcon、REP、ROS Robots、活动日历、社交媒体、捐赠渠道及已弃用资源等内容；修复并翻译顶部 toctree 导航和首页各栏目链接，保留 `Docs-Guide` 重定向与 `rep-index` 锚点。提交：`f054bed9a36e0d3b040c00ba42af9df8aebe5bcd`、`bbe40036d0f577c712e5a357fe34cb0a9645d4b8`、`83ff4b66cb08c65ab10ca69db98c07781c1e78bd`。


## 2026-12-10 发行说明补译批次

- `source/Releases/Release-Lyrical-Luth.rst`：将原约 753 字节的摘要扩展为完整 Lyrical 发行说明，翻译长期支持周期、安装/时间线/平台入口、Callback Group Events Executor、参数数组范围约束、rclpy AsyncNode、`rosidl::Buffer` 零拷贝数据、YAML 类型标签、launch 日志级别和替换表达式、运行时日志后端、rosbag2 远程录制与 Python 播放控制、循环录制、分片命名、消息丢失统计、fish shell、ros2 param/doctor/service/topic CLI、URDF 1.2、robot_state_publisher、资源检索服务、ament/CMake、rcl/rcutils API、class_loader 和 ros2_tracing 等新功能。保留上游 C++/Python/XML/YAML/CLI 示例、图片、链接和全部 30 个代码块；标题层级与图片/链接数量核对一致。提交：`98e7d063d532ecbef5eedfac4d308ca7b823a8be`、`946b71a22b7cc552326dab8141653d293214ab40`、`c739a2d59c4cfc2b6f2b0726e7eeaceab57b1e60`。
- `source/Releases/lyrical/supported-platforms.rst`：补齐 Lyrical 支持平台矩阵、Tier 1/2/3 说明、提前 EOL 日期、C++20/C17/Python 3.12–3.14 最低语言要求、CMake/EmPY/Gazebo/NumPy/Ogre/OpenCV/OpenSSL/Python/Qt/PCL 依赖版本矩阵、RMW 版本和支持等级、架构兼容性及脚注。修复此前只有 533 字节摘要的问题。保留所有版本号和平台矩阵数据。提交：`0d0556db8c4649ecf622d5f24f653243609283b4`、`1adb33d84060622479226eb1d11ced5916fb22ba`、`393b587111fea0685e71e53c801b71590434e975`、`3caaf394ac48148f0ffcb148c3cab3214ce983b6`。
- `source/Releases/lyrical/release-timeline.rst`：完整翻译 Lyrical 的平台迁移、Alpha/RMW freeze、Freeze、Branch、Beta、教程测试活动、Release Candidate、Distro Freeze、GA 和 2031 年 EOL 时间线。保留日期、延期标注和项目链接。提交：`3f4890133a8a06239cc48bc10c4640e4e3796f49`。
- `source/Releases/Release-Kilted-Kaiju.rst`：将原约 819 字节摘要扩展为完整发行说明，补齐平台支持矩阵、中间件支持、语言与依赖版本、包管理器和构建系统、Gazebo Ionic、RMW 隔离测试、nav_msgs/Goals、Action introspection、rclcpp 通用客户端、rclpy 静态类型与泛型、EventsExecutor、rosbag2 多项功能、rosidl_rust、Windows Pixi/Conda、DDS Topic Instances，以及自 Jazzy 以来的 common_interfaces、Subordinate nodes、Connext Micro 弃用、float128 移除、Fast-DDS 命名、ament_target_dependencies 弃用、PathJoinSubstitution、rmw_zenoh Tier 1 和发行时间线。保留原有 7 个代码块、全部 14 个链接和 49 个标题分隔结构。提交：`ecf9b3ea7f9a9d51086ff26e7baea85b5a3411d9`、`fb4d33b08e3bafc41c7156c5a08d10e4ae4513ab`、`fe6037b11323d5bfcb5d185527a1fd767bdee78c`、`f721392a2d20a5e45905b4f0907c26c82667e441`。
- 本批发行说明文件已推送到 `main`。尚未将其标记为最终部署验收通过；须以包含本批最后提交的 GitHub Actions Build/Deploy 结果为准。
- 仍有 Galactic、Iron、Jazzy 等发行说明及各发行版完整变更日志需要逐项审校；本批完成不代表发行版文档全量汉化完成。

## 发行说明和逐包变更日志复核

Iron 与 Jazzy 的发行说明各保留了与 Humble 上游相同的章节分隔符数量和 7 个代码块，平台矩阵已改用列表表格。Humble 本版变更日志的 33 个分片合计有 2,180 个顶层列表项，与上游数量一致。

下列五份变更日志已收录上游的逐包记录。已核对顶层列表项数量及链接顺序，并完成这些日志中 TF2 系列包和 ros2topic、ros2bag、ros2node、ros2param、ros2service、ros2action、ros2interface、ros2doctor、ros2lifecycle、ros2component、ros2run、ros2pkg 的顶层变更标题翻译。

| 变更日志 | 仍为英文的顶层技术条目 |
| --- | ---: |
| Iron Irwini | 963 |
| Jazzy Jalisco | 942 |
| Kilted Kaiju | 902 |
| Lyrical Luth | 1199 |
| Galactic Geochelone | 1967 |

计数忽略贡献者行和纯版本号，仅统计仍然没有中文且含英文单词的顶层技术条目。跨包重复出现的同一变更按各自的出现次数计算。内嵌子列表、混合语言句子和全站其他页面仍需单独审校。
