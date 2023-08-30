### 01 Havenask-federation项目介绍

Havenask 是阿里巴巴集团自主研发的搜索引擎，也是阿里巴巴内部广泛使用的大规模分布式检索系统，为淘宝、天猫、菜鸟、高德、饿了么、全球化等全集团的搜索业务提供高性能、低成本、易用的搜索服务。同时，Havenask 具有灵活的定制和开发能力，支持算法快速迭代，帮助客户和开发者量身定做适合自身业务的智能搜索服务，助力业务增长。

基于Havenask，我们推出了分布式联邦集群解决方案——Havenask-federation。它在保留Havenask引擎强大功能的同时，还具备以下特点：

*   提升Havenask易用性：Havenask-federation继承了Elasticsearch简单上手，使用方便的优势，通过Havenask-federation来使用Havenask，可以降低Havenask的使用门槛，方便开发者更好的使用Havenask引擎。
    
*   兼容Elasticsearch生态：Havenask-federation可以支持绝大多数Elasticsearch API，方便使用Elasticsearch的SDK和相关工具访问Havenask-federation，实现快速迁移和扩展。
    

:::
**Havenask GitHub地址：**[https://github.com/alibaba/havenask](https://github.com/alibaba/havenask-federation)
:::
:::
**Havenask-federation GitHub地址：**[https://github.com/alibaba/havenask-federation](https://github.com/alibaba/havenask-federation)
:::

### 02 如何提交PR，为项目贡献代码

    源仓库：开源的原本代码仓库，例如alibaba/havenask_federation
    自己远程仓库：fork源仓库到自己github仓库的位置，Jixin10/havenask_federation
    本地仓库：git clone下来的位置，也是本地开发的位置

**Fork**

Fork可以创建一个原始项目的副本，Fork 源仓库 alibaba/havenask\_federation 到自己的 github 远程仓库，可以使得贡献者进行更灵活的实验和开发。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/pP2XjgJYzsaN8xKj/1ab8ddaeb33e45d39a75758d48ec1a730521.jpeg)

**SSH key**

在 Clone 项目到本地之前，需要将本地的SSH key上传到 githtub 上。

    # 生成ssh的key
    $ ssh-keygen
    
    # ssh的key会保存在家目录下的.ssh文件夹
    $ cd ～/.ssh
    
    # 打开id_rsa.pub，复制其中内容到github上settings中的SSH and GPG keys中
    $ vim id_rsa.pub

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/pP2XjgJYzsaN8xKj/b83adc6849da4ac7b30a9b7d313e3e290521.jpeg)

**Global Config**

需要特别注意的是，**user.email 必须设置为 github 绑定的主邮箱**，不然后续签署贡献者协议会失败，导致无法通过 PR 的 Check。

    # 下列查看当前git配置
    $ git config --global -l
    
    # 推荐将pull.rebase设置为true，可以将commit通过rebase方式置顶
    $ git config --global pull.base true 
    
    # 推荐将user.name设置为github用户名，user.email必须设置为github主邮箱
    $ git config --global user.name [your_name]
    $ git config --global user.email [your_email]

Clone

    # 将自己远程仓库的代码拉到本地
    $ git clone [your github repository SSH URL]
    
    # for example
    $ git clone git@github.com:Jixin10/havenask-federation.git

New Branch

    # 在本地的代码目录下创建新分支并切换到新分支
    $ git checkout -b [your new branch name]
    
    # for example
    $ git checkout -b feature/add_sleep

Add Remote

    # 查看远程仓库
    $ git remote -v
    
    # 将源仓库也添加到本地
    $ git remote add alibaba git@github.com:alibaba/havenask-federation.git
    
    # 如果开发过程中源仓库更新，将源仓库main分支的改动进行rebase
    $ git pull alibaba main

除了以上方法，也可登入 github 点击“Sync fork”，如果自己远程仓库的 main 分支（或者 master 分支，取决于自己 github 的设置）是 out-of-data 状态，则需要先“Update branch”，然后再将代码拉到本地进行开发。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/3M0OzXo7KWzQnzeE/img/caacf354-971c-403e-a6b1-214bc08fe472.png)

**Commit**

    # 在新分支上进行开发并且提交
    $ git commit -a -m "[comment about this commit]"
    
    # for example
    $ git commit -a -m "当searcher和qrs启动失败再次循环启动时，增加了sleep机制"

**Push**

    # 将新分支同步到自己的远程仓库
    $ git push origin [your new branch name]
    
    # for example
    $ git push origin feature/add_sleep

**PR Request**

打开 github，点入自己仓库，可发现多了一个 **Compare & pull request**，点击进入 PR 页面。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/pP2XjgJYzsaN8xKj/8e0b3b8497a74b65a57b17dd69843e6f0521.jpeg)

在 PR 页面中，确认好左边要合并的目标分支以及右边自己开发好的分支，并且将 PR 的标题和内容补充完整后点击 **Create pull request** 进行提交。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/pP2XjgJYzsaN8xKj/6ab25f67e7e44f5eb1f05f274f72abc50521.jpeg)

Check and Review

提交RP后会进行测试点的检查并签署贡献者协议 (Contributor License Agreement, **CLA**) ，之后等待 Committer 对你的代码进行 Review，如果Committer认可你的修改，就会将代码合并到分支，这样你就为项目做出了贡献！

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/pP2XjgJYzsaN8xKj/13df6ba25d37492e9af2448ab7c396d60521.png)