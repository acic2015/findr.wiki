### Start google cloud instance
> **Note:** 
> Refer to https://cloud.google.com/docs/ for instructions on setting up an instance
> We used Computing Instance with 8CPU and 52GB RAM and 100GB SSD Storage


Install iCommands on Google instance:
```bash
$ sudo yum install wget -y
$ sudo yum install bzip2 -y
$ mkdir ~/repos
$ cd ~/repos
$ wget http://www.iplantcollaborative.org/sites/default/files/irods/icommands.x86_64.tar.bz2
$ tar xfvj icommands.x86_64.tar.bz2
```
> **Set Path:** Add path to icommands

```bash
$ vi ~/.bashrc
$ # add "export PATH=$HOME/library/bin:$PATH:$HOME/repos/icommands" to the bottom
$ # source ~/.bashrc
```

> **Note:** 
> Follow instructions at https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands to set up IRods
> - We are connecting to iPlant in this example:

```bash
$ iinit
$ # data.iplantcollaborative.org
$ # 1247
$ # username
$ # iplant
$ # Password
```

####Docker Installation
> **Note:** Docker will provide all of the framework and dependencies of this project and here are quick instructions on installation for linux users. To get more information about docker, please check [here](docker) and [here](dockercode) for the contents of our docker image.


The following code installs docker and downloads the docker image for use:
```bash
sudo apt-get update
sudo apt-get install wget
wget -qO- https://get.docker.com/ | sh
docker pull pbieberstein/acic-findr:latest
```


Pull Data onto Google Instance
Run interactive Docker -v path/to/data

Install all dependencies (pull instructions from Dockerfile)