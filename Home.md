1、Mirantis-OpenStack-3.2.1-ReferenceArchitecture.pdf
2、Precentor0.7-zh.pdf
Intel的Precentor 

	1. 其中有一部分关于Ceph和网络的性能优化点
       2. 其未提到HA和LB
       3. 其给出了计算节点、API节点、网络节点、存储节点的参考硬件规格和网络带宽规格（主要是glance api所在image node和network节点的public带宽需求大，10G网卡）
       4. 其计算节点除OS disk外其余本地硬盘均作为ephemeral磁盘；存储节点组成Ceph，每个节点均是20块HD+4块SSD，HD做OSD数据存储，SSD划分为20个分区分别作为OSD Journal存储；API和Network节点除OS外无数据盘
       5. 其提到计算节点需要内核支持namespace，这一点是咱们一直忽略掉的，和于洲讨论，网络节点和计算节点均需要内核支持namespace
       6. 其Ceph只运行一个mon进程，未考虑其可靠性
       
3、Piston 
	1. 其目标是基于OpenStack搭建私有云，其计算、存储和网络均号称使用自己的driver，并非基于OpenStack Framework，二是 underneath OpenStack Frame
	2. 整体架构叫Null-Tier，就是会在所有服务器上均部署计算、存储和网络服务，各服务器均对等对待
	3. 节点的HA、分区、单主等均由其Moxie Runtine Environment保证，选主通过Zookeeper来做，防止脑裂会通过IPMI支持。同时此MRE也可作为环境的部署和配置工具
       4. 存储：完全使用Ceph，引入了多个Ceph池，且号称实现了基于策略的存储管理（未有具体细节）
       5. 计算：使用Virtual Memory Streaming作为KVM的extension，来加快虚拟机启动速度及支持虚拟机迁移，本质是将各host的内存组成共享的文件系统，跟Intellicache有些类似
       6. 网络：物理上隔离为管理和数据平面，逻辑上通过vlan对管理面划分为public、cloud、service和host等
       7. 安全：Host的OS为自行加固的Linux，Micro-OS
       
Piston-OpenStack-3.0-Datasheet.pdf
Piston-Networking-Technical-Brief.pdf
Introduction-to-VMS-Piston-OpenStack.pdf
Introduction-to-Ceph-Piston-OpenStack.pdf