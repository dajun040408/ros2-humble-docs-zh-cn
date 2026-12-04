定义 MVSim 世界、机器人和传感器
===============================

**目标：** 学习 MVSim 世界文件的基本结构、如何添加车辆和传感器，以及主要可用功能。

**教程级别：** 高级

**预计时间：** 30 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

MVSim 世界通过 XML 文件（``.world.xml``）定义。世界文件描述环境（地面、墙壁和障碍物）、车辆（动力学模型、形状和传感器），以及仿真参数（物理时间步长和 GUI 选项）。

MVSim 提供预定义车辆和传感器定义库，可以通过 XML ``include`` 在世界文件中复用。也可以从头定义所有内容，以获得完整控制。

前置条件
--------

请先完成 :doc:`MVSim 入门教程 <Getting-Started-MVSim>` 并安装 MVSim。

任务
----

1. 最小世界文件
^^^^^^^^^^^^^^^

下面是一个最小世界文件，它创建一个空环境并放置一台机器人：

.. code-block:: xml

    <mvsim_world version="1.0">
      <!-- 仿真设置 -->
      <simul_timestep>5e-3</simul_timestep>

      <!-- GUI 选项 -->
      <gui>
          <cam_distance>15</cam_distance>
      </gui>

      <!-- 地面 -->
      <element class="ground_grid">
      </element>

      <!-- 差速驱动机器人 -->
      <vehicle name="robot1">
        <init_pose>0 0 0</init_pose>  <!-- x y yaw（度） -->

        <!-- 动力学模型 -->
        <dynamics class="differential">
            <!-- 参数 -->
            <l_wheel pos="0.0  0.5" mass="4.0" width="0.20" diameter="0.40" />
            <r_wheel pos="0.0 -0.5" mass="4.0" width="0.20" diameter="0.40" />

            <!-- 车体的视觉和物理形状 -->
            <chassis mass="15.0" zmin="0.05" zmax="0.6">
            </chassis>

            <!-- 电机控制器 -->
            <controller class="twist_pid">
                <!-- 参数 -->
                <KP>4.1543</KP>
                <KI>1.9118</KI>
                <KD>0.0000</KD>
                <max_torque>14.44</max_torque>
                <V>0.0</V><W>0</W>
            </controller>
        </dynamics>
      </vehicle>
    </mvsim_world>

将其保存为 ``my_world.world.xml`` 并启动：

.. code-block:: console

    $ mvsim launch my_world.world.xml

2. 使用预定义车辆和传感器
^^^^^^^^^^^^^^^^^^^^^^^^^^

不必从头定义车辆，也可以使用 MVSim 自带的预定义定义文件。这些文件是 MVSim 软件包 ``definitions/`` 目录中的 XML 文件。

可用车辆：

* ``turtlebot3_burger.vehicle.xml``：TurtleBot3 Burger，差速驱动。
* ``jackal.vehicle.xml``：Clearpath Jackal UGV，四轮差速驱动。
* ``ackermann.vehicle.xml``：通用 Ackermann 汽车式车辆。
* ``pickup.vehicle.xml``：皮卡车，采用 Ackermann 转向。
* ``agricobiot2.vehicle.xml``：农业机器人，采用 Ackermann 传动系统。

可用传感器：

* ``lidar2d.sensor.xml``：通用二维激光扫描仪。
* ``rplidar-a2.sensor.xml``：RPLidar A2。
* ``velodyne-vlp16.sensor.xml``：Velodyne VLP-16 三维 LiDAR。
* ``ouster-os1.sensor.xml``：Ouster OS1 三维 LiDAR。
* ``helios-32-FOV-70.sensor.xml``：Helios 32 线三维 LiDAR。
* ``camera.sensor.xml``：RGB 摄像头。
* ``rgbd_camera.sensor.xml``：深度摄像头（RGB-D）。
* ``imu.sensor.xml``：惯性测量单元（IMU）。
* ``gnss.sensor.xml``：GPS/GNSS 接收机。

要使用安装包中预定义且带有传感器的车辆，可以通过 XML ``include`` 引入定义：

