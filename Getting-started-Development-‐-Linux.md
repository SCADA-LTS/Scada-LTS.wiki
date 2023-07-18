# Table of contents
[1. Scada-LTS Installation using standalone installer](#1-scada-lts-installation-using-installer-)

* [Enviroment variables](#enviroment-variables-)

* [jSerialComm - Configuration](#jserialcomm---configuration-)

[2. Database](#2-database-)

* [MySQL Client](#mysql-client-)

    * [DBeaver - Installation](#dbeaver---installation-)

    * [DBeaver - Configuration](#dbeaver---configuration-)

[3. IntelliJ](#3-intellij-)

* [Node.js](#nodejs-)

[4. Docker compose](#4-docker-compose-)

* [Installation](#installing-docker-compose-)

* [Launching](#launching-docker-compose-)

* [Uninstallation](#uninstalling-docker-compose-)

[5. Tips for developers](#5-tips-for-developers-)  

* [Gradle Tasks](#gradle-tasks-)

* [IntelliJ plugins](#intellij-plugins-)

    * [Sonarlint](#sonarlint)

[6. SeroUtils library license](#6-seroutils-library-license-)

# Current technology stack table:
| Technology | Version | Description |
| :--- | :---: | --- |
| Java | 11 | Base programic language |
| Gradle | 7.1 | Tool for building the application |
| Tomcat | 9.0.75 | Servlet server for application |
| MySQL Server | 8.0.33 | Database server for data persistence |
| MySQL Client | DBeaver 23.1.2<br /> or newer | Database client |
| Node.js | 14.20.1 | JavaScript runtime for New UI |
| Git | 2.17.1 | Version control for source code |
| Linux | Ubuntu-based | Operating system |

# 1. Scada-LTS Installation using installer [↑↑↑](#table-of-contents) 

1. Go to https://github.com/SCADA-LTS/linux-installer and select [releases](https://github.com/SCADA-LTS/linux-installer/releases) tab and then download latest release to desired folder.

2. Go to location of downloaded installer and extract it.

3. Start first script by using terminal and typing `./mysql_start.sh` inside extracted folder.  

    Script will ask for some basic information to make configuration run correctly. Below is an example of the data that can be entered:  
   * Port: 3306  
   * Username: root  
   * Password: root  
   * root password: root  

   After providing the information you should wait for the line confirming the correct setup of the database:  
   `~/linux-installer-1.2.0/mysql/server/bin/mysqld: ready for connections. Version: '8.0.33'  socket: '/tmp/mysql.sock'  port: 3306  MySQL Community Server - GPL.`

4. Start second terminal in the same folder and run `./tomcat_start.sh` script.

    Similar to first script you will have to provide some information, example below:
    * Enter port: 8080
    * Enter username: tcuser
    * Enter password: tcuser
    * Enter database port: 3306
    * Enter database username: root
    * Enter database password: root

    After that you should be able to access Scada-LTS via web browser by typing in search bar `localhost:8080/Scada-LTS`

***

## Enviroment variables [↑↑↑](#table-of-contents)

### System - Configuration of enviroment variables

1. You will have to add PATH for Java and Catalina in `~/.bashrc` file using any available text editor e.g.:
    ```console
    nano ~/.bashrc
    ```
    or  
    ```console
    vim ~/.bashrc
    ```

2. On the bottom of this text file add two lines from below:

    `export CATALINA_HOME="/absolute_path_to_installer/linux-installer-1.2.0/tomcat64/server"`  
    `export JAVA_HOME="/absolute_path_to_installer/linux-installer-1.2.0/java/jdk"`

3. After all that type in terminal:
    ```console
    source ~/.bashrc
    ```

    This will reload Enviroment variables.

***

## jSerialComm - Configuration [↑↑↑](#table-of-contents)

More information about jSerialComm: https://fazecast.github.io/jSerialComm/

However, on linux system configuration is necessary as long as we are not running on root:
```console
sudo usermod -a -G uucp username
sudo usermod -a -G dialout username
sudo usermod -a -G lock username
sudo usermod -a -G tty username
```
***

# 2. Database [↑↑↑](#table-of-contents)

## MySQL Client [↑↑↑](#table-of-contents) 

### DBeaver - Installation [↑↑↑](#table-of-contents) 

&nbsp;&nbsp;&nbsp;&nbsp;Download [Linux DBeaver Installer](https://dbeaver.io/files/dbeaver-ce_latest_amd64.deb), run it and wait for it to finish.  To launch it type `dbeaver` in console.

### DBeaver - Configuration [↑↑↑](#table-of-contents) 

> NOTE: Before configurating DBeaver make sure that your MySQL Server is turned on.

1. In top left corner of DBeaver window click on ![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/fac729fd-9fba-4039-9ad8-192bd01e86ae) icon to add "New database connection".

![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/c7ad2854-ed02-4ff7-8028-c1553870f18a)

2. Select MySQL and press 'Next' button.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/8f466fdd-06ee-48a8-b3d4-b25638539268" width="450">

3. Set port 3308 and click on 'Finish'. If the drivers have not been installed before, the program will suggest downloading and installing, click ok:

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/7bc64b2f-dc2f-4821-9d44-0267778b6636" width="450">

4. If you have set password for root, you have to enable _allowPublicKeyRetrieval_ in Connection Settings window in Driver properties tab.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/7f5216da-cc8d-43e7-9c81-a282e4a0345e" width="450">

5. Press _Test connection_ button on the bottom left corner of the window. If everything is set up correctly the following window should pop up.

<img width="224" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/21eca9df-03b7-408c-8eaf-086eb443c463">

***

# 3. IntelliJ [↑↑↑](#table-of-contents)

1. Download desired version of IntelliJ [here](https://www.jetbrains.com/idea/download/?section=linux).

2. Put it in freshly made folder and extract it.

3. Install git with command below: 
    ```console
    sudo apt-get install git-all
    ```
    > You can confirm if git setup finished correctly by running `git version` in terminal.  

4. Go inside extracted folder, then to `bin` folder and run `./idea.sh` script.


5. Intellij is set up and ready to use.

***

## Node.js [↑↑↑](#table-of-contents)

1. You can check if you have any nvm or node.js installed on your PC using these commands:
   ```console
    nvm --version  
    node --version
   ```
2. You will need `nvm` which is Node Version Manager. You can install it running this command in terminal: 
   ```console
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
   ```
2. You can check if nvm has installed correctly by typing:   
   ```console
    nvm --verison
   ```
3. When everything went succesfull we can install chosen version of Node.js with command below:    
   ```console
    nvm install v14.20.1
   ```
4. To make sure that correct version of node is installed type:    
   ```console
    node --version
   ```
    > NOTE: If you want to uninstall node or change version of it, you have to use nvm from now on.

***

# 4. Docker Compose [↑↑↑](#table-of-contents)

To check if you have any version of docker installed, run command from below in terminal.  
```console
dpkg -l | grep -i docker
```
## Installing docker Compose [↑↑↑](#table-of-contents)
1. Start with commands below to update the `apt` package index:
```console
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
```

2. Run these commands to add docker’s official GPG key:
```console
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
3. Use command below to set up repository:
```console
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

4. Install Docker engine and all necessary docker plugins.  
```console
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
5. Install docker-compose itself with command below:  
```console
sudo apt install docker-compose
```
6. Add non-admin user to docker group use command below:  
```console
sudo usermod -aG docker user_name
```
> `user_name` is the username of user you want to be able to launch docker-compose.

## Launching Docker Compose [↑↑↑](#table-of-contents)

1. Download [docker-compose.yml](https://raw.githubusercontent.com/SCADA-LTS/Scada-LTS/develop/docker-compose.yml) file to desired folder.

2. Go inside docker-compose.yml location using terminal and run:
```console
docker-compose up database
```
3. In second terminal and same location:
```console
docker-compose up scadalts
```
> NOTE: You have to wait for `docker-compose up database` to finish, otherwise errors may appear.

## Uninstalling Docker Compose [↑↑↑](#table-of-contents)

To uninstall all files related to docker use these two commands below:
```console
sudo apt-get purge -y `dpkg-query -W -f='${binary:Package}\t' '*docker*'`
```
```console
sudo apt-get autoremove -y --purge `dpkg-query -W -f='${binary:Package}\t' '*docker*'`
```

To delete all files that docker created e.g. groups, sockets etc. use commands below:
```console
sudo rm -rf /var/lib/docker /etc/docker
sudo rm /etc/apparmor.d/docker
sudo groupdel docker
sudo rm -rf /var/run/docker.sock
sudo rm /etc/apt/keyrings/docker.gpg
```

If you deleted everything correctly command below should return nothing.
```console
dpkg -l | grep -i docker
```
***

# 5. Tips for developers [↑↑↑](#table-of-contents)

## Building the application [↑↑↑](#table-of-contents)

To build the application on your own environment you can use Gradle.We provide example scripts that can be used inside Scada-LTS project to perform specific operations. Commands with their explanations are listed below.

### Gradle Tasks [↑↑↑](#table-of-contents)

To run Gradle Task you have to use gradle version 7 or similar with Java version 11. It should also work on other versions but you have to change the targetVersion in build.gradle file.

| Command                         | Explanation                                                                                          |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `gradle war`                    | Build Scada-LTS war file                                                                             |
| `gradle run`                    | Launch Tomcat instance                                                                               |
| `gradle runDebug`               | Launch Tomcat instance in debug mode, ability to plug debugger into the Tomcat port and use it       |
| `gradle buildRunDebugProd`      | Build and start production version of Scada-LTS application                                          |
| `gradle buildRunDebugDev`       | Build and start developer version of Scada-LTS application                                           |
| `gradle test`                   | Launch Backend Unit Tests                                                                            |
| `gradle scadalts-ui::testUi`    | Launch Frontend Unit Tests                                                                           |

## IntelliJ plugins [↑↑↑](#table-of-contents)

### Sonarlint

1. In any IntelliJ project go to: File > Settings > Plugins and select Marketplace.

2. In search bar type Sonarlint an press Install next to it.

3. IntelliJ will ask you to restart it. 

4. After restart your plugin is set and ready to go.

# 6. SeroUtils library license [↑↑↑](#table-of-contents)

Matthew Lohbihler [matthew@serotonin.ai](mailto:matthew@serotonin.ai) has granted us permission to use the SeroUtils.jar library for ScadaLTS team. ScadaLTS team can use the code seroUtils without limitation.

Fragement with the correspondence of Grzegorz Bylica and Matthew Lohbihler:

> "(...) The good news is that you may hereby and without limitation use the seroUtils code as you like. (...)"