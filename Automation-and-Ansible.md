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


