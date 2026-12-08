.. note::

   ``rclcpp/rclcpp.hpp`` 是一个*便利头文件*。
   它会一次性引入整个 ``rclcpp`` API，包括节点、发布者、订阅者、服务、定时器、参数、执行器、频率控制、等待集等。因此，每个包含该头文件的编译单元，都会针对自己实际上并未使用的功能进行编译。

   在教程之外的实际项目中，建议只包含代码实际调用的 API 所对应的头文件。
   例如，``rclcpp::Node`` 在 ``rclcpp/node.hpp`` 中声明，``rclcpp::spin`` 在 ``rclcpp/executors.hpp`` 中声明，而 ``rclcpp::init`` 和 ``rclcpp::shutdown`` 在 ``rclcpp/utilities.hpp`` 中声明。
   对于从不创建节点或调用 spin 的编译单元（例如头文件、插件，以及只需要 ``rclcpp/qos.hpp`` 或 ``rclcpp/time.hpp`` 等少量功能的辅助库），这种做法带来的编译开销节省最为明显，因为 ``rclcpp/node.hpp`` 和 ``rclcpp/executors.hpp`` 本身也相当庞大。
   ``rclcpp/rclcpp.hpp`` 基本上只是这些头文件的集合，因此在判断实际需要哪些头文件时，可以先查看它。