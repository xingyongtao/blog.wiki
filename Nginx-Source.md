# 源码安装
源码在 <http://nginx.org/en/download.html>
```shell
wget http://nginx.org/download/nginx-1.9.3.tar.gz
tar zxvf nginx-1.9.3.tar.gz
cd nginx-1.9.3
./configure --prefix=/opt/nginx
make
sudo make install
```
中间如果提示缺少PCRE库，可以使用类似如下命令安装
```shell
sudo yum install pcre-devel
```