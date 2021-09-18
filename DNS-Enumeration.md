## Commands
* use -sL (list targets) while specifying a dns server
  * `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "local"` 
* Extract hostnames and IP Addresses from Zone Transfer file. 
  * `cat zt.txt | grep '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}'| awk {'print $1","$5'} | grep -v ";"`
## Scripts
* [DNS Resolver](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/Lab3Sec335/dns-resolver.sh)
* [Port Scanner](https://raw.githubusercontent.com/WyattRuttle/TechJournal/master/Lab3Sec335/portscanner3.sh)