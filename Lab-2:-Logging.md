## Lab Premise
In this lab, I configured my log01 server to store its logs in an organized manner.  I also configured web01 and fw01 to send logs associated with authentication and authorization to log01.  Then I installed and configured Splunk to consume, index, and display this data.

### Set up rsyslog
  * `nano /etc/rsyslog.conf`
*  Uncomment 'Provides UDP syslog reception'
*  Uncomment 'Provides UDP syslog reception'
* You can check to see if rsyslog is listening appropriately to these ports
  * `sudo netstat -tupan | grep 514`
* Create the following file
  * `touch /etc/rsyslog.d/sec350.conf`
* Restart syslog
  * `sudo systemctl restart syslog`
* Test with the following line
  * `logger -t test WriteAtestHere`
* Check on the other server using
  * `sudo tail /var/log/messages file`

### Set up Splunk
* wget Splunk file from our class server
* install splunk using: `rpm -ivh splunk-8.0.5.rpm`
* change directory to splunk bin `cd /opt/splunk/bin`
* start splunk `./splunk start --accept-license`
* enable splunk to boot up at start `./splunk enable boot-start`
### Allow Splunk through Firewall
* Open the webUI port 8000/tcp on firewall
### Edit Splunk settings
* Set up directory
> * Settings → Data Inputs → Files and Directories → New Local File and Directory
* Choose source
> * Operating System->linux_messages_syslog 
> * Select segment in path to be '4' and add hostname directory
> * /var/log/remote-syslog/hostname
> * Create new index called 'remote-syslog'
* Fix Splunk memory issues if they occur:
> * Settings → Server Settings → General Settings → Index settings
> * change Pause indexing to 500 (500 MB)
> * Settings → Server Control → Restart Splunk




