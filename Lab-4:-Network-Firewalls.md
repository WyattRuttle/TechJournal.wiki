## VYOS Commands
### Create and link firewall zones to interfaces (eth0, eth1, eth2)
* `set zone-policy zone WAN interface eth0`
### Lock firewall down with a default drop directive and log violations of the firewall rules
* `set firewall name WAN-to-DMZ default-action drop`
* `set firewall name WAN-to-DMZ enable-default-log`
* `set zone-policy zone DMZ from WAN firewall name Wan-to-DMZ`
### Allow http traffic from the WAN to the DMZ/web01
* `set firewall name WAN-to-DMZ rule 10 action accept`
* `set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3`
* `set firewall name WAN-to-DMZ rule 10 protocol tcp`
* `set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to Web01 HTTP"`
### Explicitly tell the DMZ-to-WAN firewall to allow authorized connections initiated from the WAN back out again
* `set firewall name DMZ-to-WAN rule 1 action accept`
* `set firewall name DMZ-to-WAN rule 1 state established enable`
### Port Forwarding
* `set nat destination rule 10 description 'Port Forward: HTTP to 192.168.1.100'`
* `set nat destination rule 10 destination port '80'`
* `set nat destination rule 10 inbound-interface 'eth1'`
* `set nat destination rule 10 protocol 'tcp'`
* `set nat destination rule 10 translation address '192.168.1.100'`