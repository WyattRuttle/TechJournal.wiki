## Commands
* use -sL (list targets) while specifying a dns server
  * `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local"` 
* Extract hostnames and IP Addresses from Zone Transfer file. 
  * `cat zt.txt | grep '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}'| awk {'print $1","$5'} | grep -v ";"`

## Scripts
* [DNS Resolver](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/Lab3Sec335/dns-resolver.sh)
* [Port Scanner](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/Lab3Sec335/portscanner3.sh)
* [NMAP DNS](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/Lab3Sec335/nmapDNS.sh)
## Reflection
This lab was to practice creating scripts and parsing files for DNS Enumeration. First, we wrote a bash script to scan TCP ports associated with our DNS server (see 'port scanner' above). After we created a bash script that takes a network prefix and a specific DNS server in which to perform a nslookup. The script resolves all the DNS Servers within a range of IP Addresses. Later we practiced reverse lookup with nmap and I wrote script (could've been a one liner) to skip host discover, only report open ports, scan only one tcp port, create a grepable output, and send the results to a text file. 