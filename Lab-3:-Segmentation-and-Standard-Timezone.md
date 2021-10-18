## Lab Premise
In this Lab, I segmented the network by adding a management network (MGMT). The management network has its own firewall, a windows server, and the log server got moved from DMZ to MGMT. To make sure all the logs work properly, I changed all of the servers to use UTC as their timezone. 
### Change Timezone
* Check timezone: `date`
* Set timezone: `sudo timedatectl set-timezone UTC`
* restart rsyslog `systemctl restart rsyslog.service`


