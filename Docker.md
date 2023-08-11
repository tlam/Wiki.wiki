1. Build image from `Dockerfile` in the current directory:

        docker build -t="tlam/myproj:v1" .
1. Run shell in a container

        docker run -t -i tlam/myproj:v1 /bin/bash
1. Push to docker hub

        docker push tlam/myproj
1. Stop a container named `pensive_tesla`

        docker stop pensive_tesla
1. Remove all docker containers

        docker rm `docker ps --no-trunc -aq`
1. List docker containers

        docker ps
1. ssh into a docker container with the container id

        docker exec -it f9b48df9f27c bash
1. ssh into a docker container using the service name `server`

        docker-compose exec server bash
1. Connect from a container to a service on the host

        http://host.docker.internal