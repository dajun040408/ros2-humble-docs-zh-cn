.. redirect-from::

  Contributing/Code-Style-Language-Versions

.. _CodeStyle:

代码风格与语言版本
==================

.. contents:: 目录
   :depth: 2
   :local:

为了确保产品风格一致，ROS 2 开发者应尽可能遵循各编程语言已有的外部风格指南。对于功能包布局、文档布局等没有统一外部标准的内容，则需要结合当前流行实践制定自己的规范。

建议开发者在编辑器中集成工具，自动检查是否遵循这些规范。例如，每个人都应在编辑器中启用 PEP8 检查器，以减少代码审查中与风格相关的反复修改。

在条件允许的情况下，功能包也应在单元测试中检查代码风格，以便自动发现问题。参见`ament_lint_auto <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_lint_auto/doc/index.rst>`_。

C
-

标准
^^^^

目标标准为 C99。

风格
^^^^

采用 `Python PEP7 <https://www.python.org/dev/peps/pep-0007/>`__ 作为 C 语言风格指南，并做如下调整：

- 目标为 C99，不需要像 PEP7 建议的那样兼容 C89。
  - 这样可以同时使用 ``//`` 和 ``/* */`` 注释。
  - C99 目前已得到广泛支持。
- 允许使用 C++ 风格的 // 注释。
- （可选）比较运算时始终将字面量放在左侧，例如 0 == ret，而不是 ret == 0。
  - 这样可以降低意外将 == 写成 = 的风险。
  - 此项为可选，因为现代编译器在启用 -Wall 等警告后通常会提示此类问题。

以下修改仅适用于非 Python 模块：

* 不要将 ``Py_`` 作为所有符号的统一前缀，应使用功能包名称的 CamelCase 形式或其他合适前缀。
* 文档字符串相关要求不适用。

可以使用`pep7 <https://github.com/mike-perdide/pep7>`_ Python 模块检查风格。

C++
---

标准
^^^^

{DISTRO_TITLE} 的目标标准为 C++17。

风格
^^^^

采用`Google C++ Style Guide <https://google.github.io/styleguide/cppguide.html>`_，并做以下调整。

行长度
~~~~~~

最大行长度为 100 个字符。

文件扩展名
~~~~~~~~~~

* 头文件使用 .hpp 扩展名，以便工具区分 C++ 和 C 文件。
* 实现文件使用 .cpp 扩展名。

变量命名
~~~~~~~~

* 全局变量使用小写加下划线，并以 ``g_`` 为前缀。
* 局部变量和成员变量遵循 Google C++ 风格指南。
* 命名应清楚表达变量用途，避免使用容易产生歧义的缩写。

函数和方法命名
~~~~~~~~~~~~~~

* Google 风格指南建议使用 ``CamelCase``，但也允许使用 C++ 标准库风格的 ``snake_case``。

  * 原因：ROS 2 核心功能包目前使用 ``snake_case``。
    * 原因：这可能是历史疏忽，也可能是个人偏好，且当时没有被代码检查工具发现。
    * 不修改的原因：追溯性地更改命名会造成过大的干扰。
  * 其他考虑因素：
    * ``cpplint.py`` 不会检查这种情况（除代码审查外，很难强制执行）。
    * ``snake_case`` 有助于提高不同编程语言之间的一致性。
  * 具体建议：
    * 对于现有项目，优先沿用已有风格。
    * 对于新项目，两种风格均可接受，但建议与相关现有项目保持一致。
    * 最终决定由开发者自行作出。
      * 函数指针、可调用类型等特殊情况可能需要灵活处理。
    * 请注意，类名默认仍应使用 ``CamelCase``。

访问控制
~~~~~~~~

