# 开发指南-入门篇

## 启用WSL

1. 按`Win + R`打开“运行”窗口，输入OptionalFeatures回车

2. 确认勾选“适用于Linux的Windows子系统”，根据提示重启系统。
    ![启用WSL](Dev-Guide-Basic/00_enable.png)

3. 在微软应用商店安装Ubuntu。
    ![安装Ubuntu](Dev-Guide-Basic/01_store.png)

4. 安装完成后，可以在开始菜单中看到Ubuntu快捷方式。
    ![开始菜单](Dev-Guide-Basic/02_start_menu.png)

## WSL入门

1. 可以安装Windows Terminal作为终端
    ![安装Windows Terminal](Dev-Guide-Basic/03_terminal.png)

2. 运行Visual Studio Code， 安装Remote-WSL插件，尝试连接到WSL来测试安装是否成功
    ![安装VSCode插件](Dev-Guide-Basic/04_code.png)

3. 在终端中尝试用code来打开文件和文件夹
    ![使用code](Dev-Guide-Basic/04_code_2.png)

4. 检查系统版本，在终端中运行`lsb_release -a`
    ![lsb_release](Dev-Guide-Basic/05_lsb.png)

5. 根据系统版本寻找国内镜像源，以[清华源](https://mirror.tuna.tsinghua.edu.cn/help/ubuntu)为例：
    执行以下命令，将旧的软件源配置文件进行备份：

    sudo mv /etc/apt/sources.list /etc/apt/sources.list.bak

    创建新的配置文件：

    sudo nano /etc/apt/sources.list

    将找到的源列表（如下图）粘贴到终端中。值得注意的是，终端中复制、粘贴的快捷键分别为`Ctrl + Shift + C`与`Ctrl + Shift + V`。

    ![tuna mirror](Dev-Guide-Basic/06_tuna.png)

    接着按`Ctrl + X`退出，按`Y`、`Enter`确认保存。

6. 测试！在终端中运行

    sudo apt update

    来升级软件列表；运行

    sudo apt upgrade -y

    来升级Linux系统中的软件包。

    当使用国内源时，速度应该比较理想：
    ![apt](Dev-Guide-Basic/07_apt.png)
