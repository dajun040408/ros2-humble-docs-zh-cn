.. redirect-from::

    Tutorials/Security/The-Keystore

.. _The-Keystore:

理解 ROS 2 安全密钥库
=====================

**目标：** 了解 ROS 2 安全密钥库中的文件。

**教程级别：** 高级

**预计时间：** 15 分钟

.. contents:: 目录
   :depth: 2
   :local:

背景
----

``sros2`` 软件包可用于创建启用 ROS 2 安全机制所需的密钥、证书和策略。不过，安全配置具有很高的灵活性。了解 ROS 2 Security Keystore，有助于将其集成到现有 PKI（Public Key Infrastructure，公钥基础设施）中，并按照组织的安全策略管理敏感密钥材料。

安全制品的位置
--------------

在前面的教程中启用通信安全后，可以检查启用安全功能时创建的文件。这些文件使加密通信成为可能。

``sros2`` 工具（``ros2 security ...``）会将文件分为公共、私有和 enclave 密钥材料。

ROS 使用环境变量 ``ROS_SECURITY_KEYSTORE`` 指定密钥库目录。本教程使用的目录为 ``~/sros2_demo/demo_keystore``。

公共密钥材料
^^^^^^^^^^^^

在 ``~/sros2_demo/demo_keys/public`` 公共目录中，可以找到三个加密证书。不过，身份和权限证书实际上只是指向证书颁发机构（CA）证书的链接。

在 PKI 中，`Certificate Authority（证书颁发机构） <https://en.wikipedia.org/wiki/Certificate_authority>`_ 是信任锚，用于验证参与者的身份和权限。对于 ROS 来说，这意味着 ROS 计算图中的所有节点（甚至可能扩展到整个机器人车队）都能够建立相互信任关系。

将证书颁发机构的证书 ``ca.cert.pem`` 放置在机器人上的正确位置后，所有使用同一个 CA 的 ROS 节点都可以相互验证。

虽然本教程会临时创建 CA，但在生产系统中，应按照预先制定的安全计划创建 CA。通常，生产系统的 CA 会离线创建，并在设备初始配置时部署到机器人上。CA 可以为每台机器人单独创建，也可以由一组需要相互信任的机器人共享。

DDS（以及 ROS）支持将身份信任链和权限信任链分离，因此两种功能可以使用不同的证书颁发机构。在大多数 ROS 系统的安全计划中，没有必要分离这两种职责，因此安全工具通常会生成一个同时用于身份和权限的 CA。

可以使用 ``openssl`` 查看 X.509 证书，并将其以文本形式显示：

.. code-block:: console

   $ cd ~/sros2_demo/demo_keys/public
   $ openssl x509 -in ca.cert.pem -text -noout

输出内容应与以下内容类似：

.. code-block:: text

   Certificate:
       Data:
           Version: 3 (0x2)
           Serial Number:
               02:8e:9a:24:ea:10:55:cb:e6:ea:e8:7a:c0:5f:58:6d:37:42:78:aa
           Signature Algorithm: ecdsa-with-SHA256
           Issuer: CN = sros2CA
           Validity
               Not Before: Jun  1 16:57:37 2021 GMT
               Not After : May 31 16:57:37 2031 GMT
           Subject: CN = sros2CA
           Subject Public Key Info:
               Public Key Algorithm: id-ecPublicKey
                   Public-Key: (256 bit)
                   pub:
                       04:71:e9:37:d7:32:ba:b8:a0:97:66:da:9f:e3:c4:
                       08:4f:7a:13:59:24:c6:cf:6a:f7:95:c5:cd:82:c0:
                       7f:7f:e3:90:dd:7b:0f:77:d1:ee:0e:af:68:7c:76:
                       a9:ca:60:d7:1e:2c:01:d7:bc:7e:e3:86:2a:9f:38:
                       dc:ed:39:c5:32
                   ASN1 OID: prime256v1
                   NIST CURVE: P-256
           X509v3 extensions:
               X509v3 Basic Constraints: critical
                   CA:TRUE, pathlen:1
       Signature Algorithm: ecdsa-with-SHA256

