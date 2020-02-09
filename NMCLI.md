# CONFIGURING IP NETWORKING WITH NMCLI
## USES
* The nmcli utility can be used by both users and scripts for controlling NetworkManager:
* * For servers, headless machines, and terminals, nmcli can be used to control NetworkManager directly, without GUI, including creating, editing, starting and stopping network connections and viewing network status.
* * For scripts, nmcli supports a terse output format which is better suited for script processing. It is a way to integrate network configuration instead of managing network connections manually.
## Format
* nmcli [OPTIONS] OBJECT { COMMAND | help }
* ipaddr is the static IP we assign to our profile
## Example
*  nmcli con mod enp0s3 ipv4.addresses 192.168.1.4/24
*  nmcli con mod enp0s3 ipv4.dns "8.8.8.8"

