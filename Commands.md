


# Commands

## Build Commands
| Command | Description | Example |
| --- | --- | --- |
| docker build  | Builds the docker image |
| docker build . -t mycustomerprofile | gives an image name to the image we are building.  docker build <location of Dockerfile> |
| docker build -t \<image name\>:\<tag number\> \<dockerfile location\> | Builds the docker image with a tag number | docker build -t myImage:1.0 |
| docker build -t nuttyoctopus/spring-boot-demo | build image with docker id used to login with docker hub so you can push it to dockerhub

## Images Commands
| Command | Description | Example |
| --- | --- | --- |
| docker images | shows all images installed |
| docker image push <docker_login_id>/spring-boot-demo | push to docker hub: make sure you are signed in | make sure you create image with dockerhub id name |

## Create Commands
| Command | Description | Example |
| --- | --- | --- |
| docker create <image_name> | Creates a docker container from the image but does not start it |

## Start Commands
| Command | Description | Example |
| --- | --- | --- |
| docker start -a <container_id> | Starts a docker container.  `-a` will take the output from the container and print it to my terminal.  If omitted won't see any output |


## Run Commands
`docker run` command does a `docker create <image_name>`, which creates a container and a `docker start -a <container_id>`, which starts a container
| Command | Description | Example |
| --- | --- | --- |
| docker run -p 8080:8080 mycustomerprofile | runs docker container.  maps internal spring boot port 8080 to container port 8080 so it can be referenced |
| docker run -d -p 8080:8080 mycustomerprofile | -d runs in background - stands for detached mode |
| docker run -it ubuntu bash | runs bash inside ubuntu container (do we need bash keyword?) |
| docker run --name "MyUbuntu" -it ubuntu | pulls image from docker hub; gives it a name; creates and interactive container to run in |

## PS Commands
| Command | Description | Example |
| --- | --- | --- |
| docker ps | shows all containers that are running |
| docker ps -a | shows all container even those not running |

## Container Commands
| Command | Description | Example |
| --- | --- | --- |
| docker container ls | lists all containers running.  similar to docker ps |

## Stop Commands
| Command | Description | Example |
| --- | --- | --- |
| docker stop \<id\> | Stops container gracefully
| docker kill \<name \| id\>  | forcefully stops container immediately |


## Log Commands
| Command | Description | Example |
| --- | --- | --- |
| docker logs \<container-name\> | checks the logs of a container |
| docker logs -f \<container-name\> | checks the logs of a container live |

## RMI Commands
| Command | Description | Example |
| --- | --- | --- |
| docker rmi \<image ID\> | removes docker image |
| docker rmi -f \<image ID\> | \<image name\>  | removes container and image |

## Exec Commands
Runs commands inside a container that is already running.  For example.  `docker run redis` starts up redis but in order to run the redis-client you have to run `docker exec -it <redis_container_id> redis-client`
| Command | Description | Example |
| --- | --- | --- |
| docker exec -it <container_id> <command> | executes a command inside a running container | *docker run redis (starts redis up) <br/> *docker exec <redis_container_id> redis-client (allows you to run redis client commands) |
| docker exec -it <container_id> <bash \| sh> | put you in the container with a bash or shell prompt | Once you are in the shell prompt of say the redis container you can run `redis-cli` and you are in now able to run redis commands |

## MISC Commands
| Command | Description | Example |
| --- | --- | --- |
| docker attach <name \| id> | puts u in the already started container. e.g. bash shell in ubuntu container |
| docker start -i \<container name \| id\> | starts container in interactive mode.  eg. puts u in bash shell |
| docker rm \<id\> | delete container |
| docker pull \<image name:tag\> | docker pull mysql | pulls the docker image for mysql from docker hub. No tag means it pulls the lastest version |
| docker inspect \<image_name\> |
| docker system prune -a | removes all containers and images |
| docker stats \<container name \| id\> | displays memory and cpu stats |
| docker build --build-arg JAR_FILE=build/libs/*.jar -t \<docker_login_id\>/spring-boot-demo |
| docker login -u "<docker_login_id>" | will be prompted for password |
| docker push \<docker_login_id\>/spring-boot-demo:tagname | push a new version of the image.  replace tagname with versioning |



## Docker Compose Commands
Docker compose commands must be run in the same directory that the docker-compose.yml file is located
| Command | Description | Example |
| --- | --- | --- |
| docker-compose -v  | docker compose version. | 
| docker-compose config | validates the docker-compose.yml file |
| docker-compose up -d | starts all services in detached mode |
| docker-compose ps | same as docker ps |
| docker-compose down | stops all the services |
| docker-compose build | rebuilds the container images defined in the docker-compose.yml file |
| docker-compose up --build | same as docker-compose build |

## Docker Volume Commands
| Command | Description | Example |
| --- | --- | --- |
| docker volume | get information
| docker volume create |
| docker volume ls |
| docker volume inspect |
| docker volume rm |
| docker volume prune |

## Docker Machine (Docker Swarm) Commands
| Command | Description | Example |
| --- | --- | --- |
| docker-machine -v | gets version of docker swarm |


curl http://localhost:8080