* 不再要求所有类成员都必须是 private，也不再强制要求为所有成员提供访问器。
  * 原因：这种要求会过度限制用户 API 的设计。
  * 应优先使用 private 成员，仅在确有需要时才将成员设为 public。
  * 在允许直接访问成员之前，应考虑是否可以使用访问器。
  * 允许直接访问成员时，应有充分理由，而不能仅仅因为这样做比较方便。

异常
~~~~

* 允许使用异常。
  * 原因：这是一个新的代码库，不适用针对遗留代码库的相关限制理由。
  * 原因：对于面向用户的 API，使用异常更符合惯用的 C++ 写法。
  * 应明确避免在析构函数中抛出异常。
* 如果计划将生成的 API 封装为 C 接口，应考虑避免使用异常。
  * 原因：这样更容易封装为 C 接口。
  * 原因：计划封装为 C 接口的代码，其大多数依赖项本身也不使用异常。

函数式对象
~~~~~~~~~~

* 对 Lambda、``std::function`` 或 ``std::bind`` 不作限制。

Boost
~~~~~

* 除非确有必要，否则应避免使用 Boost。

注释和文档注释
~~~~~~~~~~~~~~

* 文档用途使用 ``///`` 和 ``/** */`` 注释；说明和一般性注释使用 ``//`` 注释。
  * 类和函数的文档注释应使用 ``///`` 或 ``/** */`` 风格。
  * 原因：这是 Doxygen 和 Sphinx 在 C/C++ 中推荐的注释方式。
  * 原因：混合使用 ``/* */`` 和 ``//``，便于将包含注释的代码块整体注释掉。
  * 对代码工作原理的说明，或类和函数内部的备注，应使用 ``//`` 风格注释。

指针语法对齐
~~~~~~~~~~~~

* 使用 ``char * c;``，而不是 ``char* c;`` 或 ``char *c;``，原因是存在以下情况：``char* c, *d, *e;``。

类访问控制关键字
~~~~~~~~~~~~~~~~

* 在 ``public:``、``private:`` 或 ``protected:`` 前不要缩进一个空格，这样可以确保所有缩进都是 2 的倍数。
  * 原因：大多数编辑器不喜欢不符合（软）制表符宽度倍数的缩进。
  * ``public:``、``private:`` 或 ``protected:`` 前应使用零个或两个空格。
  * 如果使用两个空格，则类中的其他语句也应额外缩进两个空格。
  * 优先使用零个空格，即让这些访问控制关键字与类定义处于同一列。

嵌套模板
~~~~~~~~

* 嵌套模板之间不要添加空格。
  * 优先使用 `set<list<string>>`（C++11 特性），而不是 `set<list<string> >` 或 `set< list<string> >`。

始终使用花括号
~~~~~~~~~~~~~~

* 在 ``if``、``else``、``do``、``while`` 和 ``for`` 后始终使用花括号，即使代码体只有一行也不例外。
  * 原因：这样可以减少视觉歧义，也能降低代码体中使用宏时产生问题的可能性。

左大括号与同行大括号
~~~~~~~~~~~~~~~~~~~~

* ``function``、``class``、``enum`` 和 ``struct`` 定义使用左大括号另起一行的风格；``if``、``else``、``while``、``for`` 等语句使用左大括号与语句同行的风格。
  * 例外：如果 ``if``（或 ``while`` 等）条件过长，需要换行，则应使用左大括号另起一行的风格。
* 如果函数调用无法放在一行中，应在左括号处换行（不要在参数之间换行），并从下一行开始缩进两个空格。
  后续参数行也继续缩进两个空格。
  （请注意，`Google 风格指南 <https://google.github.io/styleguide/cppguide.html#Function_Calls>`__ 在这一点上的规定存在内部矛盾。）
  * 对于过长而无法放在一行中的 ``if``（以及 ``while`` 等）条件，也采用相同的换行方式。

示例
~~~~

以下写法正确：

