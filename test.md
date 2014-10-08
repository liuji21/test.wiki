Hi，
I have an issue about single point of failure in OpenStack+VMware scenario. If one nova-compute or cinder-volume crush. The VCenter which connect to the nova-compute or cinder-volume will unavailable. I think we can deploy the nova-compute/cinder-volume to a VM which have the HA (High Available) capacity. What do you think about the above solution? And could you provide another solution, especially in physical deployment scenario (deploy the nova-compute/cinder-volume in a physical host)?

Thanks,

openstack-dev@lists.openstack.org