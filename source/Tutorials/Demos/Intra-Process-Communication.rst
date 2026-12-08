.. redirect-from::

    Intra-Process-Communication
    Tutorials/Intra-Process-Communication

配置高效的进程内通信
================================================

.. contents:: 目录
   :depth: 2
   :local:

背景
----------

ROS 应用通常由多个独立节点组合而成。每个节点负责范围较窄的任务，并与系统其他部分解耦。这有助于隔离故障、加快开发、提高模块化程度并复用代码，但通常会带来性能开销。

ROS 1 开发后期，节点高效组合的需求逐渐明显，因此引入了 Nodelet。ROS 2 希望通过重新设计节点，解决 Nodelet 的一些根本问题，进一步改进该设计。

本演示展示如何手动组合节点：分别定义节点，再将它们组合到不同进程布局中，而无需修改节点代码或限制其能力。

安装演示程序
--------------------

有关安装 ROS 2 的详情，请参阅 :doc:`安装说明 <../../Installation>`。

如果通过软件包安装 ROS 2，请确保安装 ``ros-{DISTRO}-intra-process-demo``。如果下载归档包或从源码构建 ROS 2，该演示程序已经包含在安装内容中。

运行并理解演示
-----------------------------------

本演示包含多个示例：一些是用于展示进程内通信功能的简单示例，另一些是使用 OpenCV 的端到端示例，展示如何将节点重新组合成不同配置。

双节点流水线演示
^^^^^^^^^^^^^^^^^^^^^^^^^^

该演示用于展示：当发布者和订阅者使用 ``std::unique_ptr`` 发布和订阅消息时，进程内发布/订阅连接可以实现消息零拷贝传输。

首先查看示例源码：

https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/intra_process_demo/src/two_node_pipeline/two_node_pipeline.cpp

.. code-block:: c++

   #include <chrono>
   #include <cinttypes>
   #include <cstdio>
   #include <memory>
   #include <string>
   #include <utility>

   #include "rclcpp/rclcpp.hpp"
   #include "std_msgs/msg/int32.hpp"

   using namespace std::chrono_literals;

   // 产生消息的节点。
   struct Producer : public rclcpp::Node
   {
     Producer(const std::string & name, const std::string & output)
     : Node(name, rclcpp::NodeOptions().use_intra_process_comms(true))
     {
       // 在输出话题上创建发布者。
       pub_ = this->create_publisher<std_msgs::msg::Int32>(output, 10);
       std::weak_ptr<std::remove_pointer<decltype(pub_.get())>::type> captured_pub = pub_;
       // 创建定时器，以约 1 Hz 的频率向输出话题发布消息。
       auto callback = [captured_pub]() -> void {
           auto pub_ptr = captured_pub.lock();
           if (!pub_ptr) {
             return;
           }
           static int32_t count = 0;
           std_msgs::msg::Int32::UniquePtr msg(new std_msgs::msg::Int32());
           msg->data = count++;
           printf(
             "Published message with value: %d, and address: 0x%" PRIXPTR "\n", msg->data,
             reinterpret_cast<std::uintptr_t>(msg.get()));
           pub_ptr->publish(std::move(msg));
         };
       timer_ = this->create_wall_timer(1s, callback);
     }

     rclcpp::Publisher<std_msgs::msg::Int32>::SharedPtr pub_;
     rclcpp::TimerBase::SharedPtr timer_;
   };

   // 消费消息的节点。
   struct Consumer : public rclcpp::Node
   {
     Consumer(const std::string & name, const std::string & input)
     : Node(name, rclcpp::NodeOptions().use_intra_process_comms(true))
     {
       // 创建输入话题的订阅者，并在收到新消息时打印信息。
       sub_ = this->create_subscription<std_msgs::msg::Int32>(
         input,
         10,
         [](std_msgs::msg::Int32::UniquePtr msg) {
           printf(
             " Received message with value: %d, and address: 0x%" PRIXPTR "\n", msg->data,
             reinterpret_cast<std::uintptr_t>(msg.get()));
         });
     }

     rclcpp::Subscription<std_msgs::msg::Int32>::SharedPtr sub_;
   };

   int main(int argc, char * argv[])
   {
     setvbuf(stdout, NULL, _IONBF, BUFSIZ);
     rclcpp::init(argc, argv);
     rclcpp::executors::SingleThreadedExecutor executor;

     auto producer = std::make_shared<Producer>("producer", "number");
     auto consumer = std::make_shared<Consumer>("consumer", "number");

     executor.add_node(producer);
     executor.add_node(consumer);
     executor.spin();

     rclcpp::shutdown();

     return 0;
   }

