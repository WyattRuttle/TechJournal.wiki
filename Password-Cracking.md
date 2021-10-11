## Premise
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
## Software
### Unshadow utility
Unshadow is a utility that combines passwd and shadow files. We are doing this so that we can feed the output file into John the Ripper
*  `unshadow password-file shadow-file`

### Using John the Ripper to crack the hashes
* `john unshadowFile`

When completed type:
* `john unshadowFile --show`
### Hashcat
Hashcat is a popular and effective password cracker
* run hashcat against rockyou.txt
* `hashcat -m 1800 -a 0 -o unshadowFile usersFile rockyou.txt`

## Reflection
This lab was a valuable lesson on password security. Humans are bad at making passwords. We make predictable, guessable, easy-to-remember passwords. It's important that we use password generators and store our passwords with safe tools. Utilities such as Hashcat and JTR make it super easy to crack hashes and gain access to systems.  




