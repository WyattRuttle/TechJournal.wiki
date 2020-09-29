#  Configure the DHCP Server
1. Services tab
2. Enable DHCP
3. Change the Start Address of serverPool to 100 in the last octet
4. serverPool cannot be removed - used to manage server vlan
5. create pool for each VLAN
6. `ipconfig /renew` to request IP from DHCP
7. Add helper address to core switches
> 1. `config t`
> 2. `interface vlan [Number]`
> 3. `ip helper-address [IP Address]`
8. Go into the configuration on client workstations
9. Change from static IP to DHCP
