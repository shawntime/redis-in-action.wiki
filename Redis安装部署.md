```
#下载
wget http://download.redis.io/releases/redis-3.2.1.tar.gz
tar zxvf redis-3.0.0.tar.gz
cd redis-3.0.0
#如果不加参数,linux下会报错
make MALLOC=libc
#启动redis
cd src
./redis-server &
#关闭redis
./redis-cli shutdown
```