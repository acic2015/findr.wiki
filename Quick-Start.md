####Docker Installation
Docker will provide all of the framework and dependencies of this project and here are quick instructions on installation for linux users. To get more information about docker, please check [here](docker) and [here](dockercode) for the contents of our docker image.

The following code installs docker and downloads the docker image for use:
```bash
sudo apt-get update
sudo apt-get install wget
wget -qO- https://get.docker.com/ | sh
docker pull pbieberstein/acic-findr
```
Give me an hour or so to get it working on a cloud server before continuing