.. code-block:: c++

   int main(int argc, char **argv)
   {
     if (condition) {
       return 0;
     } else {
       return 1;
     }
   }

   if (this && that || both) {
     ...
   }

   // 长条件；左大括号另起一行
   if (
     this && that || both && this && that || both && this && that || both && this && that)
   {
     ...
   }

   // 短函数调用
   call_func(foo, bar);

   // 长函数调用；在左括号处换行
   call_func(
     foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar,
     foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar, foo, bar);

   // 函数参数过长时，单独换行以提高可读性
   call_func(
     bang,
     fooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo,
     bar, bat);

以下写法**不正确**：

.. code-block:: c++

   int main(int argc, char **argv) {
     return 0;
   }

   if (this &&
       that ||
       both) {
     ...
   }

应使用左大括号另起一行的方式，而不是过度缩进，例如在区分构造函数代码与构造函数初始化列表时。

以下写法正确：

.. code-block:: c++

   ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
     Type par_name1,  // 缩进 2 个空格
     Type par_name2,
     Type par_name3)
   {
     DoSomething();  // 缩进 2 个空格
     ...
   }

   MyClass::MyClass(int var)
   : some_var_(var),
     some_other_var_(var + 1)
   {
     ...
     DoSomething();
     ...
   }

以下写法**不正确**：

.. code-block:: c++

   ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
       Type par_name1,  // 缩进 4 个空格
       Type par_name2,
       Type par_name3) {
     DoSomething();  // 缩进 2 个空格
     ...
   }

   MyClass::MyClass(int var)
       : some_var_(var),             // 缩进 4 个空格
         some_other_var_(var + 1) {  // 与上一行对齐
     ...
     DoSomething();
     ...
   }

代码检查工具
~~~~~~~~~~~~

我们结合使用 Google 的 `cpplint.py <https://github.com/google/styleguide>`__ 和 `uncrustify <https://github.com/uncrustify/uncrustify>`__ 检查上述风格。

我们提供了带有自定义配置的命令行工具：

* `ament_clang_format <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_clang_format/doc/index.rst>`__：`配置文件 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_clang_format/ament_clang_format/configuration/.clang-format>`__
* `ament_cpplint <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_cpplint/doc/index.rst>`__
* `ament_uncrustify <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_uncrustify/doc/index.rst>`__：`配置文件 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_uncrustify/ament_uncrustify/configuration/ament_code_style.cfg>`__

某些格式化工具（例如 ament_uncrustify 和 ament_clang_format）支持 ``--reformat`` 选项，可以直接在原文件中应用格式修改。

我们还会运行其他工具，尽可能发现并消除警告。
以下是我们尝试在所有功能包中使用的其他工具列表，并非完整清单：

* 使用 ``-Wall -Wextra -Wpedantic`` 等编译器标志。
* 运行 ``cppcheck`` 等静态代码分析工具；我们已将其集成到 `ament_cppcheck <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_cppcheck/doc/index.rst>`__ 中。

Python
------

版本
^^^^

开发目标为 Python 3。

风格
^^^^

采用 `PEP 8 <https://www.python.org/dev/peps/pep-0008/>`_ 作为代码格式规范。

对于 PEP 8 留有一定自由度的部分，我们选择采用以下更明确的规则：

* `每行最多允许 100 个字符 <https://www.python.org/dev/peps/pep-0008/#maximum-line-length>`_。
* `只要不需要转义字符，就优先使用单引号而不是双引号 <https://www.python.org/dev/peps/pep-0008/#string-quotes>`_。
* `续行优先使用悬挂缩进 <https://www.python.org/dev/peps/pep-0008/#indentation>`_。
* `优先每行只写一个 import <https://peps.python.org/pep-0008/#imports>`_：

  .. code-block:: python

    # 推荐写法
    from typing import Dict
    from typing import List

    # 不推荐以下写法
    from typing import Dict, List
    from typing import (
      Dict,
      List,
    )

应在单元测试和/或编辑器集成中使用 ``(ament_)pycodestyle`` 等 Python 工具检查 Python 代码风格。