从 ``main`` 函数可以看到，示例创建了生产者节点和消费者节点，将它们添加到单线程执行器中，然后调用 ``spin``。

查看 ``Producer`` 结构体中的生产者节点实现，可以看到它创建了一个向 ``number`` 话题发布消息的发布者，以及一个定时器。定时器会周期性地创建新消息，打印消息的内存地址和数据值，然后发布消息。

消费者节点相对简单。``Consumer`` 结构体只订阅 ``number`` 话题，并打印收到消息的内存地址和数据值。

预期结果是：生产者打印一个消息地址和数据值，消费者打印出的地址和值与之匹配。这说明进程内通信正在工作，并且至少在简单节点图中避免了不必要的消息复制。

先加载环境设置文件，然后执行 ``ros2 run intra_process_demo two_node_pipeline`` 运行演示：

.. code-block:: console

   $ ros2 run intra_process_demo two_node_pipeline
   Published message with value: 0, and address: 0x7fb02303faf0
   Published message with value: 1, and address: 0x7fb020cf0520
    Received message with value: 1, and address: 0x7fb020cf0520
   Published message with value: 2, and address: 0x7fb020e12900
    Received message with value: 2, and address: 0x7fb020e12900
   Published message with value: 3, and address: 0x7fb020cf0520
    Received message with value: 3, and address: 0x7fb020cf0520
   Published message with value: 4, and address: 0x7fb020e12900
    Received message with value: 4, and address: 0x7fb020e12900
   Published message with value: 5, and address: 0x7fb02303cea0
    Received message with value: 5, and address: 0x7fb02303cea0
   [...]

可以看到，消息大约每秒传输一次，因为定时器被设置为每秒触发一次。

还可以注意到，第一个值为 ``0`` 的消息没有对应的 ``Received message ...`` 输出。这是因为发布/订阅采用“尽力而为”（best effort）方式，而且没有启用类似“锁存”（latching）的行为。如果发布者在订阅建立之前发布消息，订阅者就不会收到该消息。这种竞争条件可能导致最初的几条消息丢失。本例中消息每秒才发布一次，因此通常只有第一条消息会丢失。

最后可以看到，数据值相同的 ``Published message...`` 和 ``Received message ...`` 输出具有相同地址。这说明订阅者收到的是发布者发布的同一个消息对象，而不是副本。这是因为发布和订阅都使用 ``std::unique_ptr``，消息所有权可以在系统中安全转移。也可以使用 ``const &`` 和 ``std::shared_ptr``，但这种情况下不会实现零拷贝。

循环流水线演示
^^^^^^^^^^^^^^^^^^^^^^^^

该演示与前一个类似，但生产者不会在每次迭代时创建新消息，而是始终使用同一个消息实例。实现方式是在节点图中创建一个环，并在执行器开始 ``spin`` 之前，由外部触发其中一个节点发布消息，从而启动通信过程：

https://github.com/ros2/demos/blob/{REPOS_FILE_BRANCH}/intra_process_demo/src/cyclic_pipeline/cyclic_pipeline.cpp

