
BBR 目的是要尽量跑满带宽, 并且尽量不要有排队的情况, 效果并不比速锐差

Linux kernel 4.9 已支持 tcp_bbr 下面简单讲述如何开启

##Debian 8 / Ubuntu 14

* 下载最新内核,最新内核查看[这里](http://kernel.ubuntu.com/~kernel-ppa/mainline/)

<pre><code>wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.10/linux-image-4.10.0-041000-generic_4.10.0-041000.201702191831_amd64.deb</code></pre>