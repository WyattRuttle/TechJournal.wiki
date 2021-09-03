## Linux
### Setting hostname
* `$ hostname NEW_HOSTNAME`
* `$ sudo hostnamectl set-hostname NEW_HOSTNAME`
### Create sudo user in Linux
* `adduser username`
* `usermod -aG sudo username`
* `su - username`
### Assigning static IPs in Linux
* `nmtui`
* Make sure to change IPv4 conf to manual
* enter information as you see fit
* Or you can edit the conf with vi or nano
* `vi /etc/sysconfig/network-scripts/ifcfg-enp0s3`
### Set up Firewall
* `# firewall-cmd --state`
* `# firewall-cmd --permanent --add-port=80/tcp`
* `# firewall-cmd --reload`
### Set up HTTPD/Apache
* `sudo yum install httpd`
* `sudo systemctl enable httpd`
* `sudo systemctl start httpd`
* `# firewall-cmd --list-services`