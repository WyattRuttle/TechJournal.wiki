### Disable Root SSH Login
* edit /etc/ssh/sshd_config from root
* [root@root ~]# vi /etc/ssh/sshd_config
* change #PermitRootLogin yes
* change to PermitRootLogin no
* use the "i" command to enter insert mode, use "esc" to exit insert mode
* type ":" to bring cursor to bottom and "wq" to save and quit