关于该 CA 证书，需要注意以下几点：

* 证书主题名称 ``sros2CA`` 是 ``sros2`` 工具提供的默认值。
* 证书从创建之日起有效期为十年。
* 与所有证书一样，该证书包含用于公钥/私钥加密的公钥。
* 作为根证书颁发机构，该证书是一个 `自签名证书 <https://en.wikipedia.org/wiki/Self-signed_certificate>`_，即使用自己的私钥签名。

由于这是公共证书，可以根据需要将其复制到 ROS 系统中的其他设备，以便在整个系统中建立信任关系。

私有密钥材料
^^^^^^^^^^^^

私有密钥材料位于密钥库目录 ``~/sros2_demo/demo_keys/private`` 中。与 ``public`` 目录类似，该目录包含一个 CA 私钥 ``ca.key.pem``，以及指向该私钥的符号链接，分别作为身份 CA 和权限 CA 私钥使用。

.. warning::

   请保护该私钥，并创建安全备份！

这是与公共证书颁发机构对应的私钥，也是整个 ROS 系统安全机制的信任锚。你将使用它修改 ROS 计算图的加密策略，并向系统添加新的 ROS 参与者。

根据机器人的安全需求，可以通过文件访问权限限制对该密钥的访问，将密钥锁定到另一个账户，或者将密钥从机器人上移出，存储到其他系统或设备中。

如果该文件丢失，就无法再修改访问权限，也无法向系统添加新的参与者。同样，任何能够访问该文件的用户或进程，都有能力修改系统策略和参与者。

该文件只在配置机器人时需要，机器人正常运行时并不需要它。因此，可以安全地将其存储在离线系统或可移动介质中。

``sros2`` 工具使用 `椭圆曲线密码学 <https://en.wikipedia.org/wiki/Elliptic-curve_cryptography>`_，而不是 RSA，以获得更高的安全性和更短的密钥长度。使用以下命令查看椭圆曲线私钥的详细信息：

.. code-block:: console

   $ cd ~/sros2_demo/demo_keys/private
   $ openssl ec -in ca.key.pem -text -noout
   read EC key
   Private-Key: (256 bit)
   priv:
       93:da:76:b9:e3:91:ab:e9:42:76:f2:38:f1:9d:94:
       90:5e:b5:96:7b:7f:71:ee:13:1b:d4:a0:f9:48:fb:
       ae:77
   pub:
       04:71:e9:37:d7:32:ba:b8:a0:97:66:da:9f:e3:c4:
       08:4f:7a:13:59:24:c6:cf:6a:f7:95:c5:cd:82:c0:
       7f:7f:e3:90:dd:7b:0f:77:d1:ee:0e:af:68:7c:76:
       a9:ca:60:d7:1e:2c:01:d7:bc:7e:e3:86:2a:9f:38:
       dc:ed:39:c5:32
   ASN1 OID: prime256v1
   NIST CURVE: P-256

除了私钥本身，还可以看到这里列出了公钥。它与 CA 证书 ``ca.cert.pem`` 中列出的公钥相匹配。

域治理策略
^^^^^^^^^^

可以在密钥库的 enclave 目录中找到域治理策略，路径为 ``~/sros2_demo/demo_keys/enclaves``。

该目录包含 XML 格式的治理策略文件 ``governance.xml``，以及由权限 CA 签名后的文件副本 ``governance.p7s``。

``governance.p7s`` 文件包含域范围的设置，例如如何处理未经身份验证的参与者、是否加密发现信息，以及话题访问的默认规则。

可以使用以下命令验证治理文件的 `S/MIME 签名 <https://en.wikipedia.org/wiki/S/MIME>`_：

.. code-block:: console

   $ openssl smime -verify -in governance.p7s -CAfile ../public/permissions_ca.cert.pem

该命令会打印 XML 文档。输出的最后一行应为 ``Verification successful``，表示该文件已由权限 CA 正确签名。

安全 Enclave
^^^^^^^^^^^^

