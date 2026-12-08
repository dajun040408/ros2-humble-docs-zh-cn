每次发布功能包时，都必须使用唯一且高于上一个版本的版本号。

运行：

.. code-block:: console

   $ catkin_prepare_release

该命令将执行以下操作：

#. 增加 ``package.xml`` 中的功能包版本号。
#. 将 ``CHANGELOG.rst`` 中的 ``Forthcoming`` 标题替换为 ``版本号（日期）``，例如 ``0.0.1 (2022-01-08)``。
#. 提交上述更改。
#. 创建标签，例如 ``0.0.1``。
#. 将更改和标签推送到远程仓库。

.. note::

   默认情况下，该命令会增加功能包的补丁版本号，例如从 ``0.0.0`` 增加到 ``0.0.1``。
   如需增加次版本号或主版本号，请分别运行 ``catkin_prepare_release --bump minor`` 或 ``catkin_prepare_release --bump major``。
   更多详情请参阅 ``catkin_prepare_release --help``。

.. note::

   如果仓库启用了严格的合并规则，例如 ``Require a pull request before merging``，则需要使用 ``catkin_prepare_release`` 生成的更改和标签创建 Pull Request，然后再合并，因为你无法直接向该分支推送。
   根据仓库的 Pull Request 合并设置（例如 squash merge 或 rebase merge），合并后版本提交的 SHA 可能发生变化。
   在这种情况下，需要在合并后手动重新创建版本标签，确保标签指向正确的提交。