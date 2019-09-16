* This lab's objective was to configure CentOS
## Set host name and IP address:
1. See if IP address is already assigned via DHCP
2. Find interface name
3. Open /etc/sysconfig/network-scripts 
4. Open ifcfg-devicename
5. To create static IP change the following values in the previous directory: BOOTPROTO=none, ONBOOT=yes, IPADDR=10.0.5.200, PREFIX=24, GATEWAY=10.0.5.2, DNS1=10.0.5.5, DOMAIN=example.local
6. Restart the network
