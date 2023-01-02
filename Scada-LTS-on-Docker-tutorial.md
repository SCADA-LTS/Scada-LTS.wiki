
# Classic *Docker* approach
 - **Note!**  
    Now it will be more complicated to run Scada-LTS application outside docker-compose enviroment. The most challenging part is to run the database server. So we recommend to use [docker-compose approach](https://github.com/SCADA-LTS/Scada-LTS/wiki/Scada-LTS-docker-compose-tutorial).

- **IMPORTANT**  
  We do not recommend using docker in a production environment.
However, if you decide to make docker save data permanently, you need to configure volumes:
https://docs.docker.com/storage/volumes/


## Running latest stable version
Create the simplest docker container with Scada-LTS application. While this container is running user is able to operate through the application instance. Container keeps the state of the application until it has not been removed. It is possible to keep more than one container of specific image. 
1. Use your CLI to download the latest Scada-LTS image  
`docker pull scadalts/scadalts:release`
2. Verify that image with tag **'release'** from **'scadalts/scadalts'** repository has been downloaded. (optional)
3. Create and run a simple docker container from release image  
*(parameter **-p** expose and perform port mapping from internal port 8080 to external 81 that is visible on host machine)*  
`docker run -p 81:8080 scadalts/scadalts:release`  
3. Attach shell and change the database reference inside `context.xml` file.
4. Restart container and open the browser. Wait for the Scada-LTS application to start.  
`http://localhost:81/ScadaBR/`

## Advanced operations

### Finding a name of the container
When you started a containers using `docker-compose up` command you can find the name of the container by running following command. That will describe you the name of the container and its details.
```
docker ps
```

### Naming the containers
Using the name of the container user is able to start/stop the specific instances of Scada-LTS application. Each Scada-LTS docker container has its own database store so that there are no overlapping withing instances. We are able to identify the Docker container via UUID long identifier, UUID short identifier and a **name**. The easiest way is to use custom names that we manage by ourselves. To do that just use specific command:  
```console
docker run -p 81:8080 --name <container_name> scadalts/scadalts:<tag>
```  
In this way we are able to create another instance of the Scada-LTS application.
  
### Running in the background
We also can run this container in **detached mode**. Using that the container with specific *<name>* will be running in the background.  
```console
docker run -d -p 81:8080 --name <container_name> scadalts/scadalts:<tag>
```

### Running on the host network
If user want to expose all the running applications he should run the container with **network host mode**. In this situation container’s network stack is not isolated from the Docker host. 
```console
docker run -d --network host --name <container_name> scadalts/scadalts:<tag>
```

### Starting an existing container
Running container can be stopped, restarted or event deleted if it is no longer maintained. Docker operation `run` has different behavior than `start`. The first one creates and start the container from image, but the second one only starts the specific container. User has to be careful while creating the container because during the creation he define the configuration for that specific container.
```console
docker start <container_name>
```

### Stopping an existing container
```console
docker stop <container_name>
```

### Attaching interactive shell
Connecting to a running Docker container with Scada-LTS allow user to restart the Tomcat Server or to start it in debug mode. This attach the interactive bash shell where user is able to do everything. 
```console
docker exec -it <container_name> bash 
```

## Running specific Scada-LTS versions
All Scada-LTS versions are available from official [Scada-LTS Docker Hub](https://hub.docker.com/r/scadalts/scadalts/tags) profile. Next to the specific TAG there is a field with specific command with that tag to copy/paste. 

### Latest development version
This image is labeled with **siv_dev** TAG. It contains the latest changes that has been made on the **develop branch** on the GitHub repository.  
Example:  
`docker pull scadalts/scadalts:siv_dev`

### Specific feature version
To check the specific feature build version just find the TAG that respond to the GitHub issue number. Image is an output of the Travis-CI build process.  
Example:  
`docker pull scadalts/scadalts:1502`


