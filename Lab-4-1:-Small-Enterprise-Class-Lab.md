# DHCP
* `Router: enable`
* `Router# config terminal`
* `Router(config)# interface fa0/0`
* `Router(config-if)# ip address 10.10.0.1 255.255.255.0`
* `Router(config-if)# ip helper-address 192.168.1.10`
* `Router(config-if)# no shutdown`
* `Router(config-if)# exit`
* `Router(config)# interface fa1/0`
* `Router(config-if)# ip address 192.168.1.1 255.255.255.0`
* `Router(config-if)# ip helper-address 192.168.1.10`
* `Router(config-if)# no shutdown`
* `Router(config-if)# end`
* `Router# copy run start`
# DNS
* Open generic server
* Enable DNS
* Input info
* Open clients IP config
* Enable DHCP
* ipconfig /renew
* type IP of dns in browser to check if working