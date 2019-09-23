### Create Users
* useradd username
* passwd username
* to do this in one command you can type "sudo useradd -m username -p PASSWORD"
### Create Groups
* sudo groupadd groupname
### Add User to Group
* usermod -a -G groupname username
* -a means we are appending the user
*  -G means we are appending the group name
* to see that it worked type grep groupname /etc/group or id
### File Permissions
* r = read permission
* w = write permission
* x = execute permission
* - = no permission
* chmod (change mode) is used to change permission
* syntax: chmod permissions filename
* permissions is replaced with "---"
* the dashes are replaced with letters for permission in the following order, rwx (read, write, execute)
* Ex: chmod -wx filename.txt



