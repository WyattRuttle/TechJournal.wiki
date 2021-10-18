### What is a proxy server?
A proxy server provides a gateway between users and the internet. It is a server, referred to as an “intermediary” because it goes between end-users and the web pages they visit online. Proxy servers act as a valuable layer of security. They can be used as web filters, firewalls, and a way to protect your computer from threats on the internet. For this lab I used a service called squid proxy. 
### Squid Proxy
* Update server
> * `sudo yum update -y`
* Install squid
> * `sudo yum -y install squid`
* Start and enable squid
> * `sudo systemctl start squid`
> * `sudo systemctl enable squid`
* Check the status of squid server
> * `sudo systemctl status squid`
Configure Squid proxy service
> * `sudo nano /etc/squid/squid.conf`
* add a source IP range with an ACL
> * `acl localnet src 110.220.330.0/24`
* Restart squid
> * `sudo systemctl restart squid`
* Allow squid service through firewall
> * `sudo firewall-cmd --zone=public --add-service=squid --permanent`


