# RocksDB和BlobKV(key和value分离存储后的引擎名)性能测试

## 测试环境
### 机器配置
* CPU：8核16线程  
* 内存：65G  
* 磁盘：SSD 1.5T  

### 数据模型
* key长度：16字节  
* key范围：0～2.5亿  
* value长度：1024字节（从/dev/urandom读取的随机数）  
* dbsize：203G  
* key数量：2亿
* 只读只写的QPS都在1w左右，读写(1:1)混合的总QPS在1w左右

### 集群配置
* value分离的阈值为1k

## 测试报告
### 磁盘容量
纵坐标单位为GB

![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_size.png)

key空间为2.5亿，打入4亿次记录(其中有大约2亿个重复key)，最终有效key大约为2亿个，BlobKV空间放大了大概60%

### 磁盘使用率
![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_io.png)

### TP99
纵坐标单位为ms

![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_99.png)

### TP999
![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_999.png)

### TP9999
![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_9999.png)

### TP100
![](https://github.com/XimalayaCloud/xcache/blob/master/doc/pictures/blobkv/nb_100.png)
