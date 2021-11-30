# Pivoting
### What is pivoting?
Pivoting (also known as Island Hopping) refers to method used by penetration testers that uses compromised systems to attack other systems on the same network to avoid restrictions such as firewall configurations, which may prohibit direct access to all machines.
### Lab Premise
In this lab we set up 
### SSH single Port Forwarding
As an example, we used ssh to port forward from a previously compromised system. 
* ssh to the compromised system
* `ssh -N -L 9022:10.0.5.32:22 samwise@10.0.5.23`
* connect from the host to the target
* `ssh gandalf@127.0.0.1 -p 9022`
*  The traffic is sent through the tunnel to the pivot point and out to the target and back. This is to bypass the simple source IP filter that the targets firewall uses
### FoxyProxy
FoxyProxy is a Firefox extension which automatically switches an internet connection across one or more proxy servers based on URL patterns. Put simply, FoxyProxy automates the manual process of editing Firefox's Connection Settings dialog. Proxy server switching occurs based on the loading URL and the switching rules you define.
* For this lab we set up a SOCKS5 proxy and set the proxy IP address to the loopback address




