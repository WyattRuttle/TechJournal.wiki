## Commands
* Took a Wireshark capture of `tcp.port=80` and entered the command `bash -c "echo >/dev/tcp/10.0.5.20/80`
* Created a bash script to scan the open open ports on a list of hosts and export the scan to a csv `sudo bash portscanner.sh  mytargets.txt mytcpports.txt`
* `sudo nmap -Pn 10.0.5.22 -p 3389`

## Scripts Used
[Port Scanning Scripts](https://github.com/WyattRuttle/TechJournal/tree/master/portScanningScripts)
