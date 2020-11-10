# Access Control List
## Create the standard ACL
### Deny 1 IP, permit all others
* Standard ACL 1-99
* `access-list 1 deny 192.168.11.0 0.0.0.255`
* `access-list 1 permit any`
### Apply the ACL to the port for inbound traffic
* `int se0/0/0`
* `ip access-group 1 in`
## Create an extended ACL
* Extended ACL 100-199
* `access-list 100 deny ip 192.168.10.0 0.0.0.255`
* `access-list 100 permit ip any any`
### Apply the ACL to the port for outbound traffic
* `int se0/0/0`
* `ip access-group 100 out`
## Remove ACLS
* From interface (`int se0/0/0`)
* `no ip access-group access-list-number in|out`
* From global config (`conf t`)
* `no access-list standard|extended access-list-number`

## Summary of how to create ACLs
1. `enable`

2. `configure terminal`

3. `ip access-list extended name`

4. `deny protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} [log]`

5. `permit protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} | object-group object-group-name} [log]`

6. `permit protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} [log]`

7. Repeat Steps 4 & 5 to specify more statements for your access list.

8. `end`

9. `show ip access-lists`