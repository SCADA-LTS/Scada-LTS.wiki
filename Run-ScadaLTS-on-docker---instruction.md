# To Run ScadaLTS on Docker:
### Download and launch Docker
1. Download and install Docker from: https://www.docker.com/
2. Download Docker Toolbox from: https://kitematic.com/
3. Run Docker and Docker Toolbox.
4. When the download is completed in the Docker Toolbox run Docker CLI (bottom-left corner).
### Running latest stable distribution:
1. In the Docker CLI type in: `docker pull scadalts/scadalts` to download repository.
2. Type in: `docker images` to check if repository is created. It should show "scadalts/scadalts" on the list.
3. To run Scada on Docker type in: 
``docker run -it -e DOCKER_HOST_IP=`docker-machine ip` -p 81:8080 scadalts/scadalts /root/start.sh``.
4. When running the Docker, its IP address is displayed. The scada is run at this address on port 81.
### Running development distribution:
1. Open DockerCLI toolbox
2. Download the latest development image: `docker pull scadalts/scadalts:new_develop`
3. Type in `docker run -it -p 81:8080 --name scada_dev scadalts/scadalts:new_develop /root/start.sh`
4. ScadaLTS is now running.
5. To shutdown the ScadaLTS application type in `docker container exec scada_dev /opt/scadalts/bin/shutdown.sh`
6. To launch application again type in `docker container exec scada_dev /opt/scadalts/bin/startup.sh`
7. To check logs from application type in `docker logs scada_dev`
8. To stop Docker ScadaLTS container type in `docker container stop scada_dev`
9. To start Docker ScadaLTS container type in `docker container start scada_dev`
10. To connect to the started container: docker exec -it id-container /bin/bash
11. Open in webbrowser: `http://localhost:81/ScadaLTS`