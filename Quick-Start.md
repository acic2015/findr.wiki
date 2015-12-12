Check if Cloud Architecture can do Docker

####Docker Installation
Docker will provide all of the framework and dependencies of this project and here are quick instructions on installation for linux users. To get more information about docker, please check [here](docker) and [here](dockercode) for the contents of our docker image.

The following code installs docker and downloads the docker image for use:
```bash
sudo apt-get update
sudo apt-get install wget
wget -qO- https://get.docker.com/ | sh
docker pull pbieberstein/acic-findr:latest
```
================================

Start google cloud instance
Install ICommands on Google instance:
- sudo yum install wget -y
- sudo yum install bzip2 -y
- mkdir ~/repos
- cd ~/repos
- wget http://www.iplantcollaborative.org/sites/default/files/irods/icommands.x86_64.tar.bz2
- 
- vi ~/.bashrc
-- add "export PATH=$HOME/library/bin:$PATH:$HOME/repos/icommands" to the bottom




Install Docker
Pull Docker image
Pull Data onto Google Instance
Run interactive Docker -v path/to/data

Install all dependencies (pull instructions from Dockerfile)