## 个性化 (可选)

### 从bash切换到zsh

zsh相比默认的bash，能够更方便地安装各种插件，显示各种状态信息，实现代码高亮、自动补全等辅助功能，提高命令行使用效率。

首先安装zsh：

    sudo apt update
    sudo apt install -y zsh

接着安装oh-my-zsh与插件, 参考[代理配置篇](https://github.com/DmitriZhao/Accessibility-via-CV-DL-Robotics/wiki/Dev-Guide-Proxy)使用proxychains：

    cd /tmp    
    
    proxychains wget  https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O zsh-install.sh
    
    proxychains sh zsh-install.sh

    proxychains git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:=~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

    proxychains git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:=~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

    proxychains git clone https://github.com/zsh-users/zsh-completions ${ZSH_CUSTOM:=~/.oh-my-zsh/custom}/plugins/zsh-completions

备份旧的zshrc

    mv ~/.zshrc ~/.zshrc.bak

创建新的zshrc

    cat << EOF > ~/.zshrc
    export ZSH="$HOME/.oh-my-zsh"
    ZSH_THEME="ys"
    plugins=(git
        bgnotify
        zsh-completions
        zsh-autosuggestions
        zsh-syntax-highlighting
        )
    source \$ZSH/oh-my-zsh.sh
    EOF

将zsh设为默认shell (重新登录后生效):

    chsh -s $(which zsh)

如果当前在bash下，运行zsh

    zsh

如果已经在zsh下

    source ~/.zshrc

来使配置文件生效。上述命令也可以简写为

    . ~/.zshrc

试试运行screenfetch

    sudo apt install -y screenfetch
    screenfetch

![screenfetch](Dev-Guide-Customization/01_screenfetch.png)

### 安装QQ，微信

(对于裸机安装的Ubuntu)[教程](https://zhuanlan.zhihu.com/p/144286142)