.. code-block:: xml

    <mvsim_world version="1.0">
      <simul_timestep>5e-3</simul_timestep>

      <gui>
          <cam_distance>15</cam_distance>
      </gui>

      <element class="ground_grid">
      </element>

      <!-- 引入 Jackal 车辆定义 -->
      <include file="$(ros2 pkg prefix mvsim)/share/mvsim/definitions/jackal.vehicle.xml"
        default_sensors="true"
        />

      <vehicle name="r1" class="jackal">
        <init_pose>0 0 170</init_pose>  <!-- 全局坐标：x、y、偏航角（度） -->
        <init_vel>0 0 0</init_vel>  <!-- 局部坐标：vx、vy、角速度（度/秒） -->

        <!-- 也可以通过单独的 include 为车辆添加传感器，
             或者直接在 vehicle 块中定义传感器。 -->
        <!--
        <include file="$(ros2 pkg prefix mvsim)/share/mvsim/definitions/lidar2d.sensor.xml"
          sensor_x="1.7" sensor_z="1.01" sensor_yaw="0"
          max_range="70.0" sensor_name="laser1" />
        -->
      </vehicle>

      <variable name="WALL_THICKNESS" value="0.2"></variable>

      <!-- 带有一个门的墙壁 -->
      <element class="vertical_plane">
        <x0>-10</x0> <y0>-10</y0>
        <x1>-10</x1> <y1>10</y1>
        <z>0.0</z> <height>3.0</height>
        <cull_face>NONE</cull_face>
        <texture>https://mrpt.github.io/mvsim-models/textures-cgbookcase/wall-bricks-01.png</texture>
        <texture_size_x>2.5</texture_size_x>
        <texture_size_y>2.5</texture_size_y>
        <thickness>${WALL_THICKNESS}</thickness>  <!-- 墙体厚度，单位为米 -->

        <!-- 位于墙体 50% 位置（中间）的门，宽 1.2 米，高度为标准高度 -->
        <door>
          <position>0.5</position>  <!-- 0.0 = 起点，1.0 = 终点 -->
          <width>1.2</width>        <!-- 米 -->
          <z_min>0.0</z_min>        <!-- 门底部高度 -->
          <z_max>2.1</z_max>        <!-- 门顶部高度 -->
          <name>main_entrance</name>
        </door>
      </element>
    </mvsim_world>

上例展示了通过 ``include`` 复用车辆定义、为车辆指定初始位姿和初始速度，以及使用变量设置墙体厚度。还可以通过单独的传感器定义文件或在车辆配置块内直接定义传感器。

3. 世界环境元素
^^^^^^^^^^^^^^^

MVSim 支持多种环境元素。

**占据栅格地图（Occupancy Grid Map）**：将灰度图像加载为二维障碍物地图，常用于室内导航测试：

.. code-block:: xml

    <element class="occupancy_grid">
      <file>map.png</file>
      <resolution>0.05</resolution>  <!-- 米/像素 -->
    </element>

**高程地图（Elevation Map）**：通过灰度高度图定义地形高度，适用于室外场景：

.. code-block:: xml

    <element class="elevation_map">
      <resolution>1.0</resolution>
      <elevation_image>terrain.png</elevation_image>
      <elevation_image_min_z>0.0</elevation_image_min_z>
      <elevation_image_max_z>5.0</elevation_image_max_z>
    </element>

**带纹理的平面（Textured Plane）**：为地面添加可视化表面：

.. code-block:: xml

    <element class="horizontal_plane">
      <cull_face>BACK</cull_face>
      <x_min>-25</x_min> <x_max>25</x_max>
      <y_min>-25</y_min> <y_max>25</y_max>
      <z>0.0</z>
      <texture>asphalt.png</texture>
      <texture_size_x>5.0</texture_size_x>
      <texture_size_y>5.0</texture_size_y>
    </element>

**刚性物体（Blocks）**：可以是静态或动态刚体（例如盒子或自定义形状），用作障碍物或可操作物体：

.. code-block:: xml

    <block name="box1">
      <shape_from_visual/>
      <visual>
        <model_uri>https://mrpt.github.io/mvsim-models/cardboard_box_01.zip/cardboard_box_01/cardboard_box_01.gltf</model_uri>
      </visual>
      <init_pose>3.0 2.0 0</init_pose>
      <mass>20</mass>
    </block>

4. 车辆动力学模型
^^^^^^^^^^^^^^^^^

MVSim 提供三种主要动力学模型：

* **差速驱动（Differential Drive）**（``class="differential"``）：适用于 TurtleBot3 等双轮驱动机器人，通过线速度和角速度控制。
* **Ackermann 转向**（``class="ackermann"``）：适用于前轮转向的汽车式车辆，通过线速度和转向角控制。
* **Ackermann 传动系统**（``class="ackermann_drivetrain"``）：更真实的传动系统模型，支持开放式差速器或 Torsen 差速器，适合更精确地模拟车辆行为。

每辆车还可以使用不同的电机控制器：

* ``twist_pid``：接收 ``geometry_msgs/msg/Twist`` 命令，并通过 PID 跟踪速度。这是 ROS 2 集成中最常用的选择。
* ``twist_ideal``：即时执行速度命令，不模拟动力学延迟。
* ``twist_front_steer_pid``：用于 Ackermann 车辆，接收 ``geometry_msgs/msg/Twist`` 命令。
* ``front_steer_pid``：用于 Ackermann 车辆，通过线速度和转向角控制。
* ``raw``：直接控制车轮扭矩。
* ``trajectory``：按照世界文件中预先定义的定时航点列表运行，适合无需外部节点即可执行的可重复实验和数据集生成。

5. 传感器噪声与配置
^^^^^^^^^^^^^^^^^^^

MVSim 传感器支持可配置的噪声模型。例如，下面为 IMU 传感器设置噪声参数：

