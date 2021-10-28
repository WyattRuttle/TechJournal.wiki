# Weevely
Weevely is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell to manage legit web accounts, even free hosted ones.
## Set Up
Weevely is straight forward and only shows three arguments in the help menu (-h)
* terminal
  * Run terminal or command on the target
  * `weevely <URL> <password> [cmd]`
* session
  * Recover an existing session
  * `weevely session <path> [cmd]`
* generate
  * Generate new agent
  * `weevely generate <password> <path>`
## This lab
In this lab I did the following to create a Weevely PHP web shell:
1. Created a php agent
2. 

