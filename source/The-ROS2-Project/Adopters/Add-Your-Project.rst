将你的项目添加到 ROS 2 使用者列表
================

使用下方表单为你的组织或项目生成 YAML 条目。
生成后，可以复制 YAML 片段，并向以下文件提交 Pull Request：
`adopters.yaml <https://github.com/ros2/ros2_documentation/blob/rolling/source/The-ROS2-Project/Adopters/adopters.yaml>`__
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
   `Developer Certificate of Origin (DCO) <https://developercertificate.org/>`__ 签署。
   如果使用 GitHub 网页编辑器，
   `DCO bot <https://github.com/apps/dco>`__ 会在 PR 中发表评论，并说明
   如何在缺少签署时补充签署。
   如果通过命令行签署，请使用 ``git commit --signoff``.

.. raw:: html

   <div class="adopters-form-container">
   <form id="adopters-yaml-form">

     <div class="form-group">
       <label for="field-organization">组织/机构 *</label>
       <span class="form-hint">公司或机构名称</span>
       <input type="text" id="field-organization" placeholder="例如：某某机器人有限公司">
     </div>

     <div class="form-group">
       <label for="field-organization-url">组织网址</label>
       <span class="form-hint">可选</span>
       <input type="url" id="field-organization-url" placeholder="https://www.example.com">
     </div>

     <div class="form-group">
       <label for="field-project">项目 *</label>
       <span class="form-hint">使用 ROS 的具体项目</span>
       <input type="text" id="field-project" placeholder="例如：自主叉车">
     </div>

     <div class="form-group">
       <label for="field-project-url">项目网址</label>
       <span class="form-hint">可选</span>
       <input type="url" id="field-project-url" placeholder="https://www.example.com/project">
     </div>

     <div class="form-group">
       <label>领域 * <span class="form-hint">（可选择一个或多个）</span></label>
       <div class="domain-checkboxes">
         <label><input type="checkbox" name="domain" value="Agriculture"> 农业</label>
         <label><input type="checkbox" name="domain" value="Aerial/Drone"> 航空/无人机</label>
         <label><input type="checkbox" name="domain" value="Automotive"> 汽车</label>
         <label><input type="checkbox" name="domain" value="Components"> 机器人组件</label>
         <label><input type="checkbox" name="domain" value="Construction"> 工程建设</label>
         <label><input type="checkbox" name="domain" value="Consumer Robot"> 消费级机器人</label>
         <label><input type="checkbox" name="domain" value="Defense/Government"> 国防/政府</label>
         <label><input type="checkbox" name="domain" value="Education"> 教育</label>
         <label><input type="checkbox" name="domain" value="Energy"> 能源</label>
         <label><input type="checkbox" name="domain" value="Healthcare/Medical"> 医疗健康</label>
         <label><input type="checkbox" name="domain" value="Humanoid"> 人形机器人</label>
         <label><input type="checkbox" name="domain" value="Logistics/Warehouse"> 物流/仓储</label>
         <label><input type="checkbox" name="domain" value="Manufacturing"> 制造业</label>
         <label><input type="checkbox" name="domain" value="Marine"> 海洋</label>
         <label><input type="checkbox" name="domain" value="Research"> 科研</label>
         <label><input type="checkbox" name="domain" value="Space"> 航天</label>
         <label><input type="checkbox" name="domain" value="Service Robot"> 服务机器人</label>
       </div>
     </div>

     <div class="form-group">
       <label for="field-date-added">添加日期 *</label>
       <span class="form-hint">自动生成（YYYY-MM-DD）</span>
       <input type="text" id="field-date-added" readonly style="width: 120px; background: #e9ecef;">
     </div>

     <div class="form-group">
       <label for="field-country">国家/地区 *</label>
       <span class="form-hint">选择一个或多个国家/地区</span>
       <div style="display: flex; gap: 0.5rem; align-items: center; flex-wrap: wrap;">
         <select id="field-country" style="width: 280px;">
           <option value="">-- 请选择国家/地区 --</option>
         </select>
         <button type="button" id="adopters-add-country-btn" class="btn btn-secondary" style="margin-top: 0;"AAdd</button>
       </div>
       <div id="adopters-selected-countries" class="adopters-country-tags"></div>
     </div>

     <div class="form-group">
       <label for="field-description">项目描述 *</label>
       <span class="form-hint">简要说明你如何使用 ROS</span>
       <textarea id="field-description" placeholder="例如：使用 ROS 2 和 Nav2 实现仓储物流自主导航。"></textarea>
     </div>

     <div id="adopters-form-errors" style="display: none;"></div>

     <button type="button" id="adopters-generate-btn" class="btn btn-primary">生成 YAML</button>
     <button type="button" id="adopters-copy-btn" class="btn btn-secondary" style="display: none;">复制到剪贴板</button>
     <button type="button" id="adopters-open-pr-btn" class="btn btn-success" style="display: none;">在 GitHub 上创建 PR</button>

     <pre id="adopters-yaml-output" style="display: none;"></pre>

   </form>
   </div>
