  1 heat_template_version: 2013-05-23
  2 
  3 description: Simple template to deploy a single compute instance
  4 
  5 resources:
  6     my_instance:
  7         type: OS::Nova::Server
  8         properties:
  9             key_name: heat_key
 10             image: cirros-0.3.1-x86_64-uec
 11             flavor: m1.tiny