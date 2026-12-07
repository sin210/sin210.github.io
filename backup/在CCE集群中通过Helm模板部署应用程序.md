### 1. 准备工作
*   注册华为账号并为账户充值  [^1] 。
*   首次使用 CCE 时，需登录 [CCE控制台](https://console.huaweicloud.com/cce2.0/?#/cce/cluster/list) 进行授权，同意创建 `cce_admin_trust` 委托  [^1] 。

### 2. 创建集群
*   登录 CCE 控制台，单击“购买集群”  [^1] 。
*   配置集群基础参数（如集群类型、计费模式、名称、版本等）和网络参数（如 VPC、子网、容器网段等）  [^1] 。
*   选择插件并确认规格，单击“提交”创建集群  [^1] 。

### 3. 创建节点池和节点
*   进入集群控制台，选择“节点管理”，单击“创建节点池”  [^1] 。
*   配置节点池参数（如节点类型、规格、容器引擎、操作系统等），建议节点规格 vCPU≥4核，内存≥8 GiB  [^1] 。
*   提交创建节点池，并在节点池创建成功后，通过“扩缩容”功能创建节点（例如创建 2 个节点）  [^1] 。

### 4. 连接集群
*   在一台虚拟机上使用 `kubectl` 命令行工具连接刚刚创建的集群  [^1] 。

### 5. 安装 Helm
在连接集群的虚拟机上安装 Helm 工具（以 Helm v3.7.0 为例）  [^1] ：

1.  下载 Helm 客户端：
    ```bash
    wget https://get.helm.sh/helm-v3.7.0-linux-amd64.tar.gz
    ```
2.  解压 Helm 包：
    ```bash
    tar -xzvf helm-v3.7.0-linux-amd64.tar.gz
    ```
3.  将 Helm 复制到系统 path 路径下（如 `/usr/local/bin/helm`）：
    ```bash
    mv linux-amd64/helm /usr/local/bin/helm
    ```
4.  查看 Helm 版本以验证安装：
    ```bash
    helm version
    ```

### 6. 部署模板
*   使用 Helm 安装命令在集群中创建 WordPress 工作负载，并为其创建一个可供公网访问的服务  [^1] 。
    *   *注：上下文未提供具体的 `helm install` 命令参数，但指出此步骤用于创建 WordPress 工作负载和服务。*

### 7. 访问 WordPress
*   从公网访问刚刚创建的 WordPress 网站  [^1] 。

### 8. 后续操作
*   如果完成实践后不需要继续使用集群，请及时清理资源以免产生额外扣费  [^1] 。