## 开发指南-创建自己的CMake-OpenCV项目

假设读者已经配置好了[WSL+VcXSrv](https://github.com/DmitriZhao/Accessibility-via-CV-DL-Robotics/wiki/Dev-Guide-GUI)或Ubuntu环境。

安装需要的包：

    sudo apt update
    sudo apt install -y cmake g++ libopencv-dev

在VS Code中安装C++、CMake、CMake Tools插件

![plugin](Dev-Guide-CreateProject/01-plugin.png)

创建项目文件夹和CMakeLists.txt，并用VS Code打开：

    mkdir cmake-opencv-demo
    cd cmake-opencv-demo
    touch CMakeLists.txt
    code ./

根据提示，选择最新的GCC编译器

![gcc](Dev-Guide-CreateProject/02-kit.png)

参考[OpenCV官方文档](https://docs.opencv.org/master/db/df5/tutorial_linux_gcc_cmake.html), 主程序代码和CMake脚本分别写入DisplayImage.cpp和CMakeLists.txt
![code](Dev-Guide-CreateProject/03-code.png)

在终端中新建build文件夹，并配置、编译项目（这样编译出来的临时文件和程序都会在build文件夹中，比较整洁）：

    mkdir build && cd build
    cmake ..
    make -j

程序就编译完成了。

这一步也可以在VS Code界面中分别点击Configure、Build完成：
![build](Dev-Guide-CreateProject/04-build.png)

接下来进行测试，首先把测试图片下载下来，接着运行程序（先确认路径是否在build文件夹下）：

    sudo apt install -y wget
    wget https://docs.opencv.org/master/GCC_CMake_Example_Tutorial.jpg -O lena.jpg
    ./DisplayImage lena.jpg

不出意外的话，图片就正常显示出来了。
![result](Dev-Guide-CreateProject/05-result.png)
