# 在python3下安装pycrypto
```
wget http://ftp.dlitz.net/pub/dlitz/crypto/pycrypto/pycrypto-2.6.tar.gz
tar -zxvf pycrypto-2.6.tar.gz
cd pycrypto-2.6/
python3 setup.py build && python3 setup.py install
```
在执行最后一步操作的时候，会报如下错误：
```
fatal error: Python.h: 没有那个文件或目录
compilation terminated.
error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
```
解决方法是安装python3的python-dev，这是Python的头文件和静态库包
```
sudo apt install python3.6-dev
```
# 在pycharm下导入
以上步骤安装成功之后，能在终端python3下运行`import Crypto`，但是在pycharm下不行。

解决方法是在路径`/usr/local/lib/python3.6/dist-packages`下找到包`Cypto`和文件`pycrypto-2.6.egg-info`,把他们复制到`/home/xiaobei/PycharmProjects/DataTrading/venv/lib/python3.6/site-packages`这个目录下，问题解决。