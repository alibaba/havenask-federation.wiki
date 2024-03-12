目前havenask-federation（简称fed）的1.0.0版本支持了完整的分布式功能。<br>
本文档介绍简单使用fed分布式功能的流程。<br>
在阅读本文档前，建议先阅读我们的[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)，对fed的使用有一个基本的了解。<br>
fed的快速开始中介绍了单机版的使用方式，本文介绍fed的分布式使用方式。<br>
## 单节点使用分布式功能
本章节介绍单节点（单机器）模拟多节点来使用fed分布式功能，<br>
在单节点上使用分布式功能，我们需要创建多个容器来模拟多节点并进行一些配置。<br>
本章节创建三个容器来模拟多节点的情况，其中一个为 ingest node（qrs），两个为 data node（searcher）。<br>
### 启动容器
启动容器的详细流程见快速开始的启动容器章节，我们使用下面的命令创建三个容器（node0， node1， node2）<br>
```
#在havenask-federation/elastic-fed/script目录下执行
sh create_container.sh <CONTAINER_NAME> <IMAGE_NAME>

#示例命令：
sh create_container.sh node0 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
sh create_container.sh node1 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
sh create_container.sh node2 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
```
### 启动fed
由于要在三个容器中进行操作，我们需要多个终端来进入不同的容器进行操作。
#### 启动node0的fed
首先对node0进行操作，本次示例中，node0的角色是master以及ingest，<br>
1. 进入容器node0<br>
`./node0/sshme`

2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：<br>
    ```
    cluster.name: "docker-cluster"
    node.name: "node0"
    node.roles: ["master", "ingest"]
    network.host: 0.0.0.0
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`:定义当前节点名为node0，<br>
    `node.roles`:定义了当前节点的roles为master以及ingest，<br>
    修改完毕后，保存并退出该配置文件。

3. 启动fed进程<br>
`./bin/havenask`

4. 如果想要以dashboards的方式可视化操作fed，分布式同样支持:<br>
启动方式：<br>
新开一个终端，执行:<br>
`./node0/sshme`<br>
进入容器后执行:<br>
`./dashboards/bin/havenask-dashboards`<br>
之后便可以在浏览器中通过dev_tools访问fed:<br>
`http://127.0.0.1:5601/app/dev_tools#/console` <br>

#### 启动node1的fed
新开一个终端，进入容器node1，本次示例中，node1的角色是data<br>
1. 进入容器node1<br>
`./node1/sshme`

2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：<br>
    ```
    cluster.name: "docker-cluster"
    node.name: "node1"
    node.roles: ["data"]
    network.host: 0.0.0.0
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`:定义当前节点名为node1，<br>
    `node.roles`:定义了当前节点的roles为data，<br>
    修改完毕后，保存并退出该配置文件。

3. 启动fed进程<br>
`./bin/havenask`

#### 启动node2的fed
新开一个终端，进入容器node2，本次示例中，node2的角色是data<br>
1. 进入容器node2<br>
`./node2/sshme`

2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：<br>
    ```
    cluster.name: "docker-cluster"
    node.name: "node2"
    node.roles: ["data"]
    network.host: 0.0.0.0
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    node.attr.havenask.searcher.http.port: 39201
    node.attr.havenask.searcher.tcp.port: 39301
    node.attr.havenask.searcher.grpc.port: 39401
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`:定义当前节点名为node2，<br>
    `node.roles`:定义了当前节点的roles为data，<br>

    searcher默认会绑定39200、39300与39400三个端口作为它的http、tcp以及grpc端口，由于我们是在单节点上模拟多节点的情况，所以node1已经绑定了这三个端口，我们需要配置node2绑定不同的端口来保证searcher可用，在这里，我们配置了39201、39301以及39401作为node2 searcher的新端口。<br>

    修改完毕后，保存并退出该配置文件。

3. 启动fed进程<br>
`./bin/havenask`

### 访问fed
之后的流程同[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)，本文略。

