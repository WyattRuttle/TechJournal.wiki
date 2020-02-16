# Install Docker on Ubuntu
1. Update existing list of packages
* sudo apt update
2. Install prerequisites
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
3. Add the GPG key for the official Docker repository to your system
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
4. Add the Docker repository to APT sources
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
5. Update the package database with the Docker packages from the newly added repo
* sudo apt update
* apt-cache policy docker-ce
6. Install Docker
* sudo apt install docker-ce
* sudo systemctl status docker