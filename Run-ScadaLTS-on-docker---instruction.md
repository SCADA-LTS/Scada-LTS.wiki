# To Run ScadaLTS on Docker:
1. Download and install Docker from: https://www.docker.com/
2. Download Docker Toolbox from: https://kitematic.com/
3. Run Docker and Docker Toolbox.
4. When the download is completed in the Docker Toolbox run Docker CLI (bottom-left corner).
5. In the Docker CLI type in: `docker pull dockergb/scadalts-dev` to download repository.
7. Type in: `docker images` to check if repository is created. It should show "dockergb/scadalts" on the list.
8. To run Scada on Docker type in: 
``docker run -it -e DOCKER_HOST_IP=`docker-machine ip` -p 81:8080 dockergb/scadalts-dev /root/start.sh``.
9. When running the Docker, its IP address is displayed. The scada is run at this address on port 81.
