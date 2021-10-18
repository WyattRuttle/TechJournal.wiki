### Set up DNS on Windows Server
* Open server manager dashboard → Add roles and features
* Select Installation Type → Role-based or feature-based installation
* Select destination server → Select a server from the server pool
* Select server role → DNS Server
* Add Features
* Install
### Configure Forward Lookup Zones
* right click on the hostname of your MGMT server within DNS Manager, and select the top option - "Configure a DNS Server"
The following are the steps through the wizard. After each selection press "Next" to continue
  * Create a forward lookup zone
  * This server maintains the zone
  * Zone name = sec350.local
  * Create a new file with this file name
  * Do not allow dynamic updates
  * Yes, it should forward... + add ip of fw01/edge01 LAN interface (172.16.150.2) -- hit next then finish





