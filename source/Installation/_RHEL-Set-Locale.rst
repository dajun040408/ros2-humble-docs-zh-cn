确保系统使用支持 ``UTF-8`` 的区域设置。

如果你处于精简环境（例如 Docker 容器）中，区域设置可能非常简单，例如 ``C``。我们使用以下配置进行测试，但使用其他支持 UTF-8 的区域设置通常也没有问题。

.. code-block:: console

   $ locale  # 检查是否支持 UTF-8

   $ sudo dnf install langpacks-en glibc-langpack-en
   $ export LANG=en_US.UTF-8

   $ locale  # 验证设置