# Netplan Ubuntu Steps
1. First Find the active network interfaces that I want to configure 
* ip a
2. Open the default config for netplan
*  ls /etc/netplan/
3. Edit the file
*  sudo nano /etc/netplan/*.yaml
4. Update and save the file
5. Test configuration
* sudo netplan try
6. Apply the configuration
*  sudo netplan apply
7. Restart network service
*  sudo systemctl restart network-manager
8. Verify IP
* ip a