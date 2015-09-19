6.25公司测试：

1. 测试环境：
----
### 1.1 组网

仪表test center通过单模光模块直连R720服务器。CPU为E5-2603，主频2GHz。R720只使用一个dispatcher，没有启动ringreader，dispatcher自收自发。

![组网](http://gitlab.local/collector/dpdk-dispatcher-ringreader/uploads/b4027a3eb94dc4ebb2a77b8b51fada9f/组网.jpg)

### 1.2 测试报文

由于公司仪表只能导入TCP报文，不能使用fifo，所以测试报文用的一个256字节的tcp报文循环发送。

### 1.3 测试方法：

测试仪循环打报文至R720的port1, dispatcher收包后通过网卡port0发回给测试仪。使用5种程序，分别为dpdk_dispatcher，dpdk_dispatcher_inline，dpdk_dispatcher_algorithm，dpdk_dispatcher_policy，dispatcher_rss。参考[issue](http://gitlab.local/collector/dpdk-dispatcher-ringreader/issues/30)

### 1.4 软件配置：

1. Makefile:关闭ip重组功能，关掉debug
2. dispatcher.cfg：

```
[input-port]
device = port1

[output-port]
port0 = tcp()||fifo:65536
port1 = 
port2 = 
port3 = 
 
[ring]
ring0 =  

```

----

2. 测试结果：
----

------------------------------------------------------------------
| dispatcher  | 处理速率/万pps    | 处理速率/Gbps    | 
| -------     | -------          | --------         | 
| dpdk_dispatcher          | 123.2            | 2.35         | 
| dpdk_dispatcher_inline          | 123.2            | 2.35        |
| dpdk_dispatcher_algorithm         | 221.2           | 4.22        | 
| dpdk_dispatcher_policy          | 227           | 4.33        | 
| dpdk_dispatcher_rss          | 423.7           |   8.08      |  
-------------------------------------------------------------------------

3. 代码分析：
----
### 3.1 dpdk_dispatcher(基准程序)

无进行任何修改。

### 3.2 dpdk_dispatcher_inline(内联函数改进)

修改点：check和decode的函数都改成inline 

我们认为把函数修改为内联函数能加快系统调用时间。从实验结果看，这个修改点对程序性能并没有提高。

### 3.3 dpdk_dispatcher_algorithm(算法改进)

修改点：btc算法；mac地址比较修改以及memset函数修改。

原btc算法里，++的操作比较耗时，所以，我们将buf++指针偏移方式改为取buf[]数组下标的形式；而且原来的或操作都独立为一个分句，我们将或操作合并至一个分句里进行。

修改前：
```
#define     BTC_BUF2USHORT( buf, var )  (var)  = (unsigned short)( (unsigned char)(*(buf)++) <<  8 );  \
                                            (var) |= ( (unsigned char)(*(buf)++) )

#define     BTC_BUF2ULONG( buf, var )  (var)  = ( (unsigned char)(*(buf)++) << 24 );   \
                                    (var) |= ( (unsigned char)(*(buf)++) << 16 );      \
                                    (var) |= ( (unsigned char)(*(buf)++) <<  8 );      \
                                    (var) |= ( (unsigned char)(*(buf)++) )
```

修改后：
```
#define     BTC_BUF2USHORT(buf, var)  do { \
	 		(var) = (((unsigned char)(buf[0]) << 8) | \
			               (unsigned char)(buf[1])); \
	 	    buf += 2; \
	  } while(0)

#define     BTC_BUF2ULONG(buf, var)  do {        \
	      (var) = (((unsigned char)(buf[0]) << 24)    \
			               | ((unsigned char)(buf[1]) << 16)   \
			               | ((unsigned char)(buf[2]) << 8)    \
			               | ((unsigned char)(buf[3])));       \
	      buf += 4;                                   \
	  } while(0)
```

协议检查时原mac地址比较算法里，一个mac地址是由6个char字节进行表示，比较的时候需要逐一比较6个字节，所以，我们将mac地址用64位整形数进行表示，比较的时候只需要比较一个数即可。

修改前：

```
while((token = strsep(&dstMac, ";")) != NULL)
	{
		sprintf(logcontent,"read dstMac=0x%s.\n",token);
		g_pCLog->log(logcontent);
		int len_token = strlen(token);
		if( len_token < 12 || (len_token>12 && token[12]!=' ')) 
		{
			g_pCLog->log("error:invalid mac!\n");
			return -1;
		}
		ox_ascii_to_byte(token,m_stCheckCfg.nDstMac[i],6);
		i++;
	}
```

```
void CPacketCheck::ox_ascii_to_byte(const char* ascii_str,char * byteArray,int num)
{
	int j;/* seq of character in one ip or mac.*/
	char * temptoken = new char[num*2];/* one piece of ip or mac split by ';'*/
	for(j=0;j<2*num;j++)
	{
		char temp = ascii_str[j];
		sscanf(&temp, "%hhx", &temptoken[j]);
	}
	for (int i=0;i<num;i++)
		byteArray[i]=temptoken[2*i]*16+temptoken[2*i+1];
	delete temptoken;
}
```

```
int i;
for( i = 0; i < m_stCheckCfg.nDstMacSize; i++)
{
	if( header->dstMac[0]==m_stCheckCfg.nDstMac[i][0] && 
		header->dstMac[1]==m_stCheckCfg.nDstMac[i][1] &&
		header->dstMac[2]==m_stCheckCfg.nDstMac[i][2] &&
		header->dstMac[3]==m_stCheckCfg.nDstMac[i][3] &&
		header->dstMac[4]==m_stCheckCfg.nDstMac[i][4] &&
		header->dstMac[5]==m_stCheckCfg.nDstMac[i][5] )
	{
		nRet = CHECK_NORMAL;
		break;
	}
}
```

修改后：

```
while((token = strsep(&dstMac, ";")) != NULL)
{
	sprintf(logcontent,"read dstMac=0x%s.\n",token);
	g_pCLog->log(logcontent);
	int len_token = strlen(token);
	if( len_token < 12 || (len_token>12 && token[12]!=' ')) 
	{
		g_pCLog->log("error:invalid mac!\n");
		return -1;
	}
	m_stCheckCfg.nDstMac[i]=ox_ascii_to_byte(token,6);
	i++;
}
```

```
uint64_t CPacketCheck::ox_ascii_to_byte(const char* ascii_str,int num)
{
	int total = num << 1;
	int i,j;/* seq of character in one ip or mac.*/
	char temp, token[total], bytes[num];
	uint64_t dst = 0;
	for(j=0;j<total;j++)
	{
		temp = ascii_str[j];
		sscanf(&temp, "%hhx", &token[j]);
	}
	for (i=0;i<num;i++)
	{
		bytes[i]=(token[2*i]<<4)+token[2*i+1];
	}
	dst = (*(uint64_t *)bytes) << 16;
	return dst;
}
```
```
int i;
uint64_t  mac;  //add by lwc0617
mac=(*(uint64_t *)header->dstMac) << 16;
for( i = 0; i < m_stCheckCfg.nDstMacSize; i++)
{
	if( mac == m_stCheckCfg.nDstMac[i])
	{
		nRet = CHECK_NORMAL;
		break;
	}
}
```

程序在check操作时，会对m_stTmbAttr进行初始化操作，我们认为memset这个库函数比较耗时，所以改为直接对结构体进行赋0的操作。

```
m_stTmbAttr.nVersion = 0;
m_stTmbAttr.nTMBIP = 0;
m_stTmbAttr.nDstIP = 0;
m_stTmbAttr.nSeq = 0;
m_stTmbAttr.nBLID = 0;
m_stTmbAttr.nDir = 0;
m_stTmbAttr.nSerT = 0;
m_stTmbAttr.nChannel = 0;
m_stTmbAttr.nIntf = 0;
```

### 3.4 dpdk_dispatcher_policy(配置策略修改)

修改点：去掉slot结构体，删除get_ring_id操作。

我们认为原来的分发配置策略过于繁琐，且调用get_ring_id函数寻找分发目的地会大大增加程序的耗时，所以我们去掉slot结构体，把slot里原有的内容合并至policy_t结构体，里面包含了分发的所有信息，以后在寻找分发目的地的时候无需进入两层循环进行寻找。从实验结果看，这部分的修改对程序性能提升很大，原因是对于每个报文，我们都有调用分发的策略，而分发策略的精简能对程序性能有巨大的影响。

修改前：
```
typedef struct _dispatch_cfg {
	UINT8 rings[MAX_RINGS];
	UINT8 ringNum;/*actural rings number follow this config.*/
	UINT8 type;/*all=0,discrete=1,section=2*/
	UINT16 dlTHR;/*min value*/
	UINT16 ulTHR;/*max value*/
}slotStru;

typedef struct _pktTypeUnit{
	slotStru slots[DISPATCH_WAY_TOTAL][MAX_SLOTS]; 
	UINT8 slotNum;//actural slotNum by rings.
	UINT8 slotPortNum;//actural slotNum by out-ports. 
}pkt_type_unit;
```

```
int CDPDKDispatcher::AddAllTypeSlot(UINT8 ringID,UINT32 protocol,UINT8 type,UINT8 slotNum,UINT8 dispatchWay)
{
	pkt_type_unit * pDispatchType = &m_stDispatchTypes[type][protocol];
	slotStru * slot = &pDispatchType->slots[dispatchWay][slotNum];
	switch(dispatchWay)
	{
		case DISPATCH_WAY_RING:
		   	pDispatchType->slotNum++;	
			break; 
		case DISPATCH_WAY_PORT:
			pDispatchType->slotPortNum++;
			break; 
		default: 
			break; 
	}
	pDispatchType->slotNum++;
	slot->rings[slot->ringNum++] = ringID;
	slot->type = SLOT_TYPE_ALL;
	return 0;
}
```

```
void CDPDKDispatcher::get_ring_id(pkt_type_unit * pktType,UINT16 _pktT, UINT8 *ringIDs, UINT8 & ringsNum,UINT8 dispatchWay)
{
	int i,j,totalNum;
	slotStru *slot;/*slot is one cfg for this protocol.*/
	switch(dispatchWay)
	{
		case DISPATCH_WAY_RING:
		   	totalNum=pktType->slotNum;	
			break; 
		case DISPATCH_WAY_PORT:
			totalNum=pktType->slotPortNum;
			break; 
		default: 
			break; 
	}

	for (i=0;i < totalNum ; i++)
	{
		slot = &pktType->slots[dispatchWay][i];	
		switch(slot->type)
		{
			case SLOT_TYPE_ALL:
				for (j=0;j<slot->ringNum;j++)/*slot[i]'s ringIDs insert ringIDs*/
				{
					ringIDs[ringsNum++] = slot->rings[j];
				}
				break;
			case SLOT_TYPE_DISCRETE:
				if (slot->dlTHR == _pktT)
				{
					for (j=0;j<slot->ringNum;j++)/*slot[i]'s ringIDs insert ringIDs*/
					{
						ringIDs[ringsNum++] = slot->rings[j];
					}
				}
				break;
			case SLOT_TYPE_SECTION:
				if (slot->dlTHR <= _pktT && slot->ulTHR >= _pktT)
				{
					for (j=0;j<slot->ringNum;j++)/*slot[i]'s ringIDs insert ringIDs*/
					{
						ringIDs[ringsNum++] = slot->rings[j];
					}
				}
				break;
		}
	}
}
```

修改后：
```
typedef struct _dispatch_cfg {
	uint8_t ser_ptl; //SER or PTL
	uint8_t way; //port or ring
	uint8_t way_num;
	UINT8 type;/*all=0,discrete=1,section=2*/
	UINT16 dlTHR;/*min value*/
	UINT16 ulTHR;/*max value*/
	uint32_t protocol;
}policy_t;
```

```
int CDPDKDispatcher::AddAllTypeSlot(UINT8 ringID,UINT32 protocol,UINT8 type,UINT8 slotNum,UINT8 dispatchWay)
{
	policy_t *ply = &policy[policy_num++];

	ply->ser_ptl = type;
	ply->way = dispatchWay;
	ply->way_num = ringID;
	ply->protocol = protocol;
	ply->type = SLOT_TYPE_ALL;
	return 0;
}
```

```
//get_ring_id
policy_t *ply = NULL;
uint16_t sport = 0;
for (int i=0;i<policy_num;i++)
{
	ply = policy + i;		

	if (m_pPacketItem->m_stPacketDigest.nType != ply->protocol)
		continue;

	if (ply->type == SLOT_TYPE_ALL)
	{
		if (ply->way == DISPATCH_WAY_RING)
		{
			ringIDs[ringsNum++] = ply->way_num;
		}
		else
		{
			portIDs[portsNum++] = ply->way_num;
		}

		continue;
	}
	else if (ply->type == SLOT_TYPE_DISCRETE)
	{
#ifdef DISPATCH_BY_SERVICE
		TMB_Attr * pAttr = &m_pPacketItem->m_stTMXInfo;
		sport = pAttr->nSerT;
#else
		sport = m_pPacketItem->getUsrPort();
#endif /*ifdef DISPATCH_BY_SERVICE*/

		if (sport != ply->dlTHR && sport != ply->ulTHR)
			continue;
	}
	else if (ply->type == SLOT_TYPE_SECTION)
	{
#ifdef DISPATCH_BY_SERVICE
		TMB_Attr * pAttr = &m_pPacketItem->m_stTMXInfo;
		sport = pAttr->nSerT;
#else
		sport = m_pPacketItem->getUsrPort();
#endif /*ifdef DISPATCH_BY_SERVICE*/

		if (sport < ply->dlTHR || sport > ply->ulTHR)
			continue;
	}

	if (ply->way == DISPATCH_WAY_RING)
	{
		ringIDs[ringsNum++] = ply->way_num;
	}
	else
	{
		portIDs[portsNum++] = ply->way_num;
	}
}
```
### 3.5 dpdk_dispatcher_rss(使用分流策略)

修改点：把类拆散。去掉next_port的判断；新定义一个结构体dp_pk_cycle_s，自己进行内存分配与管理；使用rss分流机制。