.. code-block:: c++

   #include <chrono>
   #include <cinttypes>
   #include <cstdio>
   #include <memory>
   #include <string>
   #include <utility>

   #include "rclcpp/rclcpp.hpp"
   #include "std_msgs/msg/int32.hpp"

   using namespace std::chrono_literals;

   // 该节点接收 Int32 消息，等待 1 秒后递增其数值并发送。
   struct IncrementerPipe : public rclcpp::Node
   {
     IncrementerPipe(const std::string & name, const std::string & in, const std::string & out)
     : Node(name, rclcpp::NodeOptions().use_intra_process_comms(true))
     {
       // 在输出话题上创建发布者。
       pub = this->create_publisher<std_msgs::msg::Int32>(out, 10);
       std::weak_ptr<std::remove_pointer<decltype(pub.get())>::type> captured_pub = pub;
       // 在输入话题上创建订阅者。
       sub = this->create_subscription<std_msgs::msg::Int32>(
         in,
         10,
         [captured_pub](std_msgs::msg::Int32::UniquePtr msg) {
           auto pub_ptr = captured_pub.lock();
           if (!pub_ptr) {
             return;
           }
           printf(
             "Received message with value:         %d, and address: 0x%" PRIXPTR "\n", msg->data,
             reinterpret_cast<std::uintptr_t>(msg.get()));
           printf("  sleeping for 1 second...\n");
           if (!rclcpp::sleep_for(1s)) {
             return;    // 如果休眠失败（例如用户按下 :kbd:`Ctrl+C`），则返回。
           }
           printf("  done.\n");
           msg->data++;    // 将消息中的数据递增。
           printf(
             "Incrementing and sending with value: %d, and address: 0x%" PRIXPTR "\n", msg->data,
             reinterpret_cast<std::uintptr_t>(msg.get()));
           pub_ptr->publish(std::move(msg));    // 将消息发送到输出话题。
         });
     }

     rclcpp::Publisher<std_msgs::msg::Int32>::SharedPtr pub;
     rclcpp::Subscription<std_msgs::msg::Int32>::SharedPtr sub;
   };

   int main(int argc, char * argv[])
   {
     setvbuf(stdout, NULL, _IONBF, BUFSIZ);
     rclcpp::init(argc, argv);
     rclcpp::executors::SingleThreadedExecutor executor;

     // 将两个 IncrementerPipe 的输入和输出话题连接起来，创建一个简单循环。
     // 预期消息在两个节点之间传递时，其内存地址始终不变。
     auto pipe1 = std::make_shared<IncrementerPipe>("pipe1", "topic1", "topic2");
     auto pipe2 = std::make_shared<IncrementerPipe>("pipe2", "topic2", "topic1");
     rclcpp::sleep_for(1s);  // 等待订阅建立，避免竞争条件。
     // 发布第一条消息，以启动循环。
     std::unique_ptr<std_msgs::msg::Int32> msg(new std_msgs::msg::Int32());
     msg->data = 42;
     printf(
       "Published first message with value:  %d, and address: 0x%" PRIXPTR "\n", msg->data,
       reinterpret_cast<std::uintptr_t>(msg.get()));
     pipe1->pub->publish(std::move(msg));

     executor.add_node(pipe1);
     executor.add_node(pipe2);
     executor.spin();

     rclcpp::shutdown();

     return 0;
   }

与前一个演示不同，本演示只定义一种 Node 类型，但使用不同名称和配置实例化两次。最终形成 ``pipe1`` -> ``pipe2`` -> ``pipe1`` ... 的循环节点图。

``pipe1->pub->publish(std::move(msg));`` 这一行启动整个过程。此后，两个节点分别在自己的订阅回调中调用 ``publish``，使消息在节点之间来回传递。

预期结果是，节点每秒将消息传递一次，并在每次传递时递增消息数值。由于消息以 ``unique_ptr`` 形式发布和订阅，因此从一开始创建的同一个消息实例会被持续复用。

运行该示例以验证上述预期：

.. code-block:: console

   $ ros2 run intra_process_demo cyclic_pipeline
   Published first message with value:  42, and address: 0x7fd2ce0a2bc0
   Received message with value:         42, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
     done.
   Incrementing and sending with value: 43, and address: 0x7fd2ce0a2bc0
   Received message with value:         43, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
     done.
   Incrementing and sending with value: 44, and address: 0x7fd2ce0a2bc0
   Received message with value:         44, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
     done.
   Incrementing and sending with value: 45, and address: 0x7fd2ce0a2bc0
   Received message with value:         45, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
     done.
   Incrementing and sending with value: 46, and address: 0x7fd2ce0a2bc0
   Received message with value:         46, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
     done.
   Incrementing and sending with value: 47, and address: 0x7fd2ce0a2bc0
   Received message with value:         47, and address: 0x7fd2ce0a2bc0
     sleeping for 1 second...
   [...]

每次迭代都应看到数值不断增加，初始值为 42。整个过程中示例始终复用同一条消息；指针地址保持不变，证明没有发生不必要的消息复制。

图像流水线演示
^^^^^^^^^^^^^^^^^^^^^^^

本演示使用 OpenCV 捕获图像、添加标注，然后显示图像。

