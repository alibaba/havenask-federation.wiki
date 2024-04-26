在havenask开发中，如果fed本身的调试，需要频繁编译fed代码，那么每次都重新编译一个新的docker镜像话，效率会比较低。

以下介绍一种修改了fed代码后，能快速拉起fed的开发模式，并且支持运行internalClusterTest进行测试。
## 使用方式

*   克隆仓库：
    
```
    git clone https://github.com/alibaba/havenask-federation.git
    cd havenask-federation
```

*   编译fed镜像：下面这个命令会编译生成一个名为`havenask-fed:test`的镜像
    
```
    cd elastic-fed
    ./gradlew buildDockerImage -p distribution/docker
```

*   执行创建容器的命令：
    
```
    cd script
    ./create_container.sh <CONTAINER_NAME> <IMAGE_NAME>
    
    #示例命令：
    ./create_container.sh test havenask-fed:test
```

*   容器启动后，执行进入容器命令：
    
```
    ./<CONTAINER_NAME>/sshme
    
    #示例命令：
    ./test/sshme
```

*   进入容器后，需要在容器中编译fed代码，首先需要进行一些环境配置。  
    在容器中，运行命令如下：
    
```
    # 进入elastic-fed目录
    cd /home/havenask/havenask-federation/elastic-fed/ 
    # 运行dev.sh脚本，配置环境变量
    source script/dev.sh
```

### 编译并运行fed

镜像中的`/home/havenask/havenask-federation`目录与本地的havenask-federation目录是映射关系，所以在本地修改的代码，可以直接在镜像中编译。
```
    # 当前路径为/home/havenask/havenask-federation/elastic-fed/
    # 本地编译并运行fed
    ./gradlew run
    
    # 如果要以debug模式运行fed，命令如下：
    ./gradlew run --debug-jvm
```

### 运行internalClusterTest：

fed的镜像中有havenask的runtime环境，因此可以在这个环境下进行internalClusterTest的测试， 如果需要测试internalClusterTest，需要配置参数`-Dtests.internal.enable=true`；
```
    # 当前路径为/home/havenask/havenask-federation/elastic-fed/
    # 运行所有的internalClusterTest测试
    ./gradlew :modules:havenask-engine:internalClusterTest -Dtests.output=true -Dtests.internal.enable=true
    
    # 测试指定的测试集，则加上--tests参数
    ./gradlew :modules:havenask-engine:internalClusterTest --tests ${指定的测试集} -Dtests.output=true -Dtests.internal.enable=true
    # e.g. 测试SearchIT的所有内容
    ./gradlew :modules:havenask-engine:internalClusterTest --tests SearchIT -Dtests.output=true -Dtests.internal.enable=true
    
    # 测试指定的测试方法
    ./gradlew :modules:havenask-engine:internalClusterTest --tests ${测试集}.${测试方法} -Dtests.output=true -Dtests.internal.enable=true
    # e.g. 测试SearchIT的testSearch方法
    ./gradlew :modules:havenask-engine:internalClusterTest --tests SearchIT.testSearch -Dtests.output=true -Dtests.internal.enable=true
```
远程调试：  

也可以通过这种方式来进行internalClusterTest的远程调试, 如果需要进行远程调试，则需要额外添加参数`-Dtest.debug=true -Dtests.jvm.argline="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=0.0.0.0:5005"`, 这样就可以参考文章[如何调试Fed和Havenask](https://github.com/alibaba/havenask-federation/wiki/%E5%A6%82%E4%BD%95%E8%B0%83%E8%AF%95Fed%E5%92%8CHavenask)介绍的attach方式进行远程debug。
    
完整的命令如下，这里以运行SearchIT的testSearch为例子：
    
```
    #remote attach test, 设置0.0.0.0:5005端口并且挂起等待远程attach后再运行程序
    ./gradlew :modules:havenask-engine:internalClusterTest --tests SearchIT.testSearch -Dtests.output=true -Dtests.internal.enable=true -Dtest.debug=true -Dtests.jvm.argline="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=0.0.0.0:5005"
```