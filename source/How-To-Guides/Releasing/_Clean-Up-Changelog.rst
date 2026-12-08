使用编辑器打开所有 ``CHANGELOG.rst`` 文件。你会看到，``catkin_generate_changelog`` 已根据提交消息自动生成了一个即将发布（Forthcoming）章节：

.. code-block:: rst

   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   Changelog for package your_package
   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

   Forthcoming
   -----------
   * you can modify this commit message
   * and this

请整理提交消息列表，简洁、准确地说明自上次发布以来各功能包发生的重要变化，并且**提交所有 ``CHANGELOG.rst`` 文件**。

不要修改 ``Forthcoming`` 标题。