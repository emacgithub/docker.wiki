1. Create a file named Dockerfile in root directory of spring-boot project

   [[images/dockerfile-1.png]]

* Add `FROM opendjdk:8`.  This will pull down a base image of jdk version 8 from docker hub.

* `ADD build/libs/demo-0.0.1-SNAPSHOT.jar spring-boot.jar` will take the jar file that was created with `./gradlew build` and place it in the docker image named as `spring-boot.jar`

* `ENTRYPOINT ["java","-jar","/spring-boot.jar"]` When we run the docker image it will execute this line which executes our jar file that starts up the spring-boot application inside a docker container