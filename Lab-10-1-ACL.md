# Access Control List
## Create the ACL
### Deny 1 IP, permit all others
* Standard ACL 1-99
* Extended ACL 100-199
* `access-list 1 deny 192.168.11.0 0.0.0.255`
* `access-list 1 permit any`
