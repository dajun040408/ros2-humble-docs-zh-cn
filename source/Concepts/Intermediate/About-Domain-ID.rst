.. redirect-from::

   Concepts/About-Domain-ID

ROS 域 ID
=========

.. contents:: 目录
   :local:

概述
----

如其他章节所述，ROS 2 默认使用 DDS 作为通信中间件。在 DDS 中，域 ID（Domain ID）是让多个逻辑网络共享同一个物理网络的主要机制。同一域中的 ROS 2 节点可以相互发现并发送消息，而不同域中的 ROS 2 节点无法相互发现和通信。默认情况下，所有 ROS 2 节点都使用域 ID 0。

为了避免同一网络上运行 ROS 2 的不同计算机组相互干扰，应为每个计算机组设置不同的域 ID。

选择域 ID（简要说明）
--------------------

下文将解释 ROS 2 中建议使用的域 ID 范围是如何推导出来的。如果不需要了解推导过程，只想选择一个安全的数值，可以直接选择 0 到 101（包含两端）之间的域 ID。

选择域 ID（详细说明）
--------------------

DDS 使用域 ID 计算用于发现和通信的 UDP 端口。端口计算方式详见 `此文章 <https://community.rti.com/content/forum-topic/statically-configure-firewall-let-omg-dds-traffic-through>`__。

根据基本网络知识，UDP 端口是一个 `无符号 16 位整数 <https://en.wikipedia.org/wiki/User_Datagram_Protocol#Ports>`__，因此可分配的最大端口号为 65535。根据上述文章中的公式进行计算，可知最大可分配的域 ID 为 232，最小值为 0。

平台特定限制
^^^^^^^^^^^^

为了获得最大的兼容性，选择域 ID 时还应遵守一些平台特定的限制。尤其应避免将域 ID 映射到操作系统的 `临时端口范围 <https://en.wikipedia.org/wiki/Ephemeral_port>`__。这样可以避免 ROS 2 节点使用的端口与计算机上的其他网络服务发生冲突。

以下是有关各平台临时端口范围的说明：

.. tabs::

   .. group-tab:: Linux

      Linux 内核默认使用 32768～60999 作为临时端口。因此，域 ID 0～101 和 215～232 可以安全使用，不会与临时端口冲突。
      在 Linux 中，可以通过设置 ``/proc/sys/net/ipv4/ip_local_port_range`` 中的自定义值来配置临时端口范围。如果使用了自定义临时端口范围，则可能需要相应调整上述数字。

   .. group-tab:: macOS

      macOS 默认的临时端口范围为 49152～65535。因此，域 ID 0～166 可以安全使用，不会与临时端口冲突。
      在 macOS 中，可以通过设置 ``net.inet.ip.portrange.first`` 和 ``net.inet.ip.portrange.last`` 的自定义 sysctl 值来配置临时端口范围。如果使用了自定义临时端口范围，则可能需要相应调整上述数字。

   .. group-tab:: Windows

      Windows 默认的临时端口范围为 49152～65535。因此，域 ID 0～166 可以安全使用，不会与临时端口冲突。
      在 Windows 中，可以通过 `netsh <https://docs.microsoft.com/en-us/troubleshoot/windows-server/networking/default-dynamic-port-range-tcpip-chang>`__ 配置临时端口范围。如果使用了自定义临时端口范围，则可能需要相应调整上述数字。

参与者数量限制
^^^^^^^^^^^^^^

计算机上运行的每个 ROS 2 进程都会创建一个 DDS“参与者”（participant）。每个 DDS 参与者会占用计算机上的两个端口，因此，如果一台计算机上运行超过 120 个 ROS 2 进程，端口分配就可能延伸到其他域 ID 或临时端口范围。

以域 ID 1 和 2 为例：

