This repo shows how to create a docker image, create a docker container and push the image to docker hub.

The docker image will contain a simple spring boot runnable jar 

## Steps to create and run a docker image
1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop) on your laptop
   * Docker Desktop will give you the ability to run docker commands

2. Create a simple Spring-Boot app.  
   * Refer to the [spring-boot repo](https://github.com/emacgithub/spring-boot2/wiki) to create.  We have a spring-boot app in this repo that was created using that repos documentation

3. Create and executable jar for the spring boot app. <br/>
   `./gradlew build`.  
   * Run this command in the spring boot project directory
   * This will create an executable jar file for the spring boot application in the `build/libs` folder

4. Create a [Dockerfile](https://github.com/emacgithub/docker/wiki/Dockerfile) to build an image for the spring-boot application

5. Create the docker image <br /> 
   `docker build . -t <docker id>/<image name>`<br />
   `docker build . -t nuttyoctopus/spring-boot-spring-mvc`
   * Run this command in the project folder where the Dockerfile exists
   * The `.` looks for the Dockerfile in the current directory.  If Dockerfile is in another folder you have to replace `.` with the path where the Dockerfile exists
   * `-t` gives the image the name of  `nuttyoctopus/spring-boot-spring-mvc`
   * `nuttyoctopus` needs to be your docker hub id so we can push it to docker hub
   * `spring-boot-spring-mvc` is the name of the image you want to give it

6. Create a docker container from the docker image <br /> 
   `docker run -p 8080:8080 nuttyoctopus/spring-boot-spring-mvc`
    * `-p` maps the spring-mvc port of 8080 inside the docker container to the port 8080 outside the container so we can have access to it

7. Test the spring-boot container
   * From the command line: `curl http://localhost:8080/hello` 
   * From the web browser: `localhost:8080/hello`

8. Push your image to [Dockerhub](https://hub.docker.com/):<br />
  `docker image push <docker_id>/<image_name>`<br />
  `docker image push nuttyoctopus/spring-boot-spring-mvc`
   * This will push your spring-boot-spring-mvc to your docker hub repo named nuttyoctopus
   * You must have created a Dockerhub account and logged in in order to have permissions to push your image.
   * `image` flag is optional

9. Pull your image from [Dockerhub](https://hub.docker.com/)
   * To make sure it works first remove your current docker image<br/>
    `docker system prune -a` removes all images
   * Now pull your docker image from Dockerhub<br/>
    `docker pull nuttyoctopus/spring-boot-spring-mvc`
