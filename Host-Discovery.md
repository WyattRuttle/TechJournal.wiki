## Commands
* ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt\
  * `#!/bin/bash`
  * `for i in`
* conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt
  * `#!/bin/bash`
  * `sudo nmap -sn 10.0.5.2-50 | awk '/is up/ {print up}; {gsub (/\(|\)/,""); up = $NF}' > sweep.txt`
## Reflection
* We enumerated the hosts in our target network (10.0.5.0/24) by using various techniques. We began by using living off the land techniques (LOFL) and then started using tools.


