## Docker Architecture

When a developer creates a Dockerfile it is used to create a docker image.  A docker image is a template to create a docker container

![](images/docker-architecture.png)

1. Dockerfile builds a docker image using 'docker build' command
2. A Docker Container is created using the 'docker run' command
3. Push the docker image to a repository like DockerHub or artifactory
4. A docker pull from docker hub can be use to obtain the docker image in and environment to run the container using docker run 

## Docker vs VM
* Docker is extremely light weight compared to Virtual Machines because they don't need a guest operating system
![](images/dockerfile-2.png)

## Docker File Template to Create Docker Image
![](images/dockerfile-3.png)