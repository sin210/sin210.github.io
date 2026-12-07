## 前置准备

在部署 WordPress 之前，需完成以下准备工作：

1. 注册华为账号并为账户充值。
2. 首次使用 CCE 时进行授权，同意创建 `cce_admin_trust` 委托。
3. 创建 CCE Standard 或 CCE Turbo 集群，配置网络参数（如 VPC、子网、容器网段等）。
4. 在集群中创建节点池和节点，建议节点规格 vCPU ≥ 4 核，内存 ≥ 8 GiB。
5. 部署 MySQL 工作负载并创建 Headless Service，WordPress 的环境变量需与 MySQL 配置保持一致（如 `MYSQL_USER`、`MYSQL_PASSWORD`、`MYSQL_DATABASE`）。

## 部署 WordPress 工作负载

### 方式一：使用 kubectl 命令行方式

#### 1. 创建部署配置文件

创建名为 `wordpress-deployment.yaml` 的文件，包含 Deployment 和 PersistentVolumeClaim（PVC）的定义：
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
      version: v1
  template:
    metadata:
      labels:
        app: wordpress
        version: v1
    spec:
      containers:
        - name: container-1
          image: wordpress:latest
          env:
            - name: WORDPRESS_DB_HOST
              value: mysql:3306
            - name: WORDPRESS_DB_USER
              value: db_user
            - name: WORDPRESS_DB_PASSWORD
              value: *****
            - name: WORDPRESS_DB_NAME
              value: database
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: 250m
              memory: 512Mi
          volumeMounts:
            - name: wordpress
              readOnly: false
              mountPath: /var/www/html
      imagePullSecrets:
        - name: default-secret
      volumes:
        - name: wordpress
          persistentVolumeClaim:
            claimName: wordpress
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wordpress
  namespace: default
  annotations:
    everest.io/disk-volume-type: SSD
    everest.io/enterprise-project-id: '0'
  labels:
    failure-domain.beta.kubernetes.io/region: cn-north-4
    failure-domain.beta.kubernetes.io/zone: cn-north-4b
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: csi-disk

参数说明：
- `WORDPRESS_DB_HOST`：数据库访问地址，格式为 Headless Service 名称加服务端口，本示例为 `mysql:3306`。
- `WORDPRESS_DB_USER`：需与 MySQL 的 `MYSQL_USER` 参数值保持一致。
- `WORDPRESS_DB_PASSWORD`：需与 MySQL 的 `MYSQL_PASSWORD` 参数值保持一致。
- `WORDPRESS_DB_NAME`：需与 MySQL 的 `MYSQL_DATABASE` 参数值保持一致。
- `mountPath`：WordPress 默认使用的路径为 `/var/www/html`。
- PVC 中的可用区必须和工作负载部署的节点可用区一致。

#### 2. 创建 WordPress 工作负载

执行以下命令应用配置：
bash
kubectl apply -f wordpress-deployment.yaml

#### 3. 验证工作负载状态

执行以下命令查看 Deployment 状态：
bash
kubectl get deployment

预期回显如下，表示创建成功：

NAME               READY     UP-TO-DATE   AVAILABLE   AGE 
wordpress          1/1       1            1           4m5s

### 方式二：使用控制台方式

1. 登录 CCE 控制台，进入集群控制台。
2. 在左侧菜单栏选择"工作负载"，单击右上角"创建负载"。
3. 填写工作负载基本信息：
   - 负载类型：无状态负载 Deployment
   - 负载名称：wordpress
   - 命名空间：default
   - 实例数量：1
4. 填写容器基本信息：
   - 镜像名称：wordpress，版本 latest
   - CPU 配额：申请 0.25 Core，限制 0.25 Core
   - 内存配额：申请 512 MiB，限制 512 MiB
5. 配置环境变量，确保值与 MySQL 配置一致：
   - `WORDPRESS_DB_HOST`：`mysql:3306`
   - `WORDPRESS_DB_USER`：`db_user`
   - `WORDPRESS_DB_PASSWORD`：自行设置的数据库密码
   - `WORDPRESS_DB_NAME`：`database`
6. 配置数据存储：在"数据存储"下选择已有存储卷声明（PVC）或创建新的 PVC，添加云硬盘存储作为 WordPress 的存储。

## 创建服务以访问 WordPress

### 1. 创建服务配置文件

创建名为 `wordpress-service.yaml` 的文件：
yaml
apiVersion: v1
kind: Service
metadata:
  name: wordpress
  namespace: default
  annotations:
    kubernetes.io/elb.class: union
    kubernetes.io/elb.autocreate:         
        '{
            "type": "public",
            "bandwidth_name": "cce-wordpress",
            "bandwidth_chargemode": "bandwidth",
            "bandwidth_size": 5,
            "bandwidth_sharetype": "PER",
            "eip_type": "5_bgp"
        }'
spec:
  selector:
    app: wordpress
  externalTrafficPolicy: Cluster
  ports:
    - name: cce-service-0
      targetPort: 80
      nodePort: 0
      port: 8080
      protocol: TCP
  type: LoadBalancer

参数说明：
- `selector`：标签选择器，需与 WordPress 工作负载的 Labels 一致，用于匹配正确的工作负载。
- `targetPort`：容器端口，使用 WordPress 镜像请设置为 80。
- `port`：服务端口，可自定义，本示例为 8080。

### 2. 创建服务

执行以下命令：
bash
kubectl apply -f wordpress-service.yaml

## 访问 WordPress

服务创建成功后，可以通过 Service 分配的外部负载均衡器 IP 和端口从公网访问 WordPress 网站。在浏览器中输入 `http://<公网IP>:8080` 即可访问。

## 后续操作

如果不再需要，请及时清理资源以释放资源并避免额外扣费