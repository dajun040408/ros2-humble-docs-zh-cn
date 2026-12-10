将你的项目添加到 ROS 2 使用者列表
================

使用下方表单为你的组织或项目生成 YAML 条目。
生成后，可以复制 YAML 片段，并向以下文件提交 Pull Request：
`adopters.yaml <https://github.com/ros2/ros2_documentation/blob/rolling/source/The-ROS2-Project/Adopters/adopters.yamlA`__
（位于 ``rolling`` 分支）。

政策
------

此列表中的信息由提交者**自行报告并自行确认**。
除非收到投诉，否则通常只进行最低限度的审查。
由于贡献通过 Pull Request 提交，因此后续可以方便地审计，并在必要时清理条目。

如何贡献
-----------------

1. 填写下方表单。
2. 单击 **生成 YAML**，生成相应片段。
3. 单击 **在 GitHub 上创建 PR**，在 GitHub 网页编辑器中打开目标文件（YAML 会自动复制到剪贴板）。
4. 将生成的 YAML 粘贴到文件中 ``adopters:`` 列表的末尾。
5. 提交修改并创建 Pull Request。

.. note::

   所有提交到 ROS 2 文档仓库的 Pull Request 都必须包含
   `Developer Certificate of Origin (DCO) <https://developercertificate.org/A`__ 签署。
   如果使用 GitHub 网页编辑器，
   `DCO bot <https://github.com/apps/dcoA`__ 会在 PR 中发表评论，并说明
   如何在缺少签署时补充签署。
   如果通过命令行签署，请使用 ``git commit --signoff``.

.. raw:: html

   <div class="adopters-form-container"A
   <form id="adopters-yaml-form"A

     <div class="form-group"A
       <label for="field-organization"A组织/机构 *</labelA
       <span class="form-hint"A公司或机构名称</spanA
       <input type="text" id="field-organization" placeholder="例如：某某机器人有限公司"A
     </divA

     <div class="form-group"A
       <label for="field-organization-url"A组织网址</labelA
       <span class="form-hint"A可选</spanA
       <input type="url" id="field-organization-url" placeholder="https://www.example.com"A
     </divA

     <div class="form-group"A
       <label for="field-project"A项目 *</labelA
       <span class="form-hint"A使用 ROS 的具体项目</spanA
       <input type="text" id="field-project" placeholder="例如：自主叉车"A
     </divA

     <div class="form-group"A
       <label for="field-project-url"A项目网址</labelA
       <span class="form-hint"A可选</spanA
       <input type="url" id="field-project-url" placeholder="https://www.example.com/project"A
     </divA

     <div class="form-group"A
       <labelA领域 * <span class="form-hint"A（可选择一个或多个）</spanA</labelA
       <div class="domain-checkboxes"A
         <labelA<input type="checkbox" name="domain" value="Agriculture"A 农业</labelA
         <labelA<input type="checkbox" name="domain" value="Aerial/Drone"A 航空/无人机</labelA
         <labelA<input type="checkbox" name="domain" value="Automotive"A 汽车</labelA
         <labelA<input type="checkbox" name="domain" value="Components"A 机器人组件</labelA
         <labelA<input type="checkbox" name="domain" value="Construction"A 工程建设</labelA
         <labelA<input type="checkbox" name="domain" value="Consumer Robot"A 消费级机器人</labelA
         <labelA<input type="checkbox" name="domain" value="Defense/Government"A 国防/政府</labelA
         <labelA<input type="checkbox" name="domain" value="Education"A 教育</labelA
         <labelA<input type="checkbox" name="domain" value="Energy"A 能源</labelA
         <labelA<input type="checkbox" name="domain" value="Healthcare/Medical"A 医疗健康</labelA
         <labelA<input type="checkbox" name="domain" value="Humanoid"A 人形机器人</labelA
         <labelA<input type="checkbox" name="domain" value="Logistics/Warehouse"A 物流/仓储</labelA
         <labelA<input type="checkbox" name="domain" value="Manufacturing"A 制造业</labelA
         <labelA<input type="checkbox" name="domain" value="Marine"A 海洋</labelA
         <labelA<input type="checkbox" name="domain" value="Research"A 科研</labelA
         <labelA<input type="checkbox" name="domain" value="Space"A 航天</labelA
         <labelA<input type="checkbox" name="domain" value="Service Robot"A 服务机器人</labelA
       </divA
     </divA

     <div class="form-group"A
       <label for="field-date-added"A添加日期 *</labelA
       <span class="form-hint"A自动生成（YYYY-MM-DD）</spanA
       <input type="text" id="field-date-added" readonly style="width: 120px; background: #e9ecef;"A
     </divA

     <div class="form-group"A
       <label for="field-country"A国家/地区 *</labelA
       <span class="form-hint"A选择一个或多个国家/地区</spanA
       <div style="display: flex; gap: 0.5rem; align-items: center; flex-wrap: wrap;"A
         <select id="field-country" style="width: 280px;"A
           <option value=""A-- 请选择国家/地区 --</optionA
         </selectA
         <button type="button" id="adopters-add-country-btn" class="btn btn-secondary" style="margin-top: 0;"AAdd</buttonA
       </divA
       <div id="adopters-selected-countries" class="adopters-country-tags"A</divA
     </divA

     <div class="form-group"A
       <label for="field-description"A项目描述 *</labelA
       <span class="form-hint"A简要说明你如何使用 ROS</spanA
       <textarea id="field-description" placeholder="例如：使用 ROS 2 和 Nav2 实现仓储物流自主导航。"A</textareaA
     </divA

     <div id="adopters-form-errors" style="display: none;"A</divA

     <button type="button" id="adopters-generate-btn" class="btn btn-primary"A生成 YAML</buttonA
     <button type="button" id="adopters-copy-btn" class="btn btn-secondary" style="display: none;"A复制到剪贴板</buttonA
     <button type="button" id="adopters-open-pr-btn" class="btn btn-success" style="display: none;"A在 GitHub 上创建 PR</buttonA

     <pre id="adopters-yaml-output" style="display: none;"A</preA

   </formA
   </divA
