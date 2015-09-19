1. 测试环境：
----
### 1.1 组网

仪表test center通过单模光模块直连R720服务器。CPU为E5-2603，主频2GHz。

![组网](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/b4027a3eb94dc4ebb2a77b8b51fada9f/组网.jpg)

### 1.2 测试报文

由于公司仪表只能导入TCP报文，不能使用fifo，所以测试报文用的一个256字节的tcp报文循环发送。

### 1.3 测试方法：

测试仪循环打报文至R720的port0, dispatcher收包后通过网卡port1发回给测试仪。

### 1.4 软件配置：

1. Makefile:打开ip重组功能，关掉debug
2. dispatcher.cfg：

```
[input-port]
device = port0

[output-port]
port0 = 
port1 = tcp()
port2 = 
port3 = 
 
[ring]
ring0 =  

```

----

2. vtune测试结果：
----

### 2.1 总CPU耗时

测试时长Elapsed Time为208.5s，其中有效cpu时间为208.5s，占100%，spin time和overhead time为0。

#### 2.1.1 总计
![main函数](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/0b9ea47f62fcb28b94ad878414428a52/main函数.jpg)

***按耗时顺序从大至小依次为：***
 - 回收报文并入ring队列：output_to_rings
 - 收包：get_pkts
 - 底层协议检查：check
 - 解析：decode
 - 查分发策略：dispatch

### 2.2 分模块耗时比例

#### 2.2.1 回收报文并入ring队列

![output_to_rings](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/13e15225cd52b9ff1fad3731ed3dbc34/output_to_rings.jpg)

#### 2.2.2 收包

![get_pkts](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/a7b1cc10c9519f4f84d691303c36f341/get_pkts.jpg)

#### 2.2.3 底层协议检查

![check](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/918726983204339627032877f7eeb229/check.jpg)

#### 2.2.4 协议解析

![decode](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/132107ad8e1b6226430a78fe5ddd9031/decode.jpg)

#### 2.2.5 查分发策略

![dispatch](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/983afdd49be2b20a3c388d1278ebdbae/dispatch.jpg)

-----

3. 优化建议
-----

#### 3.1 取端口号和取IP地址操作

发现check和decode函数里耗时的地方都集中在BTC_BUF2USHORT和 BTC_BUF2ULONG等btcmacros.h里面的函数中，这些btc函数每条基本耗时占1.5%的时间。这些函数可见由于避免耗时过长，都已经定义成宏的形式，不确定是否还有改进空间。

```
#define     BTC_BUF2UCHAR( buf, var )   (var) = (unsigned char)(*(buf)++)

#define     BTC_BUF2USHORT( buf, var )  (var)  = (unsigned short)( (unsigned char)(*(buf)++) <<  8 );  \
                                            (var) |= ( (unsigned char)(*(buf)++) )

#define     BTC_BUF2ULONG( buf, var )  (var)  = ( (unsigned char)(*(buf)++) << 24 );   \
                                    (var) |= ( (unsigned char)(*(buf)++) << 16 );      \
                                    (var) |= ( (unsigned char)(*(buf)++) <<  8 );      \
                                    (var) |= ( (unsigned char)(*(buf)++) )
```

#### 3.2.2 回收报文：rte_pktmbuf_free

目前内存池的分配和释放都在dispatcher单线程中，可以去掉锁。已建立[issue](http://gitlab.local/collector/dpdk-dispatcher-ringreader/issues/31)研究可行性。

#### 3.2.3 回收报文机制：output_to_rings

需要再研究队列的创建机制：
 - 是否为单生产单消费模式。
 - 目前是先回收再插入，回收数目由待插入数目决定。
 - 如此每次插入报文都要计算待回收数，从get_free_enqueue_ptrs函数中看到多落在switch段中，说明每次只是取3个报文以内，需研究回收报文机制。

#### 3.2.4 解析：DecodeUDP中，端口号后面无用到，不用提取。

#### 3.2.5 底层检查：checkEthernet

目前是逐字节比对mac地址。

#### 3.2.6 切换网卡

对于单网卡接收情况下，可关闭next_port操作。

[↑ 返回上级](home#5)

[← 返回首页](home)
