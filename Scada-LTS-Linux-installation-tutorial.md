## Links to updated tutorials:

### [Scada-LTS installation guide for the customer.](https://github.com/SCADA-LTS/linux-installer)


### [Scada-LTS installation guide for the developer.](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started-Development)


> NOTE: Data in archives below can be outdated, we recommend to use links above to get your enviroment set up.

# [Archive 30.06.2023]
Scada-LTS project is composed of one base Scada-LTS project and the second sub-project that is the Scada-LTS UI. The base project is classic old style monolith application that is under development to disassemble to smaller services. The sub-project is the User Interface application that use the REST API from core application. 

This tutorial will guide you through the environment configuration process. If you are starting from scratch you should have working development environment at the end. That is the most basic project configuration where everyting is manually configured and you will have the full knowledge of the project. So that is why in some places we will download binaries from the Internet instead of using tools like `apt-get` and so on.
Using that approach you can easyly switch to other configurations.

# Preparation of the runtime environment
Before you start you have to install all required components like MySQL database server, Java Virtual Machine, and Tomcat web application server. More advanced installation was described in [Development - Getting Started](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started---Development) page.

## Java installation
Scada-LTS require Java 11 version at least. 
To install Java on Ubuntu we can use apt package manager:
```
sudo apt install openjdk-11-jre
```
Then we can check if OpenJDK JRE was installed properly. Just type:
```
java -version
```

## Database installation
**Scada-LTS support only MySQL version 5.7.x**. If you will try to run it on other version of MySQL database you will probably see many errors. More detailed instruction for MySQL is available in [Getting-Started tutorial](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started---Development#mysql). 
```
sudo apt update
sudo apt install mysql-server-5.7
sudo mysql_secure_installation
mysqld --initialize
sudo systemctl start mysql
sudo mysql
```
Then configure root user and create a "scadalts" database:
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
FLUSH PRIVILEGES;
CREATE DATABASE scadalts;
```


## Tomcat installation
Tomcat is a web server that will host the Scada-LTS application. It requires Java to be installed. 

```
sudo apt update
sudo apt install tomcat9 tomcat9-admin
```
After installation it should start up automatically. You can verify that is working on the 8080 port.
```
ss -ltn | grep 8080
```
And you can open the browser on that address:
```
http://localhost:8080
```

## jSerialComm Configuration
More information about jSerialComm: https://fazecast.github.io/jSerialComm/

However, on linux system configuration is necessary as long as we are not running on root:
```
sudo usermod -a -G uucp username
sudo usermod -a -G dialout username
sudo usermod -a -G lock username
sudo usermod -a -G tty username
```

# Installation of Scada-LTS
We have to prepare tomcat server for handling the connection with database. So we have to add MySQL-Connector to server libraries and configure the context.xml file with resource definition. 
- Add [that file](https://github.com/SCADA-LTS/Scada-LTS/raw/develop/WebContent/WEB-INF/lib/mysql-connector-java-5.1.49.jar) to `/usr/share/tomcat9/lib/` directory.
- Add files from [that directory](https://github.com/SCADA-LTS/Scada-LTS/tree/develop/tomcat/lib) to tomcat `/usr/share/tomcat9/lib/` libs.
- Change also the `/etc/tomcat9/context.xml` with [following configuration](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/docker/config/context.xml).  
  *(Note: Make sure that resource url parameter is navigating to 'localhost' not to 'database')*

Now we can download the latest Scada-LTS version from [release section](https://github.com/SCADA-LTS/Scada-LTS/releases).
It will be file with extension ***.war**

Move that file to Tomcat web application server directory.
```
mv <filename.war> /var/lib/tomcat9/webapps/
```

# Run application
Restart Tomcat service to load the configuration from files and to unpack the application
```
sudo systemctl restart tomcat9
```
If everything is ready open your browser on:
```
http://localhost:8080/<filename>
```
