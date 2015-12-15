###What is Docker?
![http://blog.docker.com/wp-content/uploads/2013/08/KuDr42X_ITXghJhSInDZekNEF0jLt3NeVxtRye3tqco.png](http://blog.docker.com/wp-content/uploads/2013/08/KuDr42X_ITXghJhSInDZekNEF0jLt3NeVxtRye3tqco.png)

Docker is a container-based technology that simplifies the development process. What it does is essentially, it wraps up an application in everything it needs to run, whether that be dependencies, operating systems, system libraries, and etc. allowing the application to be run just about anywhere.

###Why use Docker?
-	no dependency hell!
-	Fast and lightweight
-	portable
-	no operating system to worry about


###Key terms:


- Docker Image: Holds the environment and application (findr and all of its dependencies).
- Docker Container: Created from the docker image. This is the environment in which the application is run in.

###Installation:
Installing docker is easy, visit https://docs.docker.com/engine/installation/ for instructions on how to install docker on your operating system.

###Docker Visualization: 

1.	On a machine with docker already installed, a docker image or docker file can be pulled from a docker registry (ex: github, hub.docker). This installs the image onto the machine. 
2.	The user can then run the image, which creates a container of that selected image.
3.	Within that container, the user can run the application.
4.	The user can then commit that container to a docker image if they wish for that container to be a new base image.
5.	The user can also push an image to the docker registry so that it can be installed on other machines.
Visualization of installing Findr docker file on Google cloud
 

With Docker already installed, enter: 
 `$ sudo docker run –I –t pbieberstein/acic-findr`

Assuming the image has not already been pulled, docker will automatically pull the image from pbieberstin/acic-findr and then run the container. From then on, the necessary pre-processing, processing, main, and workqueue steps can take place. Refer to the [What is Findr](Findr) portion of the wiki to see what is included within the findr docker file.

###Useful Docker Commands:

```shell
$ docker images #lists all docker images in the repository

$ attach #attach to a running container

$ docker commit [container ID] [image name] #saves the current statelsgitdocke

$ docker run <image or imageID> #takes an image creates a container, the starts the container

$ docker start <imageID> #starts an existing container that is not running

$ docker stop <imageID> #stops a container

$ docker ps [-a include stopped containers] #lists all running containers

$ docker rm <imageID> #removes a container
```

