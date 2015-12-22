1、安装openvswitch
2、增加ovs网桥test：ovs-vsctl add-br test
3、使用libvirt创建两个VM，虚拟网卡配置分别为：
    <interface type='bridge'>
        <source bridge='test'/>
        <mac address='00:16:4d:6d:01:01'/>
        <virtualport type='openvswitch'/>
        <model type='virtio' />
        <driver name='vhost'/>
    </interface>
与
    <interface type='bridge'>
        <source bridge='test'/>
        <mac address='00:16:4d:6d:01:02'/>
        <virtualport type='openvswitch'/>
        <model type='virtio' />
        <driver name='vhost'/>
    </interface>
4、两个VM之间通了。配置IP即可。