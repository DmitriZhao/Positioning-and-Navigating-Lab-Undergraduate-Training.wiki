## 开发指南-构建篇

下面简单介绍一下常见的C/C++软件和库的构建、安装方法

### Makefile (Autotools)

下图是一个基于Makefile的开源库。判断依据一般是通过里面的Makefile文件和configure文件。
![Makefile](Dev-Guide-Build/01_make.png)

构建步骤一般都是:

    ./configure     # 这一步主要是根据编译的环境生成对应的Makefile
    make -j         # 这一步就是读取Makefile进行编译。 -j表示使用所有线程，加快速度
    sudo make install   # (可选) 这一步通常是将库安装到系统中

### CMake

CMake是个更方便的跨平台构建工具，已经逐渐成为主流。下图是ORB_SLAM2的目录结构，可以看到其中的CMakeLists.txt:
![CMake](Dev-Guide-Build/02_cmake.png)

CMake项目的构建步骤一般是:

    mkdir build && cd build
    cmake ..
    make -j
    sudo make install   # (可选) 这一步通常是将库安装到系统中

### 练习

大家可以尝试编译并运行ORB-SLAM2了：

    proxychains git clone https://github.com/raulmur/ORB_SLAM2

在编译之前，在`System.h`中添加`#include <unistd.h>`（[参考](https://github.com/raulmur/ORB_SLAM2/issues/337)）

在ORB-SLAM2的依赖中，OpenCV和Eigen已经在Ubuntu的软件库中了，可以直接安装

    sudo apt install libopencv-dev libeigen3-dev

唯一需要自己编译的就是[Pangolin](https://github.com/stevenlovegrove/Pangolin)。

这里将ORB-SLAM2的构建留给大家作为练习，请大家尝试根据它的README来编译安装。

这里提供KITTI Odometry Seq 10数据集分流：
链接: https://pan.baidu.com/s/1157-5ang2JPDulJ0LHum5g 提取码: 5knk