- 域 ID 1 使用端口 7650 和 7651 进行多播。
- 域 ID 2 使用端口 7900 和 7901 进行多播。
- 在域 ID 1 中创建第 1 个进程（第 0 个参与者）时，单播使用端口 7660 和 7661。
- 在域 ID 1 中创建第 120 个进程（第 119 个参与者）时，单播使用端口 7898 和 7899。
- 在域 ID 1 中创建第 121 个进程（第 120 个参与者）时，单播使用端口 7900 和 7901，与域 ID 2 的端口发生重叠。

如果可以确定计算机始终只使用一个域 ID，并且域 ID 足够低，那么安全创建的 ROS 2 进程数量可以超过上述限制。

选择接近平台特定域 ID 范围上限的域 ID 时，还需要考虑另一项限制。

例如，假设一台 Linux 计算机使用域 ID 101：

- 计算机上的第 0 个 ROS 2 进程会连接端口 32650、32651、32660 和 32661。
- 第 1 个 ROS 2 进程会连接端口 32650、32651、32662 和 32663。
- 第 53 个 ROS 2 进程会连接端口 32650、32651、32766 和 32767。
- 第 54 个 ROS 2 进程会连接端口 32650、32651、32768 和 32769，从而进入临时端口范围。

因此，在 Linux 上使用域 ID 101 时，建议创建的进程数量最多为 54 个。同样，在 Linux 上使用域 ID 232 时，由于最大端口号为 65535，建议创建的进程数量最多为 63 个。

macOS 和 Windows 的情况类似，但数值有所不同。在 macOS 和 Windows 上，如果选择范围上限 166 作为域 ID，那么在进入临时端口范围之前，一台计算机最多可以创建 120 个 ROS 2 进程。

域 ID 到 UDP 端口计算器
^^^^^^^^^^^^^^^^^^^^^^^^

下面的计算器根据域 ID 和参与者 ID，计算 DDS 使用的发现多播端口、用户多播端口、发现单播端口和用户单播端口。

.. raw:: html

    <table>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>域 ID：</label></td>
        <td><input type="number" min="0" max="232" size="3" class="display" value="0" id="domainID" onChange="calculate(this.value)"/></td>
      </tr>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>参与者 ID：</label></td>
        <td><input type="number" min="0" size="3" class="display" value="0" id="participantID" onChange="calculate(this.value)"/></td>
      </tr>
    </table>
    <hr/>
    <table>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>发现多播端口：</label></td>
        <td><input type="text" size="5" class="discoveryMulticastPort" disabled/></td>
      </tr>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>用户多播端口：</label></td>
        <td><input type="text" size="5" class="userMulticastPort" disabled/></td>
      </tr>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>发现单播端口：</label></td>
        <td><input type="text" size="5" class="discoveryUnicastPort" disabled/></td>
      </tr>
      <tr>
        <td style="text-align: right; vertical-align: middle;"><label>用户单播端口：</label></td>
        <td><input type="text" size="5" class="userUnicastPort" disabled/></td>
      </tr>
    </table>
    <br/>
    <br/>

    <script type="text/javascript">
      window.addEventListener('load', (event) => {
         calculate(event);
      });
      const discoveryMcastPort = document.querySelector('.discoveryMulticastPort');
      const userMcastPort = document.querySelector('.userMulticastPort');
      const discoveryUnicastPort = document.querySelector('.discoveryUnicastPort');
      const userUnicastPort = document.querySelector('.userUnicastPort');

      const domainID = document.getElementById('domainID');
      const participantID = document.getElementById('participantID');

      // calculate function
      function calculate(event) {
        const d0 = 0;
        const d2 = 1;
        const d1 = 10;
        const d3 = 11;
        const PB = 7400;
        const DG = 250;
        const PG = 2;

        discoveryMcastPort.value = PB + (DG * domainID.value) + d0;
        userMcastPort.value = PB + (DG * domainID.value) + d2;
        discoveryUnicastPort.value = PB + (DG * domainID.value) + d1 + (PG * participantID.value);
        userUnicastPort.value = PB + (DG * domainID.value) + d3 + (PG * participantID.value);
      }
    </script>