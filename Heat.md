支持的Action有：'CREATE', 'DELETE', 'UPDATE', 'ROLLBACK', 'SUSPEND','RESUME', 'ADOPT'

Template中的sections支持：'AWSTemplateFormatVersion', 'Description', 'Mappings', 'Parameters', 'Resources', 'Outputs'

heat_template_version: 2013-05-23
description:
  # a description of the template
parameter_groups:
  # a declaration of input parameter groups and order
parameters:
  # declaration of input parameters
resources:
  # declaration of template resources
outputs:
  # declaration of output parameters


	1. heat.engine.service.EngineService#create_stack
	2. heat.engine.service.EngineService#create_stack#_stack_create
	3. heat.engine.parser.Stack#create
	4. heat.engine.scheduler.TaskRunner#__call__
	5. heat.engine.scheduler.TaskRunner#start
	6. heat.engine.parser.Stack#stack_task
	7. heat.engine.scheduler.DependencyTaskGroup#__call__


heat的plug-in指的是heat-engine针对Resource的插件。
heat.conf配置文件中的plugin_dirs定义了搜索插件的目录位置。

定义资源：

用户自定义heat.engine.resource.Resource的子类，例如MyResource


定义资源的Properties：

properties_schema
    properties_schema = {
        PROPERTIES_NAME_1: properties.Schema(
            ....
        ),
        PROPERTIES_NAME_2: properties.Schema(
            ....
        ),
        ........
    }
heat.engine.constraints.Schema#TYPES定义的'Integer', 'String', 'Number', 'Boolean', 'Map', 'List',

Property取值约束限制：
heat.engine.constraints.AllowedValues
heat.engine.constraints.AllowedPattern 
heat.engine.constraints.Length
heat.engine.constraints.Range
用户自定义heat.engine.constraints.Constraint的子类


定义资源的Attributes：

Attributes表示物力资源的运行时状态。Attributes是可选的，很多plug-in并没有定义Attributes。如果plug-in需要暴露Attributes，则要在自定义的Resource子类中定义一个字典类型的成员变量attributes_schema封装各个Attributes。
    attributes_schema = {
        Attributes_Name_1: ,Attributes_Description_1,
        Attributes_Name_2: ,Attributes_Description_2,
        ......
    }
例如：
attributes_schema = {
    "foo": _("The foo attribute"),
    "bar": _("The bar attribute"),
    "baz": _("The baz attribute")
}
一旦定义了attributes，其值需要可以被plug-in处理。方法是在自定义的Resource子类中重写_resolve_attribute函数。
def _resolve_attribute(self, name):
    # _example_get_physical_resource is just an example and is not defined
    # in the Resource class
    phys_resource = self._example_get_physical_resource()
    if phys_resource:
        if not hasattr(phys_resource, name):
                # this is usually not needed, but this is a simple example
                raise exception.InvalidTemplateAttribute(name)
        return getattr(phys_resource, name)
    return None

----------------------------------------------------
Heat向开发人员和系统管理员提供了一种简便地创建和管理一批相关的资源的方法。与AWS的CloudFormation服务类似。此外，Heat的能力还包括类似AWS的Auto Scaling功能。

一、安装
     使用devstack默认会安装heat相关服务。
     但是如果需要配合监控使用，需要增加ceilometer（devstack默认不安装）配置。

二、服务简介：

	1. heat-api
API接口服务
	2. heat-engine
核心服务。提供按照模板的编排和事件上报功能。
	3. heat-api-cfn
AWS CloudFormation兼容API接口服务
	4. heat-api-cloudwatch
类似AWS CloudWatch的API接口服务。H版本已经基本废弃不用了。使用Ceilometer代替它。

三、


