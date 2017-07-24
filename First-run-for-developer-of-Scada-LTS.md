# **To prepare ScadaLTS for development:**

***
## Before:
* Make sure MySQL server is installed on your machine if not download it from [here](https://dev.mysql.com/downloads/file/?id=471660)
* Download and install Tomcat Server v7.X ([Download link](http://tomcat.apache.org/download-70.cgi)) 
## Installing
* Open the project on github.com page and copy the repository link
* Open the Eclipse for EE (or other IDE) and create a new project from git by using the URL from clipboard
* When the project has loaded run the shell script to get necessary files. "get_seroUtils.sh" from the main directory.
* In Eclipse: Right-Click on the scadabr-1.1.0-RC project icon > Properites > Java Build Path > Libraries > Add JARs... to add seroUtils.jar from WEB-INF/lib
* In Eclipse: Right-Click on the scadabr-1.1.0-RC project icon > Properites > Java Build Path > Order and Export > Select Web App Libraries, EAR Libraries, Apache Tomcat v7.0, JRE System Library [jdk] to add to projects. 
* Now connect your project with TomcatServer. In Eclipse: Right-Click on the scadabr-1.1.0-RC project icon > Run On Server > Manualy define a new server > add a new server located on your computer drive. 
* When all needed files has been added find context.xml file from Tomcat v7.0 Server location and replace content with this one from the second post in the StackOverflow.com topic ([link](https://stackoverflow.com/questions/39724146/scada-lts-no-datasource-specified-error/39724413))
* Copy required connectors to run MySQL from Tomcat server. From WEB-INF/lib folder copy 3 files "-mysql-connector-java-X.X.X-bin.jar" to _CATALINA_HOME_/lib folder
* Clean, build and run the Scada-LTS to verify the preparation. 