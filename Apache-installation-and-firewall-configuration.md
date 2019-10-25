* Install httpd package using "sudo yum install httpd"
* Start the httpd server using "Sudo service httpd start" or "systemctl start httpd"
* Open port 80/tcp permanently using "firewall-cmd --permanent --zone=public --add-port=80/tcp" 
* Open port 443/tcp permanently using "firewall-cmd --permanent --zone=public --add-port=443/tcp"
* Instead of opening ports you can open a service as well
* To do this you can use "firewall-cmd --permanent --zone=public --add-service=http"
* Access the server using a browser and entering the server name or IP address
