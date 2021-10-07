## Background
At this point, we have the credentials for a user in the sudoer group that can SSH into the server. 
### Getting the hashes
* dump the last 3 entries in /etc/passwd file to the terminal using cat
  * `cat /etc/passwd | tail -n 3`
* As root, dump the last 3 entries in the /etc/shadow file to the terminal using cat
  * `cat /etc/shadow | tail -n 3`
### Understanding the hashes
Shadow works in this format:
* $id$salt$hashed

The first field is a numerical number that tell's you the hashing algorithm that's being used.
* $1 = MD5 hashing algorithm.
* $2 =Blowfish Algorithm is in use.
* $2a=eksblowfish Algorithm
* $5 =SHA-256 Algorithm
* $6 =SHA-512 Algorithm

### Using John the Ripper to crack the hashes


