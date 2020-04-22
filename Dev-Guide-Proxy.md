<<<<<<< HEAD
# 开发指南-代理篇

在[入门篇](https://github.com/DmitriZhao/Accessibility-via-CV-DL-Robotics/wiki/Dev-Guide-Basic)中，我们配置了Ubuntu的国内软件源。以清华源为例，还有很多软件的软件源有国内镜像，如pypi、anaconda、docker-ce、ROS等。不过，开源社区中更多的资源并没有镜像；同时，还有一些存储在AWS、Azure、GCP等云上的静态数据，直接访问是非常缓慢的，这时候就要借助代理服务器。

假设读者已经拥有一个v2ray节点，并安装好了Qv2ray客户端。我们查看当前的socks5与http代理端口：
![qv2ray](Dev-Guide-Proxy/01_qv2ray.png)

接着，我们安装proxychains

        sudo apt install -y proxychains

编辑`~/.proxychains/proxychains.conf`，加上

        socks5 127.0.0.1 10808

这里的`10808`即为刚才查看到的socks5端口。

建议为proxychains设置快捷命令，方便使用。bash用户编辑`~/.bashrc`，zsh用户编辑`~/.zshrc`，在文件末尾加上：

        alias pc='proxychains '

进行测试！首先查看当前IP

![ipip](Dev-Guide-Proxy/02_proxychains.png)

如图则说明配置成功。接着测试链接速度：

![git](Dev-Guide-Proxy/03_git.png)

访问github的速度有了显著提升。

值得注意的是，对于一些不使用libc的程序，proxychains无法进行代理。此时可以尝试向其传入环境变量来配置代理：

为了方便起见，在`~/.bashrc`或`~/.zshrc`加入如下语句：

        alias SOCKS5='all_proxy=socks5://127.0.0.1:10808 ALL_PROXY=socks5://127.0.0.1:10808'
        alias PROXY='http_proxy=http://127.0.0.1:10809 HTTP_PROXY=http://127.0.0.1:10809 \
                    https_proxy=http://127.0.0.1:10809 HTTPS_PROXY=http://127.0.0.1:10809'

其中，`10808`为socks5代理端口，`10809`为http代理端口，需要根据实际情况修改。
source后测试：

=======
# 开发指南-代理篇

在[入门篇](https://github.com/DmitriZhao/Accessibility-via-CV-DL-Robotics/wiki/Dev-Guide-Basic)中，我们配置了Ubuntu的国内软件源。以清华源为例，还有很多软件的软件源有国内镜像，如pypi、anaconda、docker-ce、ROS等。不过，开源社区中更多的资源并没有镜像；同时，还有一些存储在AWS、Azure、GCP等云上的静态数据，直接访问是非常缓慢的，这时候就要借助代理服务器。

假设读者已经拥有一个v2ray节点，并安装好了客户端。这里以Qv2ray为例，我们查看当前的socks5与http代理端口：
![qv2ray](Dev-Guide-Proxy/01_qv2ray.png)

可以看到，这里分别是`10808`与`10809`。

接着，我们安装proxychains

        sudo apt install -y proxychains

编辑`~/.proxychains/proxychains.conf`，加上

        socks5 127.0.0.1 10808

这里的`10808`即为刚才查看到的socks5端口。

建议为proxychains设置快捷命令，方便使用。bash用户编辑`~/.bashrc`，zsh用户编辑`~/.zshrc`，在文件末尾加上：

        alias pc='proxychains '

此后，在运行需要代理的命令时，只要在前面加上`pc `就好了。

进行测试！首先查看当前IP

![ipip](Dev-Guide-Proxy/02_proxychains.png)

如图则说明配置成功。接着测试链接速度：

![git](Dev-Guide-Proxy/03_git.png)

访问github的速度有了显著提升。

值得注意的是，对于一些不使用libc的程序，proxychains无法进行代理。此时可以尝试向其传入环境变量来配置代理：

为了方便起见，在`~/.bashrc`或`~/.zshrc`加入如下语句：

        alias SOCKS5='all_proxy=socks5://127.0.0.1:10808 ALL_PROXY=socks5://127.0.0.1:10808'
        alias PROXY='http_proxy=http://127.0.0.1:10809 HTTP_PROXY=http://127.0.0.1:10809 \
                    https_proxy=http://127.0.0.1:10809 HTTPS_PROXY=http://127.0.0.1:10809'

其中，`10808`为socks5代理端口，`10809`为http代理端口，需要根据实际情况修改。
source后测试：

>>>>>>> bb6bf441bfe86cc91fb22c19326be94db5e3882e
![proxy-by-env](Dev-Guide-Proxy/04_env.png)