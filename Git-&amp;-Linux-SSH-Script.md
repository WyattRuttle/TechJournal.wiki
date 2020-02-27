# Objective
* Use git to upload files to a remote repository
* Create a script to enable passwordless SSH into a remote host 
## Git Repo
* your local repository consists of three "trees" maintained by git
1. Working Directory which holds the actual files
2. Index which acts as a staging area
3. HEAD which points to the last commit made
## Git Commands
### Git Clone
* copies the remote repository to the machine
* creates local repository
* `git clone <github url>`
### Git Pull
* Pulls the remote repository to sync it with the local repository
* `git pull <github url>`
### Git Add
* Adds the edited files to the commit
* `git add <file>`
### Git Commit
* Commits file to be pushed
* Used for organizational purposes, here you can append a message of why the file is being committed
* `git commit -m "<message>"`
### Git Push
* Updates/"Pushes" files to remote repository
* Opposite of pull: Syncs up the remote repository with the local repository
* `git push`