.. note::

  If you are on macOS and these examples do not work or you receive an error like ``ddsi_conn_write failed -1``, then you'll need to increase your system wide UDP packet size:

  .. code-block:: console

    $ sudo sysctl -w net.inet.udp.recvspace=209715
    $ sudo sysctl -w net.inet.udp.maxdgram=65500

  这些更改在系统重启后不会保留。

简单流水线
~~~~~~~~~~~~~~~

首先创建由三个节点组成的流水线，排列方式如下：``camera_node`` -> ``watermark_node`` -> ``image_view_node``。

``camera_node`` 从计算机的摄像头设备 ``0`` 读取图像，在图像上写入信息后发布。``watermark_node`` 订阅 ``camera_node`` 的输出，在图像上添加更多文字后再次发布。最后，``image_view_node`` 订阅 ``watermark_node`` 的输出，继续向图像写入文字，并使用 ``cv::imshow`` 显示图像。

每个节点都会使用 ``cv::putText`` 将进程 ID 和 ROS 消息指针地址写入图像。水印节点和图像查看节点会在不复制图像的情况下修改图像。因此，只要这些节点位于同一进程中，且节点图保持上述流水线结构，图像上标注的地址就应全部相同。

.. note::

   On some systems (we've seen it happen on Linux), the address printed to the screen might not change.
   This is because the same unique pointer is being reused.
   In this situation, the pipeline is still running.

Let's run the demo by executing the following executable:

.. code-block:: console

   $ ros2 run intra_process_demo image_pipeline_all_in_one

You should see something like this:


.. image:: images/intra-process-demo-pipeline-single-window.png


按空格键可以暂停图像渲染，再次按空格键可以恢复。也可以按 ``q`` 或 ``ESC`` 退出。

暂停图像查看器后，可以比较图像上写入的地址，并确认它们相同。

包含两个图像查看器的流水线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

接下来查看一个与上例类似的示例，区别在于它包含两个图像查看节点。所有节点仍位于同一进程中，但现在会创建两个 ``image_view_node`` 实例，因此应出现两个图像查看窗口。（macOS 用户请注意：两个图像窗口可能相互重叠。）使用以下命令运行：

.. code-block:: console

   $ ros2 run intra_process_demo image_pipeline_with_two_image_view


.. image:: images/intra-process-demo-pipeline-two-windows-copy.png


Just like the last example, you can pause the rendering with the spacebar and continue by pressing the spacebar a second time.
You can stop the updating to inspect the pointers written to the screen.

如上方示例图所示，其中一个图像上的所有指针都相同；另一个图像的前两个指针与第一个图像相同，但第二个图像中的最后一个指针不同。要理解这一现象，需要查看节点图的拓扑结构：

.. code-block:: bash

   camera_node -> watermark_node -> image_view_node
                                 -> image_view_node2

The link between the ``camera_node`` and the ``watermark_node`` can use the same pointer without copying because there is only one intra-process subscription to which the message should be delivered.
But for the link between the ``watermark_node`` and the two image view nodes the relationship is one to many, so if the image view nodes were using ``unique_ptr`` callbacks then it would be impossible to deliver the ownership of the same pointer to both.
It can be, however, delivered to one of them.
Which one would get the original pointer is not defined, but instead is simply the last to be delivered.
And so one of the images being viewed is the original, with all the pointers the same, and the other is a copy of the original image, made between the ``watermark_node`` and one of the ``image_view_node`` instances, which will have a different pointer for the third line of text.

包含进程间查看器的流水线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

另一个需要验证的重要问题是：添加进程间订阅者时，不能破坏进程内零拷贝行为。为此，可以先运行第一个图像流水线演示 ``image_pipeline_all_in_one``，再单独运行一个 ``image_view_node`` 实例（注意在终端命令前加上 ``ros2 run intra_process_demo``）。运行结果类似如下：


.. image:: images/intra-process-demo-pipeline-inter-process.png


由于很难同时暂停两个图像窗口，因此两幅图像可能无法完全对应。但需要注意的是，``image_pipeline_all_in_one`` 的图像查看窗口中，每个处理步骤显示的地址仍然相同。这说明即使同时存在外部订阅者，进程内零拷贝行为仍然得以保留。进程间图像查看窗口中，前两行文字对应的进程 ID 与第三行不同；第三行显示的是独立图像查看器自身的进程 ID。
