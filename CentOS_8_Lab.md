# Lab Focus
* "Throughout your IT career, new OSs are a constant. In this challenge, you test some CentOS v8 features"
# Initial Network Configuration
* Tested out [[NMCLI]]
# Cockpit in CentOS 8
* Cockpit is a Web based server management tool available for CentOS
## Steps for installing Cockpit
* INSTALL
**  dnf install cockpit -y
* START AND ENABLE SERVICE
* * systemctl start cockpit.socket
* * systemctl enable cockpit.socket
* OPEN FIREWALL
* * firewall-cmd --permanent --add-service=cockpit
* * firewall-cmd --reload
* VERIFY 
* *  systemctl status cockpit.socket
* ACCESS
* * https://<Your-CentOS8-IP>:9090
* * Login with user admin rights
* * Update from GUI
# Join CentOS8 to AD Domain
* INSTALL REQUIRED PACKAGES
* * sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation
* VERIFY DNS TO SEE IF AD IS DISCOVERABLE
* * cat /etc/resolv.conf
* CHECK IF DOMAIN IS DISCOVERABLE
* * realm  discover example.com
* JOIN
* * realm join example.com -U Administrator
* RESTART SSSD
* sudo systemctl restart sssd
* ALLOW GROUP ACCESS
* * realm permit -g sysadmins
* GIVE SUDO ACCESS
* * sudo vi /etc/sudoers.d/domain_admins
* * %group1@example.com     ALL=(ALL)   ALL
* EDIT CONF FILE
* * vi /etc/sudoers
* * insert:
* * %Special\ AD\ Group ALL=(ALL) some_commands
* TEST SUDO ACCESS
* * su - name@domain.local
* * elevate to sudo
## ADD DASHBOARD
* INSTALL ON HOST
* * sudo yum install cockpit cockpit-dashboard
* INSTALL COCKPIT ON MACHINE THAT YOU WANT TO MANAGE
* *  sudo yum install cockpit
* *  sudo systemctl enable cockpit.socket
* *  sudo systemctl start cockpit.socket
* ADD NEW MACHINE
* * Click Dashboard on left bar
* * Click blue plus on bottom right
* * type in server ip
* * click join
# TERMS
### NMCLI
* nmcli is a command-line tool for controlling NetworkManager. Alternative to the NMTUI GUI
* SYNTAX
* * nmcli [OPTIONS...] { help | general | networking | radio | connection | device | agent | monitor } [COMMAND] [ARGUMENTS...]

### Network management
* The process of managing or administering a network of computers. This can include services such as fault analysis, provisioning of networks, maintaining quality service, and performance management. 
* We complete projects in teams in which we researched a solution and wrote about how to implement it. 
* A colleague, Amber, and I, researched and implemented CACTI on our Virtual Network
* https://docs.google.com/document/d/1PlDpQCGQo-Qaf2lecv0TKXCcV-ZN4pF_rX0Va03UoF0/edit?usp=sharing 

### SELinux
* Stands for Security-Enhanced Linux
* Linux kernel security module that is used to control access control security policies. 
* This mechanism allows users and administrators more control over access control. 







