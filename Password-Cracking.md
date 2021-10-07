## Background
At this point, we have the credentials for a user in the sudoer group that can SSH into the server. 
### Getting the hashes
* dump the last 3 entries in /etc/passwd file to the terminal using cat
  * `cat /etc/passwd | tail -n 3`
* As root, dump the last 3 entries in the /etc/shadow file to the terminal using cat
  * `cat /etc/shadow | tail -n 3`
