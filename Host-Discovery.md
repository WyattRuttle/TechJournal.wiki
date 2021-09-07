## Commands
* ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt\
  * `#!/bin/bash`
  * `for i in $(seq 2 50); do ping 10.0.5.$i -c1 & done | grep -o "from 10.0.5.*" | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' > sweep.txt`
* Fping ip's in the range of 10.0.5.2 - 10.0.5.50 and outputs the list of ip addresses to sweep.txt
  * `fping -g -a -q 10.0.5.0/24 > sweep.txt`
* conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt
  * `#!/bin/bash`
  * `sudo nmap -sn 10.0.5.2-50 | awk '/is up/ {print up}; {gsub (/\(|\)/,""); up = $NF}' > sweep.txt`
  *  or
  * `sudo nmap -sn 10.0.5.2-50 | grep -o "10.0.5.*" > sweep.txt`
## Reflection
* We enumerated the hosts in our target network (10.0.5.0/24) by using various techniques. We began by using living off the land techniques (LOFL) and then started using tools.
* LOFL is named off the nature way of life, living by eating the food produced by the land. In cybersecurity, this means using legitimate programs (often pre installed) to perform the attack. Using pre installed software is easier and lessens the likeliness that the process will be flagged as suspicious.
* The tools we used in this lab are Wireshark, nmap, and fping (ICMP echo request)


