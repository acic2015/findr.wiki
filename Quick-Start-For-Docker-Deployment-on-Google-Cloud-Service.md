####Video Tutorial
Disclaimer: You will still need to have this page open to copy the file directories.

[Findr tutorial for docker deployment on google cloud](https://www.youtube.com/watch?v=KpsEzRwJhwY&feature=youtu.be)

#### Creating a Google Cloud Instance
* Log into your Google Cloud account.
* In the top left, Click the menu button and select "Compute Engine"
* Click "Create Instance"
  * Name: whatever
  * Zone: us-central
  * CPU: 8 cores 52GB memory 2 virtual CPUs
  * Operating System: 
    * CentOS 7.1.1503
    * SSD Persistent Disk - 100GB
* Click Create at the bottom of the screen
* At the bottom right of the VM's status screen, click the SSH button

#### Start google cloud instance
> **Note:** 
> Refer to https://cloud.google.com/docs/ for additional instructions on setting up an instance
> We used a Computing Instance with 8CPU and 52GB RAM and 100GB SSD Storage
> with CentOS 7


#### Install iCommands on Google instance:
```bash
$ sudo yum update
$ sudo yum install wget -y
$ sudo yum install bzip2 -y
$ mkdir ~/repos
$ cd ~/repos
$ wget http://www.iplantcollaborative.org/sites/default/files/irods/icommands.x86_64.tar.bz2
$ tar xfvj icommands.x86_64.tar.bz2
```
> **Set Path:** Add path to icommands

```bash
$ echo 'export PATH=$PATH:~/repos/icommands' >> ~/.bashrc
$ source ~/.bashrc
```

#### Initialize iRods for iPlant Datastore
> **Note:** 
> Follow instructions at https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands to set up IRods
> - We are connecting to iPlant in this example:

```bash
$ iinit
$ # data.iplantcollaborative.org
$ # 1247
$ # <username>
$ # iplant
$ # <password>
```

#### Docker Installation
> **Note:** Docker will provide all of the framework and dependencies of this project and here are quick instructions on installation for linux users. To get more information about docker, please check [here](https://github.com/acic2015/findr/wiki/What-is-Docker%3F) and [here](https://hub.docker.com/r/pbieberstein/acic-findr/~/dockerfile/) for the contents of our docker image.
> Refer to https://docs.docker.com/engine/installation/centos/ for any troubleshooting

```bash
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
$ sudo docker pull pbieberstein/acic-findr
```

#### Get Data
>**Note:** for this tutorial we used the klipReduce test dataset


* For klipReduce test use
    * /iplant/home/asherkhb/client_data/fp1
* For findr.py test use
    * /iplant/home/jrmales/AppCIConcepts/Data/VisAO/visao_20141103_04/bPic_zp_sat_001
* Full raw data set
    * /iplant/home/jrmales/AppCIConcepts/Data/VisAO/visao_20141103_04

```bash
mkdir ~/data
iget -r -T -v path/to/iPlant/DataDirectory ~/data
```

#### Start Docker and attach volume
> **NOTE:** This attaches the data that was downloaded from IRODs to the root directory of your machine

```bash
# sudo docker run -it -v </path/in/instance>:</path/in/docker/> docker/image:latest
$ sudo docker run -it -v ~/data:/data pbieberstein/acic-findr:latest
$ mkdir /data/klipreduce 
```
> This will attach the volume to /data/ inside the docker image

>**NOTE:** It is recomended that once you start your docker that you enter the directory that contains FINDR and perform a  pull to obtain the latest working version of findr. 
> ```bash
>$cd ~/repos/findr/ && git pull
>```


### Workqueue Mode 
> TODO

#### Test Out Klipreduce with sample data set (pre-processed)
> Download klipreduce inputs from the git repo
>   * https://github.com/pbieberstein/ACIC-findr.git
> Or download it from irods 
>   * /iplant/home/jrmales/AppCIConcepts/klipReduce_test
>  For the following example the git repo is used but the process for using IRODS is the same as seen above. 

```bash
$ cd /root/
$ git clone https://github.com/pbieberstein/ACIC-findr.git
$ cd /root/ACIC-findr/test_files
$ vi output_92.01000.conf
# Edit the following paths in the configuration file:
# directory=/path/to/data
# outputFile=/path/to/output_92.01000.fits
# qualityFile=/path/to/pre_file_strehl.txt
# maskFile=/path/to/bpicb_20141103_04_mask_256.fits
# fakeFileName=/path/to/bpicb_zp_20151103_04_to_be_scaled_by_strehl.fits
# fakeScaleFileName=/path/to/pre_file_strehl.txt
```
>> If you're following this tutorial it will be:
>>```bash
# directory=/data/fp1
# outputFile=/root/ACIC-findr/test_files/output_92.01000.fits
# qualityFile=/root/ACIC-findr/test_files/pre_file_strehl.txt
# maskFile=/root/ACIC-findr/test_files/bpicb_20141103_04_mask_256.fits
# fakeFileName=/root/ACIC-findr/test_files/bpicb_zp_20151103_04_to_be_scaled_by_strehl.fits
# fakeScaleFileName=/root/ACIC-findr/test_files/pre_file_strehl.txt
>>```



> After these paths have been edited you can run klipReduce.


```bash 
$ klipReduce -c /path/to/output_92.01000.conf 
    # Getting file list...
    # done.
    # Beginning
    # Thresholding  . . .
    # Done.  Selected 1229 out of 1229
    # 138 138
    # starting regions 1
    # beginning worker
    ...
```




#### *STILL TO BE DONE*
- pre-process raw data in docker
- figure out where output should go
    * for raw data output and fitscent output 
- figure out workqueue mode


### Pre-processing Raw Data
> Mount Data to the docker to be pre-processed as been about. This will place the raw data into the /root/data directory in docker.
> In docker move to the location of the findr suite /root/repos/findr and execute the following:

```bash
$ python findr.py /path/to/data /path/to/sample.cfg
```