代码检查工具使用的 pycodestyle 配置位于 `此处 <https://github.com/ament/ament_lint/blob/{REPOS_FILE_BRANCH}/ament_pycodestyle/ament_pycodestyle/configuration/ament_pycodestyle.ini>`__。

编辑器集成：

* `Atom <https://atom.io/packages/linter-pycodestyle>`_
* `Emacs <https://www.emacswiki.org/emacs/PythonProgrammingInEmacs>`_
* `Sublime Text <https://sublime.wbond.net/packages/SublimeLinter-flake8>`_
* `Vim <https://github.com/nvie/vim-flake8>`_

CMake
-----

版本
^^^^

请阅读 `REP 2000 <https://reps.openrobotics.org/rep-2000/>`_，以确定需要支持的最低 CMake 版本。
目前，所有受支持 ROS 发行版中的最低版本为 **3.14.4**（ROS Humble 在 macOS 上的版本）。

风格
^^^^

由于目前没有现成的 CMake 风格指南，因此我们制定以下规范：

* 使用小写命令名称（使用 ``find_package``，而不是 ``FIND_PACKAGE``）。
* 标识符（变量、函数、宏）使用 ``snake_case``。
* 使用空的 ``else()`` 和 ``end...()`` 命令。
* 左括号 ``(`` 前不添加空格。
* 使用两个空格缩进，不使用制表符。
* 多行宏调用的参数不要使用对齐缩进，只使用两个空格缩进。
* 优先使用带有 ``set(PARENT_SCOPE)`` 的函数，而不是宏。
* 使用宏时，为局部变量添加 ``_`` 或其他合理前缀。

Markdown / reStructuredText / 文档注释
--------------------------------------

以下文本格式规范旨在提高可读性，并便于进行版本管理。

任何文档类型
^^^^^^^^^^^^

* 每个句子都必须另起一行。

  * 原因：对于较长段落，如果只在段落开头进行一处修改，整个段落都会出现在差异对比中，导致 diff 难以阅读。

* 可以选择对每行进行换行，以保持行长度较短。
* 行尾不得包含空白字符。

Markdown 或 RST
^^^^^^^^^^^^^^^

* 每个章节标题前后都应各有一个空行。

  * 原因：浏览文档时，可以更快地概览文档结构。

* 代码块前后必须各有一个空行。

  * 原因：空白字符仅在围栏代码块的正前方和正后方具有特殊意义。
    遵循这些要求可以确保语法高亮正常且一致。

* 代码块应指定语法类型（例如 ``bash``）。

仅适用于 RST
^^^^^^^^^^^^

* reStructuredText 标题应遵循 `Sphinx 风格指南 <https://documentation-style-guide-sphinx.readthedocs.io/en/latest/style-guide.html#headings>`__ 中描述的层级：

  * ``#``，带上划线（仅使用一次，用于文档标题）。
  * ``*``，带上划线。
  * ``=``
  * ``-``
  * ``^``
  * ``"``

  * 原因：统一的层级结构有助于浏览文档时快速了解嵌套层级。

仅适用于 Markdown
^^^^^^^^^^^^^^^^^

* Markdown 标题应遵循 `Markdown 语法文档 <https://daringfireball.net/projects/markdown/syntax#header>`__ 中描述的 ATX 风格。

  * ATX 风格标题在行首使用 1 到 6 个井号（``#``）表示 1 到 6 级标题。
  * 井号和标题文本之间应添加一个空格（例如 ``# 一级标题``），以便在视觉上清楚地区分。
  * 优先选择 ATX 风格的理由参见 `Google Markdown 风格指南 <https://github.com/google/styleguide/blob/gh-pages/docguide/style.md#atx-style-headings>`__。
  * 原因：ATX 风格标题更容易搜索和维护，并且前两级标题与其他层级保持一致。
