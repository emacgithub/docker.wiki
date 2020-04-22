## Example 1 (spring boot image)
1. Create a file named Dockerfile in root directory of spring-boot project

   [[images/dockerfile-1.png]]

* Add `FROM opendjdk:8`.  This will pull down a base image of jdk version 8 from docker hub.

* `ADD build/libs/demo-0.0.1-SNAPSHOT.jar spring-boot.jar` will take the jar file that was created with `./gradlew build` and place it in the docker image named as `spring-boot.jar`

* `ENTRYPOINT ["java","-jar","/spring-boot.jar"]` When we run the docker image it will execute this line which executes our jar file that starts up the spring-boot application inside a docker container

## Example 2 (Node image)

  [[images/dockerfile-4.png]]

* `FROM node:alpine`.  This will pull down a base image of node version alpine.  alpine usually means the lightest weight version of something.  The bare minimum to run so it is does not take a lot of space.

* `WORKDIR /usr/app`.  This sets the directory that all following commands will reference.  The `COPY ./ ./` will copy all files in your local project directory to the WORKDIR.  `./` now refers to the WORKDIR instead of the root directory in the image we are creating.

* `COPY ./ ./`  Copies all files from our base directory (the directory where our Dockerfile is located) to the images WORKDIR.  If we did not specify a WORKDIR then it would have copied all files into the image's root directory.

* `RUN npm install`.  Command that we want to run in the container.  This will run `npm install` in the WORKDIR. If no WORKDIR is specified it will run it in the container's root directory.  This will create a node_modules directory with all the dependencies downloaded into it.

* `CMD ["npm", "start"]` is the command that is executed in the WORKDIR to start our application.  We can override the CMD by passing in a different command from the command line by using `docker run -it <docker_id>/<image_name> sh`  This will override the CMD and instead of doing an `npm start` it will open a shell prompt in the container.

## Example 3 (Optimize rebuilds of image)
   * This example shows how to build images as quickly as possible.  Assume we just want to make changes to files other than package.json.  When package.json changes we have to run npm install.  If it doesn't change we want to prevent npm install from happening.    
   * If we change a file the copy command will not be from cache and all calls after it will not be from cache either.  However if we copy just the package.json by itself and then run the npm install command and finally do the copy all files command...Everything before the copy all files will be from cache as long as we don't touch package.json
   [[images/dockerfile-5.png]]