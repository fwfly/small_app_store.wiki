### run meteor on docker
build meteor package

    meteor build build/

Dockerfile setting

    FROM node:4.6
    MAINTAINER <AUTHOR>
    ADD <your meteor build package>.tar.gz /<your app name>/
    RUN apt-get update && apt-get -y install build-essential
    WORKDIR  /<your app name>/bundle/programs/server
    RUN npm install`

Run it with docker

    docker run -d -p 3000:80 \
        -e MONGO_URL=[<user>:<password>@]mongodb://<ip | url>:27017/mydb \
        -e ROOT_URL=http://localhost \
        -e PORT=80 \
        <docker image> /bin/bash -c "node /<your app name>/bundle/main.js"

    
### Mongodb
    sudo docker run --name mongo -p 27017:27017 -v <directory>:/data/db -d mongo mongod

[Connecting to mongo docker container from host](https://stackoverflow.com/questions/33336773/connecting-to-mongo-docker-container-from-host)
### 