Nova-api启动流程：

1、nova-api主进程：nova.cmd.api:main
     server = service.WSGIService(api, use_ssl=should_use_ssl)
     launcher.launch_service(server, workers=server.workers or 1)
2、nova.service.py
class WSGIService(object):
    def __init__(self, name, loader=None, use_ssl=False, max_url_len=None):
        ......
        self.loader = loader or wsgi.Loader()
        self.app = self.loader.load_app(name)
        self.host = getattr(CONF, '%s_listen' % name, "0.0.0.0")
        self.port = getattr(CONF, '%s_listen_port' % name, 0)
        self.workers = getattr(CONF, '%s_workers' % name, None)
        ......
        self.server = wsgi.Server(name,
                                  self.app,
                                  host=self.host,
                                  port=self.port,
                                  use_ssl=self.use_ssl,
                                  max_url_len=max_url_len)
load_app根据name参数loadapi-paste.ini文件中的composite
3、launch_service启动各个子进程来接收api请求。
4、
5、
6、
nova-schedule启动流程：

	1. nova.cmd.scheduler.py:main

		1. nova.service.Service#create
		2. nova.service.Service#__init__

	2. nova.openstack.common.service.Launcher#launch_service
	3. nova.openstack.common.service.Launcher#run_service
	4. nova.service.Service#start
        rpc_dispatcher = self.manager.create_rpc_dispatcher(self.backdoor_port)

        # Share this same connection for these Consumers
        self.conn.create_consumer(self.topic, rpc_dispatcher, fanout=False)

        node_topic = '%s.%s' % (self.topic, self.host)
        self.conn.create_consumer(node_topic, rpc_dispatcher, fanout=False)
		1. nova.manager.Manager#create_rpc_dispatcher    将nova.scheduler.manager.SchedulerManager（self，是子类，不是父类Manager）与nova.baserpc.BaseRPCAPI作为回调rpc apis设置到RpcDispatcher中。nova.scheduler.manager.SchedulerManager为conf文件中的scheduler_manager参数值。

			1. nova.openstack.common.rpc.dispatcher.RpcDispatcher#__init__

		2. nova.openstack.common.rpc.impl_kombu.Connection#create_consumer    默认使用impl_kombu
nova.openstack.common.rpc.amqp.ProxyCallback#__call__为rpc调用的入口。封装了上面的rpc apis。


创建instance:

nova-api:

	1. api处理
	2. nova.compute.api.API#create

		1. nova.compute.api.API#_provision_instances

	3. nova.conductor.api.ComputeTaskAPI#build_instances
	4. nova.conductor.rpcapi.ComputeTaskAPI#build_instances
	5. nova.rpcclient.RPCClient#cast
	6. nova.openstack.common.rpc.proxy.RpcProxy#cast
	7. nova.openstack.common.rpc.__init__#cast
在openstack中通过RPCClient.cast来发送消息，消息的分发通过RabbitMQ等消息中间件。消息发送方(Compute API)往
topic exchange(scheduler topic)发送一个消息，消息消费者(Scheduler worker)从队列中获得消息

nova-schedule:

	1. nova.openstack.common.rpc.amqp.ProxyCallback#__call__
调用spawn_n启动协程，对应处理函数为：nova.openstack.common.rpc.amqp.ProxyCallback#_process_data
	2. nova.openstack.common.rpc.amqp.ProxyCallback#_process_data
rval = self.proxy.dispatch(ctxt, version, method, namespace,
                                       **args)
	3. nova.openstack.common.rpc.dispatcher.RpcDispatcher#dispatch
result = getattr(proxyobj, method)(ctxt, **kwargs)
调用rpc apis中的方法名为method的方法。创建虚拟机的rpc消息的method为run_instance，对应的处理方法为nova.scheduler.manager.SchedulerManager#run_instance
	4. nova.scheduler.manager.SchedulerManager#run_instance
调用配置的filter driver的schedule_run_instance函数。默认driver为：nova.scheduler.filter_scheduler.FilterScheduler
	5. nova.scheduler.filter_scheduler.FilterScheduler#schedule_run_instance

		1. nova.scheduler.filter_scheduler.FilterScheduler#_schedule
其中调用host manager类（由CONF.scheduler_host_manager指定）对象的get_filtered_hosts方法，获得可选用的compute节点。

		2. nova.scheduler.host_manager.HostManager#get_filtered_hosts
调用nova.scheduler.host_manager.HostManager#_choose_host_filters获得CONF.scheduler_default_filters定义的filter集合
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
	7. nova.virt.libvirt.driver.LibvirtDriver#_create_image 创建image。
使用glance镜像创建虚拟机：
如果compute节点与glance不在同一节点，将glance镜像拷贝一份到compute节点（？代码还没有确定，实际测试如此）
检查对应glance镜像是否存在：qemu-img info /opt/stack/data/nova/instances/_base/xxxxxxxx，
然后创建快照：qemu-img create -f qcow2 -o backing_file=/opt/stack/data/nova/instances/_base/xxxx  /opt/stack/data/nova/instances/yyyyy/disk
	8. nova.virt.libvirt.driver.LibvirtDriver#to_xml  创建xml
	9. nova.virt.libvirt.driver.LibvirtDriver#_create_domain_and_network 创建网络和VM


nova-cell：
api cell处理流程：
api cell对应的compute_api_class处理类为nova.compute. cells_api.Compute CellsAPI，该类为非api cell对应的处理类nova.compute.api.API类的子类。
该子类并没有重载父类的处理list VM的方法get_all，


子cell向父cell同步VM信息：

	1. nova.cells.manager.CellsManager#_heal_instances
	2. nova.cells.manager.CellsManager#_sync_instance
	3. nova.cells.manager.CellsManager#instance_update_at_top
	4. nova.cells.messaging.MessageRunner#instance_update_at_top
	5. nova.cells.messaging._BroadcastMessage#process