## 多节点使用分布式功能
本章节介绍通过多节点来使用fed分布式功能，<br>
本章节使用三个节点（下面称为node0， node1， node2）来建立fed集群，其中一个为 ingest node（qrs），两个为 data node（searcher）。<br>
### node0的配置与启动
#### 创建容器
```
#在havenask-federation/elastic-fed/script目录下执行
sh create_container.sh <CONTAINER_NAME> <IMAGE_NAME>

#示例命令：
sh create_container.sh node0 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
```
#### 进入容器
首先对node0进行操作，本次示例中，node0的角色是master以及ingest<br>
1. 进入容器node0<br>
`./node0/sshme`<br>
2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：<br>
    ```
    cluster.name: "docker-cluster"
    node.name: "node0"
    node.roles: ["master", "ingest"]
    network.host: 0.0.0.0
    discovery.seed_hosts: [<host0>, <host1>, <host2>]
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`：定义当前节点名为node0，<br>
    `node.roles`：定义了当前节点的roles为master以及ingest，<br>

    `discovery.seed_hosts: [<host0>, <host1>, <host2>]`：<br>
    发现初始主机节点的地址列表，用于集群自动发现<br>
    需要将&lt;host0&gt;, &lt;host1&gt;, &lt;host2&gt;替换成三个节点的IP地址或域名。<br>

    修改完毕后，保存并退出该配置文件。<br>
3. 启动fed进程<br>
`./bin/havenask`<br>
4. 如果想要以dashboards的方式可视化操作fed，分布式同样支持<br>
启动方式：<br>
新开一个终端，执行:<br>
`./node0/sshme`<br>
进入容器后执行:<br>
`./dashboards/bin/havenask-dashboards`<br>
之后便可以在浏览器中通过dev_tools访问fed<br>
`http://127.0.0.1:5601/app/dev_tools#/console`<br>

### node1的配置与启动
#### 创建容器
```
#在havenask-federation/elastic-fed/script目录下执行
sh create_container.sh <CONTAINER_NAME> <IMAGE_NAME>

#示例命令：
sh create_container.sh node1 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
```
#### 进入容器
本次示例中，node1的角色是data<br>
1. 进入容器node1<br>
`./node1/sshme`<br>
2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：<br>
    ```
    cluster.name: "docker-cluster"
    node.name: "node1"
    node.roles: ["data"]
    network.host: 0.0.0.0
    discovery.seed_hosts: [<host0>, <host1>, <host2>]
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`：定义当前节点名为node1，<br>
    `node.roles`：定义了当前节点的roles为data，<br>

    `discovery.seed_hosts: [<host0>, <host1>, <host2>]`：<br>
    发现初始主机节点的地址列表，用于集群自动发现<br>
    需要将&lt;host0&gt;, &lt;host1&gt;, &lt;host2&gt;替换成三个节点的IP地址或域名。<br>

    修改完毕后，保存并退出该配置文件。<br>
3. 启动fed进程<br>
`./bin/havenask`<br>

### node2的配置与启动
#### 创建容器
```
#在havenask-federation/elastic-fed/script目录下执行
sh create_container.sh <CONTAINER_NAME> <IMAGE_NAME>

#示例命令：
sh create_container.sh node2 registry.cn-hangzhou.aliyuncs.com/havenask/fed:1.0.0.beta1
```
#### 进入容器
本次示例中，node2的角色是data<br>
1. 进入容器node2<br>
`./node2/sshme`<br>
2. 修改fed的参数配置：<br>
`vim config/havenask.yml`<br>
将havenask.yml修改为以下内容：
    ```
    cluster.name: "docker-cluster"
    node.name: "node2"
    node.roles: ["data"]
    network.host: 0.0.0.0
    discovery.seed_hosts: [<host0>, <host1>, <host2>]
    havenask.engine.enabled: true
    node.store.allow_mmap: false
    cluster.initial_master_nodes: ["node0"]
    http.max_initial_line_length: 100mb
    bootstrap.system_call_filter: false
    ```
    `node.name`：定义当前节点名为node2，<br>
    `node.roles`：定义了当前节点的roles为data，<br>

    `discovery.seed_hosts: [<host0>, <host1>, <host2>]`：<br>
    发现初始主机节点的地址列表，用于集群自动发现<br>
    需要将&lt;host0&gt;, &lt;host1&gt;, &lt;host2&gt;替换成三个节点的IP地址或域名。<br>

    修改完毕后，保存并退出该配置文件。<br>
3. 启动fed进程<br>
`./bin/havenask`<br>

### 访问fed
之后的流程同[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)，本文略。

## 更多的分布式使用方式
可以参考Elasticsearch的部署方式部署Havenask-federation。