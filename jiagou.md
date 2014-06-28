
	* 
NFV(Network Functions Virtualization)由运营商发起，推动IT和电信行业，基于现代化的虚拟化技术，提供一个新的网络产品环境，降低成本，提高效率、增加敏捷能力：

	* 
13家Top运营商（AT&T、Verizon、VDF、DT、T-Mobile、BT、Telefonica等）于2012年10月在SDN和Open Flow世界大会上发布NFV(Network Functions Virtualization)白皮书

	* 
2013年1月ETSI下NFV ISG(行业规范工作组)在进行相关标准制定，主要定义网络功能虚拟化的需求和架构

	* 
NFV最大吸引力是运营商降低成本，提高管理、维护、网络及业务部署效率、节能、以及未来的开放、创新潜力


网络功能是什么？可以为EPC的SGW/PGW/MME，或者防火墙/负载均衡器，甚至可以说家庭网关。凡是计算机处理量比较大的功能节点，都可以可以采用VNF来完成


三、NFV的架构 
     NFV的架构部分主要介绍NFV高级架构及其参考架构，高级架构是NFV最经典也是最简化的一个架构图，而参考架构是对高级架构进行一定层次的细化，包括接口的引入和NFV 管理与编排的细化。
【【图】】
这是ETSI NFV标准架构里最简单和经典的一个图，我们可以看到NFV包括NFVI、VNFs、NFV Management and Orchestration（MANO）这几部分。

	* NFVI（Network Functions Virtualisation Infrastructure）：NFVI就是云计算结构中的I层，它将硬件相关的CPU/内存/硬盘/网络资源全面虚拟化。这个虚拟化软件中，最著名的就是VMWare；国内公司著名产品如华为公司的FusionSphere。
	* VNF（Virtualised Network Function，虚拟的网络功能）：作为一个纯软件实现的网络功能，能够运行在NFVI之上，对应传统物理网络功能。它们向下看到的资源全部是被虚拟化软件封闭隐藏后的“虚资源”。可以认为它是云计算中P层+S层。其中原有电信设备中的平台层可以对应云计算的P层，业务层对应云计算的S层。从安装部署的角度来看，VNF是一个VM。从软件应用开发商的角度来看，VNF就是部署在一个或多个互联的VM中的软件实现。
	* NFV MANO（NFV Management and Orchestration，NFV管理与编排）：其负责对NFVI的软硬件资源的生命周期管理和编排，以及对VNFs的生命周期管理和编排。NFV MANO重点关注的是NFV框架下所有的虚拟管理任务。

NFV参考架构框架：
NFV架构框架着重描述了网络运行商的网络在其进行NFV转变的过程中发生的变化。
【【图4】】
NFV架构框架定义了不同的功能模块和模块之间的主要参考点。其中一些功能模块已经存在于当前的部署中。而其它的需要后续补充，用以支持虚拟化进程和后续的操作。这些功能块有：


	1. Virtualised Network Function (VNF)：虚拟化的网络功能。
	2. Element Management System (EMS)：网管系统。可以管理一个或多个VNF。可以使用原网管系统统一管理虚拟化和非虚拟化网元。
	3. NFV Infrastructure（NFVI）：就是云计算结构中的I层，它将硬件相关的CPU/内存/硬盘/网络资源全面虚拟化。这个虚拟化软件中，最著名的就是VMWare；国内公司著名产品如华为公司的FusionSphere。
	4. Virtualised Infrastructure Managers: 虚拟化基础设施管理。I层厂商提供的I层管理系统，负责对物理硬件虚拟化资源进行统一的管理、监控、优化。如，OpenStack。
	5. VNF Managers：负责VNF的生命周期管理。一个VNF Manager可以管理一个或多个VNF。注意，这里不是指EMS上网元的业务管理，而是指对EMS和VNF提供包括部署/扩容/缩容/下线等自动化能力。
	6. Orchestrator：编排器，负责NFV的I层基础资源和上层软件资源的编排和管理，在NFV的I层基础上实现网络服务。这种编排能力即可以根据业务的需求，调整各VNF所需要的资源多少，在各机柜、机房、地域之间迁移VNF等，是全自动的核心能力。
	7. OSS/BSS：业务支撑系统（BSS)与运营支撑系统（OSS）。需要最大限度减少对现有OSS/BSS的影响。为了适应NFV趋势，OSS/BSS 本身要支持运行在云计算平台上，同时支持和VNF Manager和Orchestrator的互通

