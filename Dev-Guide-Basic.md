## 开发指南-Linux入门篇

1. 检查系统版本，在终端中运行`lsb_release -a`，效果如图所示：

    ![lsb_release](Dev-Guide-WSL/05_lsb.png)

2. 根据系统版本寻找国内镜像源，以[清华源](https://mirror.tuna.tsinghua.edu.cn/help/ubuntu)为例：
    执行以下命令，将旧的软件源配置文件进行备份：

    sudo mv /etc/apt/sources.list /etc/apt/sources.list.bak

    创建新的配置文件：

    sudo nano /etc/apt/sources.list

    将找到的源列表（如下图）粘贴到终端中。值得注意的是，终端中复制、粘贴的快捷键分别为`Ctrl + Shift + C`与`Ctrl + Shift + V`。

    ![tuna mirror](Dev-Guide-Basic/01_tuna.png)

    接着按`Ctrl + X`退出，按`Y`、`Enter`确认保存。

3. 测试！在终端中运行

    sudo apt update

    来升级软件列表；运行

    sudo apt upgrade -y

    来升级Linux系统中的软件包。

    当使用国内源时，速度应该比较理想：
    ![apt](Dev-Guide-Basic/02_apt.png)

## 补充

### 配置pip源

    mkdir -p $HOME/.config/pip/

        cat << EOF > $HOME/.config/pip/pip.conf
        [global]
        index-url=http://mirrors.aliyun.com/pypi/simple/
        [install]
        trusted-host=mirrors.aliyun.com
        EOF

### 配置conda源

参考[tuna anaconda](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/) 

### 配置npm源

首先参考[tuna nodesource](https://mirrors.tuna.tsinghua.edu.cn/help/nodesource/)来安装

    npm config set registry https://registry.npm.taobao.org

可以安装cnpm与cyarn：

    sudo npm install -g cnpm cyarn
