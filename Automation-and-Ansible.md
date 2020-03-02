# Objective
* Configure 3 machines to test Ansible in our enivronment
1. Controller (Ubuntu)
2. Ansible1 (CentOS7)
3. Ansible2 (CentOS7)
## Controller
* Create the sudo user deployer
* `adduser deployer`
* `usermod -aG sudo deployer`
## Ansible1 and Ansible2
* Create the sudo user deployer
* `adduser deployer`
* `usermod -aG wheel deployer`
## SSH on all 3 machines
* Log into the deployer user on your controller
* Create a SSH key
* `ssh-keygen -t rsa`
* Use ssh-copy-id to copy it to the target machines
* `ssh-copy-id /home/<username>/.ssh/id_rsa.pub deployer@<target machine>`
## Install Ansible on Controller
* `sudo apt-add-repository ppa:ansible/ansible`
* `sudo apt-get update`
* `sudo apt-get install sshpass ansible -y`
* `sudo apt-get install python-pip python-setuptools -y`
* `sudo pip install wheel pywinrm pywinrm[kerberos]`
## Using Ansible Galaxy for Nginx Roles
* edit inventory file and set ansible1 to nginx
* `ansible-galaxy install nginxinc.nginx`
* This is a sample playbook file for deploying the Ansible Galaxy NGINX role in a localhost and installing the open source version of NGINX as a simple web server.
* [playbook](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/nginx.yml)
* run playbook
* `ansible-playbook -i inventory.txt roles/nginx.yml`
## Ansible Windows Automation
* Get PowerShell script
* `wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`
* Unblock file
* `Unblock-File .\ansible.ps1`
* Run script (Verbose since some VM's are already prepared for Ansible)
* `.\ansible.ps1 -Verbose`
* Create an inventory.txt file
* `sudo nano inventory.txt`
`[windows]`
`<windows hostname>`
`[windows:vars]`
`ansible_user:<user that is Admin on target machine>`
`ansible_connection=winrm`
`ansible_winrm_server_cert_validation=ignore`
`ansible_winrm_transport=ntlm`
`ansible_winrm_port=5986`

* Ping the host 
* `ansible windows -i inventory.txt -m win_ping --ask-pass`
* Enter host password
### Install programs
* Create playbook
* `sudo nano windows_software.yml'
* [Playbook](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/windows_software.yml)
