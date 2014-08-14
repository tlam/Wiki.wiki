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