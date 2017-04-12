nova-api:

	1. api处理
	2. nova.api.openstack.compute.servers.Controller#create
	3. nova.compute.api.API#create
		1. nova.compute.api.API#_provision_instances
	4. nova.conductor.api.ComputeTaskAPI#build_instances
	5. nova.conductor.rpcapi.ComputeTaskAPI#build_instances
	6. nova.rpcclient.RPCClient#cast
	7. nova.openstack.common.rpc.proxy.RpcProxy#cast
	8. nova.openstack.common.rpc.__init__#cast  在openstack中通过RPCClient.cast来发送消息，消息的分发通过RabbitMQ等消息中间件。消息发送方(Compute API)往topic exchange(scheduler topic)发送一个消息，消息消费者(Scheduler worker)从队列中获得消息

nova-schedule:

	1. nova.openstack.common.rpc.amqp.ProxyCallback#__call__    调用spawn_n启动协程，对应处理函数为：nova.openstack.common.rpc.amqp.ProxyCallback#_process_data
	2. nova.openstack.common.rpc.amqp.ProxyCallback#_process_data
           rval = self.proxy.dispatch(ctxt, version, method, namespace,
                                       **args)
	3. nova.openstack.common.rpc.dispatcher.RpcDispatcher#dispatch
           result = getattr(proxyobj, method)(ctxt, **kwargs)   调用rpc apis中的方法名为method的方法。创建虚拟机的rpc消息的method为run_instance，对应的处理方法为nova.scheduler.manager.SchedulerManager#run_instance
	4. nova.scheduler.manager.SchedulerManager#run_instance    调用配置的filter driver的schedule_run_instance函数。默认driver为：nova.scheduler.filter_scheduler.FilterScheduler
	5. nova.scheduler.filter_scheduler.FilterScheduler#schedule_run_instance
		1. nova.scheduler.filter_scheduler.FilterScheduler#_schedule   其中调用host manager类（由CONF.scheduler_host_manager指定）对象的get_filtered_hosts方法，获得可选用的compute节点。
		2. nova.scheduler.host_manager.HostManager#get_filtered_hosts    调用nova.scheduler.host_manager.HostManager#_choose_host_filters获得CONF.scheduler_default_filters定义的filter集合
然后调用nova.filters.BaseFilterHandler#get_filtered_objects执行各个filter的过滤
		3. nova.filters.BaseFilterHandler#get_filtered_objects
执行各个filter的过滤



	6. nova.scheduler.filter_scheduler.FilterScheduler#_provision_resource
	7. nova.compute.rpcapi.ComputeAPI#run_instance   
ComputeAPI中的方法为compute节点支持的处理

	8. nova.rpcclient.RPCClient#cast



nova-compute:

	1. 同nova-schedule处理前3步。rpc apis对应为nova.compute.manager.ComputeV3Proxy、nova.compute.manager.ComputeManager、nova.baserpc.BaseRPCAPI
	2. nova.compute.manager.ComputeManager#run_instance
	3. nova.compute.manager.ComputeManager#_run_instance

		1. nova.compute.manager.ComputeManager#_prebuild_instance获得image元数据（内部还处理了...?）

	4. nova.compute.manager.ComputeManager#_build_instance

		1. nova.conductor.rpcapi.ConductorAPI#block_device_mapping_get_all_by_instance  
		2. nova.compute.manager.ComputeManager#_allocate_network 获得网络
		3. nova.compute.manager.ComputeManager#_instance_update 更新虚拟机状态和task状态
		4. nova.compute.manager.ComputeManager#_prep_block_device 获得volume

	5. nova.compute.manager.ComputeManager#_spawn
	6. nova.virt.libvirt.driver.LibvirtDriver#spawn    （默认使用该libvirt driver）

		1. nova.virt.libvirt.driver.LibvirtDriver#_create_image 创建image。

			1. 使用glance镜像创建虚拟机：
			2. 如果compute节点与glance不在同一节点，将glance镜像拷贝一份到compute节点（？代码还没有确定，实际测试如此）
			3. 检查对应glance镜像是否存在：qemu-img info /opt/stack/data/nova/instances/_base/xxxxxxxx，
			4. 然后创建快照：qemu-img create -f qcow2 -o backing_file=/opt/stack/data/nova/instances/_base/xxxx  /opt/stack/data/nova/instances/yyyyy/disk

		2. nova.virt.libvirt.driver.LibvirtDriver#_get_guest_xml

			1. nova.virt.libvirt.driver.LibvirtDriver#_get_guest_config   获得属性信息，填充LibvirtConfigGuest对象
			2. nova.virt.libvirt.driver.LibvirtDriver#to_xml  创建xml，to_xml为LibvirtConfigGuest的父类


	7. nova.virt.libvirt.driver.LibvirtDriver#_create_domain_and_network 挂卷、创建网络和VM

