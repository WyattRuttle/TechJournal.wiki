### Set up DNS on Windows Server
* Open server manager dashboard → Add roles and features
* Select Installation Type → Role-based or feature-based installation
* Select destination server → Select a server from the server pool
* Select server role → DNS Server
* Add Features
* Install
### Configure Forward Lookup Zones
* right click on the hostname of your MGMT server within DNS Manager, and select the top option - "Configure a DNS Server"
  * Create a forward lookup zone
  * This server maintains the zone
  * Zone name = sec350.local
  * Create a new file with this file name
  * Do not allow dynamic updates
### Add hosts
* right-click the zone name (sec350.local)
  * New Host (A or AAA)
  * Add all of your hosts
### Reverse Lookup Zones
* Right click "Reverse lookup zones"
* new zone
* Primary zone
* IPv4 Reverse Lookup Zone
* Under "Network ID": 172.16.200.
* All other settings after this are defaults, continue to Finish
 





