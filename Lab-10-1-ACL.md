# Access Control List
## Create the ACL
### Deny 1 IP, permit all others
* Standard ACL 1-99
* Extended ACL 100-199
* `access-list 1 deny 192.168.11.0 0.0.0.255`
* `access-list 1 permit any`

## Summary of how to create ACLs
1. `enable`

2. `configure terminal`

3. `ip access-list extended name`

4.remark remark

5. `deny protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} [log]`

6.remark remark

7. `permit protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} | object-group object-group-name} [log]`

8. `permit protocol [source source-wildcard] {any | host {address | name} {destination [destination-wildcard] {any | host {address | name} [log]`

9. Repeat Steps 4 through 7 to specify more statements for your access list.

10. `end`

11. `show ip access-lists`