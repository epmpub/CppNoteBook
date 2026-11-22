# [Win7、Win10下模拟IPX协议的神器IPXWrapper](https://bugxia.com/1799.html)

[Linux](https://bugxia.com/category/stuff/linux), [N2N](https://bugxia.com/category/n2n_net), [折腾](https://bugxia.com/category/stuff) 2020/04/04  [3](https://bugxia.com/1799.html#comments)  

------

很多老旧游戏由于只支持IPX协议联机，不支持现代的TCP\UDP协议，所以在Win7、Win10新系统下不支持联机，比如红警2、星际争霸1.08以下、暗黑1等等

于是就有了新系统下的IPX协议模拟器，今天介绍的是这款 —— **IPXWrapper**

## 下载

根据其 [官网](http://www.solemnwarning.net/ipxwrapper/) 描述，原理是通过UDP包来模拟IPX，以到达老旧游戏支持IPX的效果。

下载：https://github.com/solemnwarning/ipxwrapper/releases/download/ipxwrapper-0.6.1/ipxwrapper-0.6.1.zip

备用下载：https://file.bugxia.com/s/5itjWFqSYMZm8t5

## 使用

#### 1.

打开上述压缩包，解压其所有文件至 **游戏的根目录**

![img](https://bugxia.com/wp-content/uploads/2020/04/20200401144129410.png)

#### 2.

根据你的操作系统是32位还是64位的，双击导入目录下的 `directplay-win32.reg` 或 `directplay-win64.reg` 注册表文件

![img](https://bugxia.com/wp-content/uploads/2020/04/20200404044228610.png)

#### 3.

设置

运行游戏目录下的 `ipxconfig.exe`

如果是 **本地局域网** 联机，网卡一项需要选择本机的物理网卡

如果是 [N2N虚拟局域网](https://bugxia.com/525.html) 联机，网卡一项选择N2N所使用的TAP-Windows Adapter网卡

![img](https://bugxia.com/wp-content/uploads/2020/04/20200404044848350.png)

#### 4.

设置完毕，去游戏里建个房间测试测试