# 环境要求

*   确保机器内存不少于8G，cpu不少于2核，磁盘大小大于20G。
    
*   使用前确保设备已经安装和启动Docker服务，Docker版本不低于17.05.0。
    
*   jdk11
    

# 开发

fed使用IntelliJ IDEA开发的话，直接打开为gradle项目即可。如果本地无法运行fed的话，可以在linux服务器上进行开发，使用jetbrains的remote development功能： [https://www.jetbrains.com/remote-development/](https://www.jetbrains.com/remote-development/) 

# 编译

fed使用gradle进行编译。fed直接集成了gradlew，会自动下载对应的gradle版本。

编译fed镜像的命令：

    ./gradlew buildDockerImage -p distribution/docker

编译完成会，会生成一个名为“havenask-fed:test”的镜像。

# 运行

启动镜像和相关使用可参见：[快速开始](https://github.com/alibaba/havenask-federation/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)

    # 以下命令的<IMAGE_NAME>替换成havenask-fed:test即可
    ./create_container.sh <CONTAINER_NAME> <IMAGE_NAME>

# 测试

要运行fed完整的测试用例，使用如下命令：

    ./gradlew checkPart1

该命令运行时间较长，以下是fed运行集成测试的方式：

    ./gradlew javaRestTest -p modules/havenask-engine -Dtests.rest.cluster="xxx:9200"

该测试用例会使用一个远程集群，运行fed的集成测试用例。集成测试的相关用例在：elastic-fed/modules/havenask-engine/src/javaRestTest目录下

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/eYVOLPej0vbGOpz2/img/9a6c4993-7153-45f5-8c41-caa41c763dee.png)

对于使用远程集群运行测试用例，fed提供了一种方便的开发模式

fed提供了dev镜像，可以在镜像中进行fed开发，甚至可以在镜像中进行havenask的开发。具体可参见：[《使用dev镜像进行fed和havenask的开发》](https://github.com/alibaba/havenask-federation/discussions/170)

# 调试

参见：[《调试fed和havenask》](https://github.com/alibaba/havenask-federation/discussions/169)