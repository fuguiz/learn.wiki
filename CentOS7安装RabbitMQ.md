## 安装erlang 
由于rabbitmq是基于erlang语言开发的，所以必须先安装erlang。

1、安装依赖 

`yum -y install gcc glibc-devel make ncurses-devel openssl-devel xmlto perl wget gtk2-devel binutils-devel`

2、安装erlang

erlang官网：https://www.erlang.org/downloads

下载（会比较慢，请耐心等待）

`wget http://erlang.org/download/otp_src_22.0.tar.gz`

解压

`tar -zxvf otp_src_22.0.tar.gz`

移走

`mv otp_src_22.0 /usr/local/`

切换目录

`cd /usr/local/otp_src_22.0/`

创建即将安装的目录

`mkdir ../erlang`

配置安装路径

`./configure --prefix=/usr/local/erlang`

如果遇到这个错 你就假装没看到
https://img2018.cnblogs.com/blog/1181622/201907/1181622-20190704173838160-1881201010.png

安装

`make install`

查看一下是否安装成功

`ll /usr/local/erlang/bin`

添加环境变量

`echo 'export PATH=$PATH:/usr/local/erlang/bin' >> /etc/profile`

甩一条命令

`erl`

