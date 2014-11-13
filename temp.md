2014-11-13 23:47:59.627 DEBUG ironicclient.common.http [req-b24abfe6-68f3-45ea-94e2-635541d31913 admin admin] curl -i -X PATCH -H 'X-Auth-Token: f7970b2be4b0468aabf57d95ff2c5279' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'User-Agent: python-ironicclient' -d '[{"path": "/instance_info/image_source", "value": "2515bb30-c1d9-4acb-b04f-b7a5263e8aac", "op": "add"}, {"path": "/instance_info/root_gb", "value": "50", "op": "add"}, {"path": "/instance_info/swap_mb", "value": "0", "op": "add"}, {"path": "/instance_uuid", "value": "7bbb20ac-ec53-4375-b87f-2b15c9f8fe03", "op": "add"}]' http://186.100.11.31:6385/v1/v1/nodes/a2ca0cd9-b37d-43b6-9ff7-e1f2afdf3070 from (pid=14830) log_curl_request /opt/stack/python-ironicclient/ironicclient/common/http.py:105
2014-11-13 23:47:59.720 AUDIT nova.compute.resource_tracker [-] Total physical ram (MB): 1024, total allocated virtual ram (MB): 1024
2014-11-13 23:47:59.721 AUDIT nova.compute.resource_tracker [-] Free disk (GB): 0
2014-11-13 23:47:59.722 AUDIT nova.compute.resource_tracker [-] Total usable vcpus: 2, total allocated vcpus: 0
2014-11-13 23:47:59.723 AUDIT nova.compute.resource_tracker [-] PCI stats: []
2014-11-13 23:47:59.771 INFO nova.scheduler.client.report [-] Compute_service record updated for ('localhost.localdomain', u'a2

2014-11-13 23:47:59.648 DEBUG keystonemiddleware.auth_token [-] Removing headers from request environment: X-Service-Catalog,X-Identity-Status,X-Roles,X-Service-Roles,X-Domain-Name,X-Service-Domain-Name,X-Project-Id,X-Service-Project-Id,X-Project-Domain-Name,X-Service-Project-Domain-Name,X-User-Id,X-Service-User-Id,X-User-Name,X-Service-User-Name,X-Project-Name,X-Service-Project-Name,X-User-Domain-Id,X-Service-User-Domain-Id,X-Domain-Id,X-Service-Domain-Id,X-User-Domain-Name,X-Service-User-Domain-Name,X-Project-Domain-Id,X-Service-Project-Domain-Id,X-Role,X-User,X-Tenant-Name,X-Tenant-Id,X-Tenant from (pid=11398) _remove_auth_headers /usr/lib/python2.7/site-packages/keystonemiddleware/auth_token.py:820
2014-11-13 23:47:59.648 DEBUG keystonemiddleware.auth_token [-] Authenticating user token from (pid=11398) __call__ /usr/lib/python2.7/site-packages/keystonemiddleware/auth_token.py:748
2014-11-13 23:47:59.716 DEBUG keystonemiddleware.auth_token [-] Storing token in cache from (pid=11398) store /usr/lib/python2.7/site-packages/keystonemiddleware/auth_token.py:1724
2014-11-13 23:47:59.718 DEBUG keystonemiddleware.auth_token [-] Authenticating service token from (pid=11398) __call__ /usr/lib/python2.7/site-packages/keystonemiddleware/auth_token.py:767
2014-11-13 23:47:59.718 DEBUG keystonemiddleware.auth_token [-] Received request from user: user_id None, project_id None, roles None service: user_id None, project_id None, roles None from (pid=11398) __call__ /usr/lib/python2.7/site-packages/keystonemiddleware/auth_token.py:786
2014-11-13 23:47:59.729 DEBUG oslo.messaging._drivers.amqpdriver [-] MSG_ID is 64c1d8c6e0d4451fb2dab1ce2de5c1ac from (pid=11398) _send /usr/lib/python2.7/site-packages/oslo/messaging/_drivers/amqpdriver.py:369
2014-11-13 23:47:59.730 DEBUG oslo.messaging._drivers.amqp [-] UNIQUE_ID is b6337cbc9a0a466f90dd38ddb4b1f1ef. from (pid=11398) _add_unique_id /usr/lib/python2.7/site-packages/oslo/messaging/_drivers/amqp.py:246
2014-11-13 23:47:59.883 WARNING wsme.api [-] Client-side error: Can not change instance association while node a2ca0cd9-b37d-43b6-9ff7-e1f2afdf3070 is in power state power on.
Traceback (most recent call last):

  File "/usr/lib/python2.7/site-packages/oslo/messaging/rpc/server.py", line 139, in inner
    return func(*args, **kwargs)

  File "/opt/stack/ironic/ironic/conductor/manager.py", line 287, in update_node
    pstate=node_obj.power_state)

NodeInWrongPowerState: Can not change instance association while node a2ca0cd9-b37d-43b6-9ff7-e1f2afdf3070 is in power state power on.

186.100.11.31 - - [13/Nov/2014 23:47:59] "PATCH /v1/nodes/a2ca0cd9-b37d-43b6-9ff7-e1f2afdf3070 HTTP/1.1" 409 647




(Pdb) p patch
[{'path': '/instance_info/image_source', 'value': u'2515bb30-c1d9-4acb-b04f-b7a5263e8aac', 'op': 'add'}, {'path': '/instance_info/root_gb', 'value': u'50', 'op': 'add'}, {'path': '/instance_info/swap_mb', 'value': u'0', 'op': 'add'}, {'path': '/instance_uuid', 'value': u'573b1836-b699-4582-b318-91f5c9fa2f8b', 'op': 'add'}]


NodeInWrongPowerState