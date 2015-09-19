关键数据结构
----
![dispatcher分发配置的数据结构](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/987e3b6b39f1f760d0007da40d0d58d1/dispatcher分发配置的数据结构.JPG)

注意：
 - `MAX_SLOTS应大于配置的端口种类数或特征ID数。`

算法
----
1. dispatcher启动后，读取dispatcher.cfg的\[input-port\]、\[output-port\]、\[ring\]部分，调用***add_ring_cfg***方法构建m_stDispatchTypes。
2. main循环中每次收一个burst报文，例如当次bust有报文1和报文2.
3. 报文1要送ring1和ring2。报文2要送ring1和ring3。每个报文都调用***dispatch方法***后，ring1的缓存中有报文1，ring2的缓存中有报文1，ring3的缓存中有报文2。
 - 调用***get_ring_id***方法根据当前报文的协议+端口号或业务ID+特征ID将报文送入需要的ring队列缓存中。
 - 每个报文可以送给多个ring队列或网卡。不区分ring队列和网卡，这个报文发几次，引用数就是几。每次回收地址对引用数-1，减至0就自动还回到内存池。程序中通过调用`rte_pktmbuf_refcnt_update(buf,(ringsNum+portsNum-1))`实现引用计数增加。
 - 对于网卡转发的场景，在***dispatch方法***中送入相应port的队列后即回收报文。
4. 每个burst会调用一次***output_to_rings***，报文1，报文2的地址才真的送到ring1，ring2，ring3。真正将队列缓存中的报文刷到队列中。

注意：
 - port是通过网卡转发到其他服务器，ring是通过共享内存队列发送至本机其他进程。可以通过dispatcher.cfg配置是否同时需要port和ring或只需要其中一种。二者同等地位。
 - 当前按端口号分发的实现是为了`满足一个按用户端口进行负载分担到多个队列上的需求`。例如ring0=tcp(0_10000),ring1=tcp(10000_20000),…。这样同一个用户的报文就会发到同一个队列上。
      - 如果要满足任意tcp(80,8080)的需求，源端口和目的端口都需要看。需要增加一个get_ring_id方法。


增加网口转发后修改列表
----
1. main.cpp
 - 修改 read_cfg
2. DPDKDispatcher.h
 - 新增依赖 `#include "PacketReader.h"`  //add by lwc 增加了依赖关系，怎么解决？
 - 修改pkt_type_unit定义
3. DPDKDispatcher.cpp
 - 修改add_ring_cfg：增加dispatchWay参数区分发给网卡还是发给共享内存队列。
 - 修改AddDispatchTypeSlot定义：增加dispatchWay参数
 - 修改dispatch：增加网口转发逻辑，转发后直接释放。网卡转发没有类似output_to_rings逻辑。
 - 修改get_ring_id：增加dispatchWay参数


[↑ 返回上级](home#3-3)

[← 返回首页](home)