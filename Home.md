# 项目介绍
[Havenask](https://github.com/alibaba/havenask) 是阿里巴巴集团自主研发的搜索引擎，也是阿里巴巴内部广泛使用的大规模分布式检索系统，为淘宝、天猫、菜鸟、高德、饿了么、全球化等全集团的搜索业务提供高性能、低成本、易用的搜索服务。同时，Havenask具有灵活的定制和开发能力，支持算法快速迭代，帮助客户和开发者量身定做适合自身业务的智能搜索服务，助力业务增长。

基于Havenask，我们推出了分布式联邦集群解决方案——Havenask-federation。它在保留Havenask引擎强大功能的同时，还具备以下特点：

* 提升Havenask易用性：Havenask-federation继承了Elasticsearch简单上手，使用方便的优势，通过Havenask-federation来使用Havenask，可以降低Havenask的使用门槛，方便开发者更好的使用Havenask引擎。

* 兼容Elasticsearch生态：Havenask-federation可以支持绝大多数Elasticsearch API，方便使用Elasticsearch的SDK和相关工具访问Havenask-federation，实现快速迁移和扩展。

# Havenask-federation架构

Havenask-federation承担三种角色：master、data、coordinate，其中data角色负责管理Havenask的Searcher进程，coordinate角色负责管理Havenask的Qrs进程，Havenask-federation单个进程可以同时承担master、data、coordinate角色。

## 分布式架构

![image](https://github.com/alibaba/havenask-federation/assets/5070449/b697cb66-79ec-4746-85fe-fcba77ce1449)

## 单机架构

![image](https://github.com/alibaba/havenask-federation/assets/5070449/3e0f9062-924a-437c-9f9d-8a785234179c)

# Havenask-federation资料
* [快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)
* [使用Elasticsearch SDK访问Havenask](https://github.com/alibaba/havenask-federation/wiki/%E4%BD%BF%E7%94%A8Elasticsearch%C2%A0SDK%E8%AE%BF%E9%97%AEHavenask)
* [Fed对elasticsearch API的兼容](https://github.com/alibaba/havenask-federation/wiki/Fed%E5%AF%B9elasticsearch-API%E7%9A%84%E5%85%BC%E5%AE%B9)
* [Havenask sql API介绍](https://github.com/alibaba/havenask-federation/wiki/havenask-sql-API%E4%BB%8B%E7%BB%8D)
* [Havenask索引支持的Mapping字段类型](https://github.com/alibaba/havenask-federation/wiki/Havenask%E7%B4%A2%E5%BC%95%E6%94%AF%E6%8C%81%E7%9A%84Mapping%E5%AD%97%E6%AE%B5%E7%B1%BB%E5%9E%8B)
* [Fed对havenask向量索引的支持](https://github.com/alibaba/havenask-federation/wiki/Fed%E5%AF%B9havenask%E5%90%91%E9%87%8F%E7%B4%A2%E5%BC%95%E7%9A%84%E6%94%AF%E6%8C%81)
