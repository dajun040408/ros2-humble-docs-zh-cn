.. warning::

   如果你的计算机上已经存在 ``~/.config/bloom`` 文件，说明你很可能以前执行过此操作，可以跳过本节。

发布过程中会执行多次需要密码认证的 HTTPS Git 操作。为了避免反复输入密码，需要配置 `Personal Access Token（PAT）<https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token>`_。

如果你的 GitHub 账户启用了多因素身份验证（MFA），**必须**配置 Personal Access Token。

创建 Personal Access Token：

#. 登录 GitHub，打开 `Personal access tokens <https://github.com/settings/tokens>`_。
#. 点击 **Generate new token** 按钮。
#. 在下拉菜单中选择 **Generate new token (classic)**。
#. 将 **Note** 设置为便于识别的名称，例如 ``Bloom token``。
#. 将 **Expiration** 设置为 **No expiration**。
#. 勾选 ``public_repo`` 和 ``workflow``。
#. 点击 **Generate token** 按钮。

创建令牌后，页面会返回 *Personal access tokens* 页面。**复制以绿色突出显示的字母数字令牌**。

按照以下格式，将 GitHub 用户名和 PAT 保存到新文件 ``~/.config/bloom`` 中：

.. code-block:: text

   {
      "github_user": "<your-github-username>",
      "oauth_token": "<token-you-created-for-bloom>"
   }

在 ``~/.gitconfig`` 中配置 Git，使你的 GitHub 账户和 PAT 用于 `ros2-gbp <https://github.com/ros2-gbp>`_ 下的所有发布仓库：

.. code-block:: ini

    [credential "https://github.com/ros2-gbp"]
        username = x-access-token
        helper = "!f() { test \"$1\" = get && echo \"password=<token-you-created-for-bloom>\"; }; f"

你也可以为单独的发布仓库配置不同的 GitHub 账户和 PAT：

.. code-block:: ini

    [credential "https://github.com/ros2-gbp/my_package-release.git"]
        username = x-access-token
        helper = "!f() { test \"$1\" = get && echo \"password=<other-token-you-created-for-bloom>\"; }; f"