.. code-block:: xml

    <sensor class="imu" name="imu1">
      <pose_3d>0 0 0.5 0 0 0</pose_3d>  <!-- x y z yaw pitch roll -->
      <sensor_period>0.01</sensor_period>  <!-- 秒（100 Hz） -->

      <!-- 白噪声（标准差）：陀螺仪 [rad/s]，加速度计 [m/s^2] -->
      <angular_velocity_white_noise_std_noise>2e-4</angular_velocity_white_noise_std_noise>
      <linear_acceleration_white_noise_std_noise>0.017</linear_acceleration_white_noise_std_noise>

      <!-- 偏置随机游走（设为 0 表示无偏置漂移） -->
      <angular_velocity_random_walk_std_noise>1e-5</angular_velocity_random_walk_std_noise>
      <linear_acceleration_random_walk_std_noise>1e-4</linear_acceleration_random_walk_std_noise>
    </sensor>

LiDAR 传感器支持配置测距范围、角分辨率和噪声：

.. code-block:: xml

    <sensor class="laser" name="laser1">
      <pose_3d>0.15 0 0.3 0 0 0</pose_3d>  <!-- x y z yaw pitch roll -->
      <sensor_period>0.1</sensor_period>  <!-- 秒（10 Hz） -->
      <nrays>360</nrays>
      <fov_degrees>360</fov_degrees>
      <max_range>20.0</max_range>
      <range_std_noise>0.01</range_std_noise>  <!-- 米 -->
      <raytrace_3d>true</raytrace_3d>  <!-- 对二维扫描使用三维碰撞检测 -->
    </sensor>

6. 其他功能
^^^^^^^^^^^

**多机器人仿真：**

MVSim 原生支持在同一个世界中仿真多辆车。每辆车都会拥有独立的 ROS 2 命名空间、TF 树和话题集合。机器人可以通过传感器检测彼此，也可以通过碰撞进行物理交互。

**属性区域（Property Regions）：**

可以在世界中定义具有不同物理属性的区域，例如不同的摩擦系数，或者 GNSS 传感器停止报告位置的 GPS 信号受限区域。

**动画角色（Animated Actors）：**

MVSim 支持带骨骼动画的三维角色（例如行人），这些角色可以沿航点路径移动，适合在动态环境中测试感知和规划算法。

**关节和铰接车辆（Joints and Articulated Vehicles）：**

车辆可以通过距离关节（绳索/缆绳）或旋转关节（铰链）连接，从而模拟拖车、牵引绳和铰接式系统。

**XML 高级功能：**

世界文件支持 ``<include>`` 指令、变量替换、数学表达式、``<for>`` 循环和 ``<if>`` 条件语句，因此可以通过程序化方式生成复杂环境。

**光照和阴影：**

除太阳（投射阴影的方向光）之外，世界还可以定义点光源和聚光灯，例如室内灯具，并配置半球环境光和天空盒。三维模型可以从常见格式加载，包括 glTF、COLLADA、OBJ、FBX 等。

包含透明部分的纹理（例如树叶或栅栏）会以透明裁剪方式渲染，并能够投射正确的阴影。这些设置会同时影响 GUI 和仿真摄像头。

默认情况下，为了保持仿真速度，摄像头传感器使用的阴影质量低于 GUI（由 ``<sensor_shadow_cascades>`` 配置）。更多信息请参阅 `光照和阴影配置 <https://mvsimulator.readthedocs.io/en/latest/world_lighting.html>`_。

**无头模式和快于实时的仿真：**

MVSim 可以在不显示 GUI 的情况下运行，也可以配置仿真速度。这对于自动化测试和强化学习工作流很有用。

与其他仿真器的比较
------------------

与其他仿真器相比，MVSim 有其不同的定位。

优势：

* 非常轻量：CPU 和内存占用低，启动速度快。
* 专注于车辆动力学，提供多种摩擦和传动系统模型。
* 使用简单的 XML 世界格式，易于上手。
* 原生支持多机器人仿真，并为每辆车提供独立的 ROS 2 命名空间。
* 支持快于实时的仿真，适合批量测试。
* 可以通过 XML 循环和条件语句程序化生成世界。

局限性：

* 物理仿真是二维的（基于 Box2D），不支持完整的三维刚体动力学。物体不会倾倒或飞起。高程地图虽然增加了地形高度，但物理模型从根本上仍然是二维的。
* 摄像头和 LiDAR 使用实时 OpenGL 渲染（支持阴影和多个光源），运行速度较快，但真实感不如基于游戏引擎的仿真器。
* 与 Gazebo 相比，预构建模型和环境的生态规模较小。
* 主要面向轮式移动机器人。

进一步学习
----------

* `MVSim 文档 <https://mvsimulator.readthedocs.io/>`_
* `MVSim GitHub 仓库 <https://github.com/MRPT/mvsim>`_
* `MVSim 论文（SoftwareX） <https://doi.org/10.1016/j.softx.2023.101443>`_