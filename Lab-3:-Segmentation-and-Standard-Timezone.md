## Lab Premise
In this Lab, I segmented the network by adding a management network (MGMT). The management network has its own firewall, a windows server, and the log server got moved from DMZ to MGMT. To make sure all the logs work properly, I changed all of the servers to use UTC as their timezone. 
### Segmentation
Segmenting (zoning) a network is a great way to increase security. If an intruder gains access to your internal network, segmentation makes it much more difficult for an attacker to carry out their attack across the entire network. It slows down the speed of an attack as well as obfuscates the network infrastructure. 
### Change Timezone
* Check timezone: `date`
* Set timezone: `sudo timedatectl set-timezone UTC`
* restart rsyslog `systemctl restart rsyslog.service`


