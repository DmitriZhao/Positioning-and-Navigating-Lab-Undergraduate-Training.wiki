## 开发指南-图形界面篇

有时候，我们需要在WSL环境下运行一些具有图形界面的程序，下面就来配置它

首先，在Windows下下载安装[VcXsrv](https://sourceforge.net/projects/vcxsrv/)

运行后看到如下界面:

![vcx-modes](Dev-Guide-GUI/01_mode.png)

我们先使用默认的模式。如果想体验完整的Linux桌面环境，可以选择其他模式。

在下面的设置选项中，需要将Native opengl取消勾选：
![vcx-opengl-selection](Dev-Guide-GUI/02_gl.png)

完成设置后打开WSL终端，在`~/.bashrc`或`~/.zshrc`的末尾添加

    export DISPLAY=:0

保存后source一下

    . ~/.bashrc     # for bash
    . ~/.zshrc      # for zsh

接下来进行测试，安装mesa-utils

    sudo apt update
    sudo apt-get install -y mesa-utils

接着尝试运行glxgears，看到转动的齿轮则成功

![glxgears](Dev-Guide-GUI/03_glxgears.png)

以此为基础，我们便可以调试SLAM算法了，如下图所示

![ORB-in-WSL](Dev-Guide-GUI/04_orb.png)
