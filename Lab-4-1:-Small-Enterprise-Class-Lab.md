# DHCP
`RouterC # config terminal`
`RouterC(config)# interface fa0/0`
`RouterC(config-if)# ip address 10.10.0.1 255.255.255.0`
`RouterC(config-if)# ip helper-address 192.168.1.10`
`RouterC(config-if)# no shutdown`
`RouterC(config-if)# exit`
`RouterC(config)# interface fa1/0`
`RouterC(config-if)# ip address 192.168.1.1 255.255.255.0`
`RouterC(config-if)# ip helper-address 192.168.1.10`
`RouterC(config-if)# no shutdown`
`RouterC(config-if)# end`
`RouterC# copy run start`