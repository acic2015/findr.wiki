#### Start google cloud instance
> **Note:** 
> Refer to https://cloud.google.com/docs/ for instructions on setting up an instance
> We used Computing Instance with 8CPU and 52GB RAM and 100GB SSD Storage
> We used CentOS 7


#### Install iCommands on Google instance:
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
$ echo 'export PATH=$PATH:~/repos/icommands' >> .bashrc
$ # source ~/.bashrc
```

#### Install iRods for fast data sharing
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

#### Docker Installation
> **Note:** Docker will provide all of the framework and dependencies of this project and here are quick instructions on installation for linux users. To get more information about docker, please check [here](docker) and [here](dockercode) for the contents of our docker image.
> Refer to https://docs.docker.com/engine/installation/centos/ for any troubleshooting

```bash
$ sudo yum update
$ sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/$releasever/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
$ sudo yum install docker-engine -y
$ sudo service docker start
$ sudo pull pbieberstein/acic-findr
```

#### Get Data

```bash
iget -r -T -v path/to/iPlant/DataDirectory ~/
```


### *STILL TO BE DONE*
- Pull Data onto Google Instance
- Run interactive Docker -v path/to/data

Install all dependencies (pull instructions from Dockerfile)