
# Table of Contents
[1. Scada-LTS](#1-scada-lts-)

* [1.1 Installation](#11-installation-)

* [1.2 Configuration](#12-configuration-)

    * [jSerialComm - Configuration](#jserialcomm---configuration-)

[2. Database](#2-database-)

* [2.1 MySQL Client](#21-mysql-client-)

    * [Installation](#installation-)

    * [Configuration](#configuration-)

[3. IntelliJ](#3-intellij-)

* [3.1 Node.js](#31-nodejs-)

* [3.2 Troubleshoot](#32-troubleshoot-)

[4. Docker Compose](#4-docker-compose-) 

* [4.1 Installation](#41-installation-)

* [4.2 Launching](#42-launching-)

* [4.3 Uninstall](#43-uninstall-)

[5. Tips for developers](#5-tips-for-developers-)  

* [5.1 Gradle Tasks](#51-gradle-tasks-)

    * [Logging JVM parameters](#logging-jvm-parameters-)

    * [Environment variables](#environment-variables-)

* [5.2 IntelliJ plugins](#52-intellij-plugins-)

    * [Sonarlint](#sonarlint)

[6. SeroUtils library license](#6-seroutils-library-license-)

# Current technology stack table:
| Technology | Version | Description |
| :--- | :---: | --- |
| Java | 11 | Base programic language |
| Gradle | 8.14.3 | Tool for building the application |
| Tomcat | 9.0.75 | Servlet server for application |
| MySQL Server | 8.0.33 | Database server for data persistence |
| MySQL Client | DBeaver 23.1.2<br /> or newer | Database client |
| Node.js | [22.9.0](https://nodejs.org/download/release/v22.9.0/) | JavaScript runtime for New UI |
| Git | 2.17.1 | Version control for source code |
| Linux | Ubuntu-based | Operating system |


# 1. Scada-LTS [↑↑↑](#table-of-contents) 

## 1.1 Installation [↑↑↑](#table-of-contents)

To install Scada-LTS go to the [linux-installer](https://github.com/SCADA-LTS/linux-installer) website and follow the instructions in the README. 

**In the development environment it is important to set the default parameters for the database:**

- Database port: 3306;
- Database user: root;
- Database password: root;
- Database root password: root;

***


## 1.2 Configuration [↑↑↑](#table-of-contents)

### Environment variables [↑↑↑](#table-of-contents)

### System - Configuration of environment variables

1. You will have to add PATH for Java and Catalina in `~/.bashrc` file using any available text editor e.g.:
    ```console
    nano ~/.bashrc
    ```
    or  
    ```console
    vim ~/.bashrc
    ```

2. On the bottom of this text file add two lines from below:

    `export CATALINA_HOME="/absolute_path_to_installer/linux-installer/tomcat64/server"`  
    `export JAVA_HOME="/absolute_path_to_installer/linux-installer/java/jdk"`

3. After all that type in terminal:
    ```console
    source ~/.bashrc
    ```

    This will reload Enviroment variables.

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

## 2.1 MySQL Client [↑↑↑](#table-of-contents) 

### Installation [↑↑↑](#table-of-contents) 

&nbsp;&nbsp;&nbsp;&nbsp;Download [Linux DBeaver Installer](https://dbeaver.io/files/dbeaver-ce_latest_amd64.deb), run it and wait for it to finish.  To launch it type `dbeaver` in console.

### Configuration [↑↑↑](#table-of-contents) 

> NOTE: Before configurating DBeaver make sure that your MySQL Server is turned on.

1. In top left corner of DBeaver window click on ![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/fac729fd-9fba-4039-9ad8-192bd01e86ae) icon to add "New database connection".

![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/c7ad2854-ed02-4ff7-8028-c1553870f18a)

2. Select MySQL and press 'Next' button.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/35842300/c4e2c7c8-5a86-4c0b-9ab6-ac2edd503b27" width="600">

3. Set port 3306 password root and click on 'Finish'. If the drivers have not been installed before, the program will suggest downloading and installing, click ok:

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/35842300/abc80fdf-2f60-48d7-8ec3-284c29a6688a" width="600">

4. If you have set password for root, you have to enable _allowPublicKeyRetrieval_ in Connection Settings window in Driver properties tab.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/35842300/07f02fe3-fbc3-400a-a760-12f7afda5c6d" width="600">

5. Press _Test connection_ button on the bottom left corner of the window. If everything is set up correctly the following window should pop up.

<img width="400" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/35842300/bf035358-069d-4000-b456-64e7f19a2a2e">

***

# 3. IntelliJ [↑↑↑](#table-of-contents)

1. Download desired version of IntelliJ [here](https://www.jetbrains.com/idea/download/?section=linux). If you do not have a license, download the "IntelliJ IDEA Community Edition".

2. Put it in freshly made folder and extract it.

3. Install git with command below: 
    ```console
    sudo apt-get install git-all
    ```
    > You can confirm if git setup finished correctly by running `git version` in terminal.  

4. Go inside extracted folder, then to `bin` folder and run `./idea.sh` script.

5. After installation is completed, on welcome screen select "Create New Project" and select "Get from VCS".

6. Choose repository URL and use Git Version Control. Paste the URL of the Scada-LTS project from below and click "Clone" button.

    `https://github.com/SCADA-LTS/Scada-LTS.git`

    > If there is a privilege dialog, click "Trust this project" button to load the gradle configuration.  
    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gradle will load the dependencies and prepare project for development. (It may take a while)

7. After everything loads, in Project tab, go to gradle > wrapper > gradle-wrapper.properties and change version of your gradle to 7.1.

8. Make sure to change your indent settings to be same as on Github repository, so code will be clean and easy to read. First, locate a indent configuration button in bottom right corner of your IDE.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/895642b9-15de-4d12-bd03-d810f0b9fcee)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tabs and Indents window should pop up, make sure to uncheck "Use tab character", your configuration should look like this:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img width="402" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/3f3fae3d-86c4-4aca-ae65-4cf8ec0a34f9">

***

## 3.1 Node.js [↑↑↑](#table-of-contents)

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
3. When everything went succesfull we can install chosen version of [Node.js](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started-Development-%E2%80%90-Linux/_edit#current-technology-stack-table) with command below:    
   ```console
    nvm install v[number_version]
   ```
4. To make sure that correct version of node is installed type:    
   ```console
    node --version
   ```
    > NOTE: If you want to uninstall node or change version of it, you have to use nvm from now on.

***

## 3.2 Troubleshoot [↑↑↑](#table-of-contents)

### Invalid Gradle JDK configuration found

1. In IntelliJ project in top left corner, go to File > Settings.

2. Type Gradle in search bar.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/d4ceb448-d6f8-48d5-8cc0-25476474d95f" width="450">

3. In the Gradle JVM dropdown list select correct version of JDK and press OK.

### Problem with SDK

e.g.:  
<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/c57300f9-432b-400a-9fdb-00f149581e18" width="450">

1. In IntelliJ, in Project bar right-click on Scada-LTS and select _Open Module Settings_.

2. In Project Structure window on left side select _Project_.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/3f138a09-2939-4c5a-9859-d1aea1c51bb1" width="450">

3. Select correct version of SDK from dropdown list marked on image above and press OK.

# 4. Docker Compose [↑↑↑](#table-of-contents)

## 4.1 Installation [↑↑↑](#table-of-contents)

To check if you have any version of docker installed, run command from below in terminal.  
```console
dpkg -l | grep -i docker
```
## Installing Docker Compose [↑↑↑](#table-of-contents)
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

5. Add non-admin user to docker group use command below:  
```console
sudo usermod -aG docker user_name
```
> `user_name` is the username of user you want to be able to launch docker-compose.


## 4.2 Launching [↑↑↑](#table-of-contents)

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

## 4.3 Uninstall [↑↑↑](#table-of-contents)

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

To build the application on your own environment you can use Gradle. We provide example scripts that can be used inside Scada-LTS project to perform specific operations. Commands with their explanations are listed below.

## 5.1 Gradle Tasks [↑↑↑](#table-of-contents)

To run Gradle Task you have to use gradle version 7.1 with Java version 11. It should also work on other versions but you have to change the targetVersion in build.gradle file.

| Command                         | Explanation                                                                                          |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `gradle war`                    | Build Scada-LTS war file                                                                             |
| `gradle run`                    | Launch Tomcat instance                                                                               |
| `gradle runDebug`               | Launch Tomcat instance in debug mode, ability to plug debugger into the Tomcat port and use it       |
| `gradle buildRunDebug`          | Build and start production version of Scada-LTS application min tasks (recommended)                  |
| `gradle buildRunDebugProd`      | Build and start production version of Scada-LTS application                                          |
| `gradle buildRunDebugDev`       | Build and start developer version of Scada-LTS application                                           |
| `gradle buildRunDebugProdTestUi`| Build and start production version of Scada-LTS application with Test UI                             |
| `gradle buildRunDebugDevTestUi` | Build and start developer version of Scada-LTS application with Test UI                              |
| `gradle test`                   | Launch Backend Unit Tests                                                                            |
| `gradle scadalts-ui::testUi`    | Launch Frontend Unit Tests                                                                           |

### Logging JVM parameters [↑↑↑](#table-of-contents)

If you want to see what parameters is your JVM using you can add these three lines of code to build.gradle file:
```java
Process ipProcess = new Runtime().exec("jps -lvm");
int exitValue = ipProcess.waitFor();
println "JAVA__:" + ipProcess.getText()
```


## 5.2 IntelliJ plugins [↑↑↑](#table-of-contents)

### Sonarlint

1. In any IntelliJ project go to: File > Settings > Plugins and select Marketplace.

2. In search bar type Sonarlint an press Install next to it.

3. IntelliJ will ask you to restart it. 

4. After restart your plugin is set and ready to go.

# 6. SeroUtils library license [↑↑↑](#table-of-contents)

Matthew Lohbihler [matthew@serotonin.ai](mailto:matthew@serotonin.ai) has granted us permission to use the SeroUtils.jar library for ScadaLTS team. ScadaLTS team can use the code seroUtils without limitation.

Fragement with the correspondence of Grzegorz Bylica and Matthew Lohbihler:

> "(...) The good news is that you may hereby and without limitation use the seroUtils code as you like. (...)"