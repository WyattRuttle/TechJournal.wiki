## BGP (Border Gateway Protocol)
### Identify network with AS
* `router bgp AS_Number_for_Router`
### Identify peers
* `(config-router) neighbor ip_of_peer remote-as as-number_of_peer`
### Advertise Networks within that AS
* `network 10.10.52.0 mask 255.255.255.0`
