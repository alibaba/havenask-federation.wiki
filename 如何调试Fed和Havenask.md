在docker运行的fed如果需要远程调试，可按照如下步骤进行：

# 调试fed

1、fed开启debug模式启动

在fed的config目录，修改jvm.options文件，去掉这行注释

    # for debug
    # -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=0.0.0.0:5005

然后重新启动fed。

2、使用IntelliJ IDEA的Remote JVM Debug功能

点击Run->Edit Configurations

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Mp7ldGeaL9z8OBQN/img/574b2acf-4892-4053-aca6-b98c6964c268.png)

选择Remote JVM Debug：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Mp7ldGeaL9z8OBQN/img/b7e1adf5-c658-4abe-bf79-a7dca61f3da1.png)

在Host选择远程fed启动的ip，然后点Ok

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Mp7ldGeaL9z8OBQN/img/025b3934-4fdd-4651-8739-d7ff16dd7203.png)

然后点击Debug图标，或者在Run下拉菜单点击Debug 'debug\_fed'即可开始调试。

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/Mp7ldGeaL9z8OBQN/img/feb98cdc-0c4a-44e0-82b2-6df478c3799f.png)

更多IntelliJ IDEA调试的功能可以参看IDEA的相关文档。

# 调试Havenask

1.  **创建容器**
    

如何创建容器详见havenask项目，地址[https://github.com/alibaba/havenask/wiki/快速开始-1.0.0-beta](https://github.com/alibaba/havenask/wiki/快速开始-1.0.0-beta)，这里需要注意的是需要选择dev镜像进行开发

2.  **安装插件**
    

要使用vsdoe在远程服务器上的dev镜像并进入容器中调试havenask，必须的插件有：SSH Remote、Docker、Dev Container以及C++ Extension Pack。

**其中需要注意四个插件的安装位置，SSH Remote安装在****本地机****上，Docker和Dev Container安装在****远端服务器****中，C++ Extension Pack安装在****容器****中。**

**安装时可留意安装插件时的提示信息：**

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/4cdbc1a5cd984fd1b6dcc289941a7e7f0521.png)

**插件1: SSH Remote**

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/6b79e16782da4fd3b9678d979b48f8300521.png)

此插件![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/5c6927f2441546a9895796326a40abfb0521.png)安装在**本地机**上，用于远程连接开发机进行远程开发，安装后即可连接到服务器。

**插件2、3: Docker以及Dev Container**

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/ee6e55e1f84b4dcfa70da7a8210f9da90521.png)

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/f2ecc79517d64571bf7b75ea26a9761d0521.png)

此插件在连接远程开发机后在**远程开发机上**安装，目的是管理容器以及进入容器，成功安装后，vscode左侧栏会新增一个![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/46beecba070d40c3837211d11f4732a90521.png)，点进去可以看到目前远程开发机上拥有的镜像以及正在运行的容器，右击想要进入的容器，点击"Attach in New Window"即可在新窗口中进入容器。

**插件4: C++ Extension Pack**

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/edda3be6a1c7496a8c880cff6266d72b0521.png)

此插件安装在容器中，是一款通用的C++开发插件，在**容器中**安装此插件后才能使用vscode的debug功能

如果在安装 C++ Extension Pack 后无法"go to definition"跳转到定义，需要进行如下操作：

打开settings，在搜索栏中搜索"intelli Sense Engine"，默认为"disable"，这里需要选择为"default"

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/a0e77d2765cd499b8b8c428fd1bbb8530521.png)

3.  **进入容器**
    

点击左侧Remote Explorer栏目，之后点击New Remote通过SSH连接到远程开发机

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/02295fb5464847ad9eaae7e7da2d19c80521.png)

进入开发机之后点击左侧Docker栏目，选择一个已经启动的容器，右击选择"Attach Visual Studio Code"，即可进入容器开发的vscode开发页面

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/e5c1536696104f23aa36ff28d3cf3e450521.png)

4.  **开始调试**
    

首先在容器中找到havenask工作目录（如果没有需要git clone下来）并使用vscode打开文件夹，在vscode中指定文件夹进行开发操作如下：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/afe885883f334ead9e2b9431cd6992dd0521.png)

编译只需要在终端运行havenask工程目录下的./build.sh即可，终端打开方法如下：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/dc70cc04c55d4f4ca1b974369b31cb810521.png)

编译时，需要带入调试信息，因此须修改build.sh第10行的bazel build命令，在--config=havenask后加入" -c opt --copt -g --strip=never "

    #!/bin/bash
    #set -x
    set -e
    
    DIR="$(dirname "${BASH_SOURCE[0]}")"
    DIR="$(realpath "${DIR}")"
    cd ${DIR}
    
    # build
    bazel build //package/havenask:havenask_package_tar --config=havenask -c opt --copt -g --strip=never 2>&1 | tee build.log
    
    # install
    INSTALL_DIR=ha3_install
    rm -rf ${INSTALL_DIR}
    mkdir ${INSTALL_DIR}
    tar xvf bazel-bin/package/havenask/havenask_package_tar.tar -C ${INSTALL_DIR}
    
    
    echo "build & install finished: [${DIR}/${INSTALL_DIR}]"

另外需要注意第13行的安装目录，默认是当前文件夹的ha3\_install目录，如果按默认设置后，需要注意使用github的示例命令运行时需要更改参数

    cd ~/havenask/example/
    
    python build_demo_data.py /ha3_install
    // 需要调整为ha3_install的安装位置，如：
    python build_demo_data.py ../ha3_install
    
    python start_demo_searcher.py /ha3_install
    python start_demo_searcher.py ../ha3_install

关于调试方式，可以使用gdb，或者vscode的debugger，如果需要使用vscode的debugger，需要自己配置launch.json，操作如下：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/4611a98cf2fa4718af4c72732e40159f0521.png)

debug的配置文件launch.json（attach模式）

    {
        "version": "0.2.0",
        "configurations": [
            {
              "name": "example",
              "type": "cppdbg",
              // 这里选择attach模式，而不是launch模式，在程序运行后attach调试
              "request": "attach",
              // program中输入需要调试的程序，bazel会在编译后将生成的sap_server_d放入其bazel-bin目录下
              "program": "${workspaceFolder}/bazel-bin/package/havenask/bin/sap_server_d",
              // 这里不输入固定的进程ID，而是在debug时会弹出一个进程目录方便选择
              "processId":"${command:pickProcess}",
              "MIMode": "gdb",
              "internalConsoleOptions":"openOnSessionStart",
              "setupCommands": [
                    {
                        "description": "Enable pretty-printing for gdb",
                        "text": "-enable-pretty-printing",
                        "ignoreFailures": true
                    }
                ],
              // bazel会在编译时把编译用到的文件copy一份到bazel-folderName中，这里的folerName是havenask，故会放入bazel-havenask文件夹中
              "sourceFileMap": {
                    "/proc/self/cwd": "${workspaceFolder}/bazel-havenask"
              }
            }
          
        ]
    }

之后即可在程序运行时，打好断点后attch进行debug：

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/a/6n3xP83kGfGn05JD/87050cf6870a4d3eb4e51be11c8064380521.png)