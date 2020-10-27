## OSPF (Open Shortest Path First)
* `router OSPF (pool number)`
> * This enters OSPF editing mode
* `network (Network ID) (wildcard address) area 0`
> * This indicates what networks are directly connected to the router
> * Wildcard address is opposite of Subnet address (255.255.255.0 -> 0.0.0.255)
> * area 0 means they are direct neighbors

## OSPF Authentication
### Router 1 config
* `R1(config)#interface fastEthernet 0/0`
* `R1(config-if)#ip ospf message-digest-key 1 md5 MYPASS`
* `R1(config-if)#ip ospf authentication message-digest`
### Router 3 config
* `R2(config)#interface fastEthernet 0/0`
* `R2(config-if)#ip ospf message-digest-key 1 md5 MYPASS`
* `R2(config-if)#ip ospf authentication message-digest`