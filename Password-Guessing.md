## Premise
In this lab, we exploit a server by taking an informed guess on the usernames and passwords. For this lab, all of the usernames follow a specific pattern (first.last) and the passwords are based on information in the employee's bios. We use CEWL to extract the key words from the bios, build a list, mangle is using rsmangler, and attempt login (via http-post and ssh) using hydra.
## Software
### Cewl
CeWL is a ruby app which spiders a given url to a specified depth, optionally following external links, and returns a list of words which can then be used for password crackers such as John the Ripper.
* `cewl -d 2 -m 5 -w docswords.txt https://example.com`
* In this case I'm scanning to a depth (-d) of 2 and collecting words with a minimum length (-m) of 5 and saving to a file (-w)
### RSMangler
RSMangler will take a wordlist and perform various manipulations on it similar to those done by John the Ripper with a few extras. The main new feature is permutations mode which takes each word in the list and combines it with the others to produce all possible permutations (not combinations, order matters).
* `rsmangler --file wordlist.txt -x 12 -m 9 -l -s -e -i -p -u -a > mangled.txt`
* In this example I'm using the words from 'wordlist' with --file. I'm setting the maximum (-x) to 12 and the minimum (-m) to 9.
* -l lowercase the word
* -s swaps the case of the word
* -e add 'ed' to the end of the word
* -i add 'ing' to the end of the word
* -p permutate all the words
* -u uppercase the word
### Hydra
Hydra is a parallelized login cracker that supports numerous protocols.
* `hydra -V -L Desktop/usernames.txt -P Desktop/mangledWords.txt 10.0.5.20 http-post -f -t 4`
* -v / -V / -d  verbose mode / show login+pass for each attempt / debug mode
* -f / -F   exit when a login/pass pair is found (-M: -f per host, -F global)
* -l LOGIN or -L FILE  login with LOGIN name, or load several logins from FILE
* -t TASKS  run TASKS number of connects in parallel (per host, default: 16)
## Reflection
This lab was a lot of fun. Shows how easy it is to crack a password if your password is simple and based on personal information. In the future, I'd like to learn a more subtle way of cracking a password. One where we are not sending 10's of thousands of requests. 