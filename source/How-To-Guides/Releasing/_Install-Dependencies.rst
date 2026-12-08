根据你使用的平台，安装后续步骤中需要用到的工具：

.. tabs::

   .. group-tab:: deb（例如 Ubuntu）

      .. code-block:: console

         $ sudo apt install python3-bloom python3-catkin-pkg

   .. group-tab:: RPM（例如 RHEL）

      .. code-block:: console

         $ sudo dnf install python3-bloom python3-catkin_pkg

   .. group-tab:: 其他平台

      .. code-block:: console

         $ pip3 install -U bloom catkin_pkg

确保已经初始化 rosdep：

.. code-block:: console

    $ sudo rosdep init
    $ rosdep update

注意，如果此前已经初始化过 rosdep，``rosdep init`` 命令可能会失败；这种情况可以安全地忽略。