上述Orchestrator、VNF Manager(s)、Virtualised Infrastructure Manager(s)这三部分，共同组成了NFV Management and Orchestration（NFV MANO）。

参考点/接口说明：
1、Virtualisation Layer - Hardware Resources - (Vl-Ha)
1）虚拟化层申请硬件资源
2）收集相关的硬件资源状态
3）不依赖于任何硬件平台
2、VNF - NFV Infrastructure (Vn-Nf)
1）表示NFVI提供给VNF执行环境
2）不承担任何特定的控制协议
3）保证硬件独立的生命周期，以及VNF所需的性能和便携性要求。
3、Orchestrator - VNF Manager (Or-Vnfm)
1）VNFM->Orchestrator的资源请求，包括鉴权、确认、保留、分配，以确保VNF能按要求获取资源。
2）发送配置信息到VNFM -> VNF能被正确配置
3）收集VNF的状态信息 ->进行生命周期管理
4、Virtualised Infrastructure Manager - VNF Manager (Vi-Vnfm)
1.资源分配申请
2.虚拟化硬件资源配置
3.状态信息交互
5、Orchestrator - Virtualised Infrastructure Manager (Or-Vi)
1.资源保留请求
2.资源分配请求
3.虚拟化资源配置
4.状态信息交互
6、NFVI - Virtualised Infrastructure Manager (Nf-Vi)
1.虚拟化资源分配
2.推送虚拟化资源状态信息
3.硬件资源配置
4.状态信息交互
7、OSS/BSS - NFV Management and Orchestration (Os-Ma)
1.服务生命周期管理请求
2.VNF生命周期管理请求
3.推送NFV相关的状态信息
4.策略管理交互
5.数据分析交互
6.推送NFV相关计费和使用记录
7.容量和存量信息交互 
8、VNF/EMS - VNF Manager (Ve-Vnfm)
1.VNF生命周期管理请求
2.配置信息交互
3.服务生命周期管理所需的状态信息交互



NFV端到端服务架构  
  VNF是NFV的一部分，以下介绍一个NFV典型的端到端的服务架构，帮助我们更好的理解VNF是如何应用的。

【图3】
VNF，即Virtual Network Function，是网络功能的软件实现。其通过从Virtualization Layer提供的API，获取如虚拟计算资源/虚拟存储资源/虚拟网络资源。网络功能是什么？可以为EPC的SGW/PGW/MME，或者防火墙/负载均衡器，甚至可以说家庭网关。凡是计算机处理量比较大的功能节点，都可以可以采用VNF来完成，否则就算了吧。如一个纯粹的不可管理交换机，本身控制面非常简单，应该不需要通过VNF来舍近求远的实现。
Virtualization Layer: 主要完成对硬件资源的抽象，形成虚拟资源，如虚拟计算资源/虚拟存储资源/虚拟网络资源。那么对于虚拟计算资源/虚拟存储资源，Virtualization Layer就是目前的Hypervisor。唯独目前没有虚拟网络资源的Virtualization Layer，而这个Layer也是VMware NSC解决方案中所提供的网络虚拟化层。
Hardware Resource: 即最下面的物理资源，包括交换机/路由器/计算服务器/存储设备。其中网络资源可以分为两部分，1. 用于连接计算服务器/存储设备的网络，形成PoP点，类似于数据中心网络，2. 用于连接各个PoP点的网络，类似于目前的WAN网络。
Physicl Link: 即各种物理资源的物理连接，如Ethernet/Fiber Channel/WDM。
Logic Link: 逻辑连接的作用，是动态，灵活的连接各个VNF，以完成报文所需要的网络功能，这也是IETF SFC（Service Function Chain）的研究地方 。举个例子，使用NFV来完成EPC网络（3G/4G核心网），VNF为SGW/PGW/MME等功能节点，而这些功能节点可以运行在一个或者多个VM上，这完全取决于VNF的实现。
