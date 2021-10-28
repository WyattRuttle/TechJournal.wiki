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
# Reflection
This lab was a great lesson on being stealthy when uploading a PHP web shell. Weevely is a phenomenal tool that creates a PHP agent with a very small footprint. Weevely simulates a telnet-like connection so that it is more likely to go unnoticed. During the lab I ran a Wireshark capture against the TCP stream of Weevely to see what was going on. As it promises, the entire TCP stream was encoded and could not be read by the naked eye. 