安全进程（通常是 ROS 节点）运行在安全 enclave 中。最简单的情况是将所有进程放在同一个 enclave 中，这样所有进程都会使用相同的安全策略。

如果希望对不同进程应用不同策略，可以在启动进程时为它们指定不同的安全 enclave。有关安全 enclave 的更多细节，请参阅 `设计文档 <https://design.ros2.org/articles/ros2_security_enclaves.html>`_。

运行节点时，可以使用 ROS 参数 ``--enclave`` 指定安全 enclave。

**每个安全 enclave 都需要六个文件**才能启用安全机制。每个文件**必须**使用下文指定的名称，并符合 `DDS Security 标准 <https://www.omg.org/spec/DDS-SECURITY/1.1/About-DDS-SECURITY/>`_。

为了避免在不同 enclave 中重复存储相同文件，``sros2`` 工具会为每个 enclave 创建链接，指向前面介绍的统一治理策略、身份 CA 和权限 CA 文件。

下面以 ``listener`` enclave 为例，查看其中的六个文件。其中三个文件专属于该 enclave，另外三个文件则由整个 ROS 系统共享：

* ``key.pem``：用于在该 enclave 内加密和解密的私钥。
* ``cert.pem``：该 enclave 的公共证书，由身份 CA 签名。
* ``permissions.p7s``：该 enclave 的权限文件，由权限 CA 签名。
* ``governance.p7s``：指向该域已签名安全策略文件的链接。
* ``identity_ca.cert.pem``：指向该域身份 CA 的链接。
* ``permissions_ca.cert.pem``：指向该域权限 CA 的链接。

私有加密密钥 ``key.pem`` 应按照安全计划妥善保护。该密钥用于加密、解密和验证此 enclave 内的通信。

如果密钥丢失或被盗，应撤销该密钥，并为此 enclave 创建新的身份。

该目录中还会创建 ``permissions.xml`` 文件，可以使用它重新生成已签名的权限文件。不过，启用安全机制时并不需要该 XML 文件，因为 DDS 实际使用的是已经签名的文件。

知识测验
--------

下面通过几个问题检查你对 ROS 安全密钥库的理解。

首先打开一个新终端，并使用前面教程创建的密钥库启用安全机制：

.. code-block:: console

   $ export ROS_SECURITY_KEYSTORE=~/sros2_demo/demo_keystore
   $ export ROS_SECURITY_ENABLE=true
   $ export ROS_SECURITY_STRATEGY=Enforce
   $ cd ~/sros2_demo/demo_keys/enclaves/talker_listener/listener

开始之前，请备份 ``permissions.p7s`` 文件。

.. tabs::

  .. group-tab:: 问题 1

    使用文本编辑器打开 ``permissions.p7s``。对 XML 内容进行一个很小的修改（例如添加一个空格或空行），然后保存文件。

    启动 listener 节点：

    .. code-block:: console

       $ ros2 run demo_nodes_cpp listener --ros-args --enclave /talker_listener/listener

    你预计会发生什么？

    你能否启动 talker 节点？

    .. code-block:: console

       $ ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker

    启动 listener 和启动 talker 有什么区别？

  .. group-tab:: 答案 1

    listener 无法启动，并会抛出错误。修改 ``permissions.p7s`` 文件后，即使修改非常微小，文件签名也会失效。当安全机制已启用且处于强制执行模式时，节点不能使用无效的权限文件启动。

    talker 则会按预期启动。它使用的是另一个 enclave 中的 ``permissions.p7s`` 文件，该文件仍然有效。

.. tabs::

  .. group-tab:: 问题 2

    使用什么命令可以检查修改后的 ``permissions.p7s`` 文件的签名是否有效？

  .. group-tab:: 答案 2

    使用 ``openssl smime`` 命令检查 ``permissions.p7s`` 是否已由权限 CA 正确签名：

    .. code-block:: console

       $ openssl smime -verify -in permissions.p7s -CAfile permissions_ca.cert.pem

进入下一篇教程之前，请恢复原始且签名正确的 ``permissions.p7s`` 文件。