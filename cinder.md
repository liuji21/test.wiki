cinder-api启动流程：

	1. bin.cinder-api#__main__
	2. cinder.service.WSGIService#__init__  

		1. cinder.wsgi.Loader#__init__   初始化wsgi加载，对应的paste.deploy文件为config文件中的api_paste_config参数，默认值为api-paste.ini
		2. cinder.wsgi.Loader#load_app  实际加载wsgi的deploy文件
		3. cinder.wsgi.Server#__init__  根据配置文件中的IP、端口配置，初始化Server

	3. bin.cinder-api#serve 

		1. cinder.service.Launcher#__init__   初始化Launcher
		2. cinder.service.Launcher#launch_server 加载启动Server


api-paste.ini解析过程：

[composite:osapi_volume]
use = call:cinder.api:root_app_factory
/: apiversions
/v1: openstack_volume_api_v1
/v2: openstack_volume_api_v2

[composite:openstack_volume_api_v1]
use = call:cinder.api.middleware.auth:pipeline_factory
noauth = faultwrap sizelimit noauth apiv1
keystone = faultwrap sizelimit authtoken keystonecontext apiv1
keystone_nolimit = faultwrap sizelimit authtoken keystonecontext apiv1

[filter:faultwrap]
paste.filter_factory = cinder.api.middleware.fault:FaultWrapper.factory

[filter:noauth]
paste.filter_factory = cinder.api.middleware.auth:NoAuthMiddleware.factory

[filter:sizelimit]
paste.filter_factory = cinder.api.middleware.sizelimit:RequestBodySizeLimiter.factory

[app:apiv1]
paste.app_factory = cinder.api.v1.router:APIRouter.factory

	1. cinder.wsgi.Loader#load_app    加载api-paste.ini使用的name为osapi_volume，对应上述配置文件中的[composite:osapi_volume]
	2. 调用cinder.api.__init__:root_app_factory  该函数只是判断config文件是否disable v1或v2接口，如果disable，就不加载。
	3. 由于/v1: openstack_volume_api_v1，继续处理[composite:openstack_volume_api_v1]  （由于主流使用v1接口，所以以v1接口为例）
	4. 调用cinder.api.middleware.auth:pipeline_factory     该函数判断config文件的auth_strategy参数获得鉴权策略，默认为noauth不鉴权。接着回根据config文件的api_rate_limit参数判断是否需要对api处理进行流控。
	5. 按照faultwrap sizelimit noauth apiv1的顺序调用各个函数进行处理。最终调用的：
	6. cinder.api.openstack.APIRouter#factory 该函数为cinder.api.v1.router:APIRouter.factory的父类中的未被重载的函数。
	7. cinder.api.openstack.APIRouter#__init__    将子类cinder.api.v1.router:APIRouter中的ExtensionManager赋给ext_mgr。并将ext_mgr作为参数分别调用
	8. ？？？？？未完待续


创建volume：

cinder-api的处理：

	1. api处理
	2. cinder.api.v1.volumes.VolumeController#create  调用CONF.volume_api_class参数指定的volume_api类（默认为cinder.volume.api.API）的create函数
	3. cinder.volume.api.API#create
	4. cinder.volume.flows.create_volume.__init__:get_api_flow  获得创建volume的Task Flow。每一步操作封装在Task类中，每个Task又分装为一个Runner。Runner保存在Flow对象的_runners参数中。
	5. cinder.taskflow.patterns.linear_flow.Flow#run   

		1. 使用内置函数run_it执行各个Runner。
		2. cinder.taskflow.utils.Runner#__call__   函数中会将之前所有Task执行结果中有用的数据（
通过Runner和Task的providers参数的update来确定哪些为有用的参数)封装为入参，调用执行Task的__call__函数。

			1. cinder.volume.flows.base.InjectTask#__call__  为后续Task封装Key/Value参数
			2. cinder.volume.flows.create_volume.ExtractVolumeRequestTask#__call__   参数抽取和判断
			3. cinder.volume.flows.create_volume.QuotaReserveTask#__call__    预留存储份额
			4. cinder.volume.flows.create_volume.EntryCreateTask#__call__  记录数据库
			5. cinder.volume.flows.create_volume.QuotaCommitTask#__call__    提交份额
			6. cinder.volume.flows.create_volume.VolumeCastTask#__call__   准备向后续schedule模块发送消息


	6. cinder.volume.flows.create_volume.VolumeCastTask#_cast_create_volume    如果从通过快照创建卷并且snapshot_same_host=true，将消息直接发给快照所在的volume节点；否则将消息发给schedule进程。（如下以后者举例）
	7. cinder.scheduler.rpcapi.SchedulerAPI#create_volume    发送消息给schedule

cinder-schedule的处理：

	1. cinder.scheduler.manager.SchedulerManager#create_volume
	2. cinder.volume.flows.create_volume.__init__:get_scheduler_flow  TaskFlow处理方式同cinder-api的get_api_flow  
	3. cinder.taskflow.patterns.linear_flow.Flow#run

		1. cinder.volume.flows.base.InjectTask#__call__
		2. cinder.volume.flows.create_volume.ExtractSchedulerSpecTask#__init__
		3. cinder.volume.flows.create_volume.__init__.py:schedule_create_volume    调用CONF.scheduler_driver定义的driver的schedule_create_volume函数
		4. cinder.scheduler.filter_scheduler.FilterScheduler#schedule_create_volume  

			1. cinder.scheduler.filter_scheduler.FilterScheduler#_schedule   选择volume节点。处理类似nova创建VM的流程中的对应处理
			2. cinder.scheduler.driver.py:volume_update_db   更新数据库中volume对应host数据
			3. cinder.volume.rpcapi.VolumeAPI#create_volume   给volume节点发送消息



cinder-volume的处理：

	1. cinder.volume.manager.VolumeManager#create_volume
	2. cinder.volume.flows.create_volume.__init__:get_manager_flow   TaskFlow处理方式同cinder-api的get_api_flow  

		1. cinder.volume.flows.base.InjectTask#__call__




其它：
cinder-api处理限速流控：配置文件中的api_rate_limit
