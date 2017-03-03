
BBR 目的是要尽量跑满带宽, 并且尽量不要有排队的情况, 效果并不比速锐差

Linux kernel 4.9 已支持 tcp_bbr 下面简单讲述如何开启

##Debian 8 / Ubuntu 14

* 下载最新内核,最新内核查看[这里](http://kernel.ubuntu.com/~kernel-ppa/mainline/)

<pre><code>wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.10/linux-image-4.10.0-041000-generic_4.10.0-041000.201702191831_amd64.deb</code></pre>

* 安装内核

`dpkg -i linux-image-4.10.0*.deb`

* 删除旧内核(可选)

`dpkg -l|grep linux-image `<br/>
`apt-get purge 旧内核`

* 更新 grub 系统引导文件并重启

`update-grub`<br/>
`reboot`

##CentOS 6

* 下载更换内核

最新内核查看这里