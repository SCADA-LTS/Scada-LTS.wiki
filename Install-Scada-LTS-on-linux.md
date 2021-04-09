# Install Scada-LTS on linux (Ubuntu).

## Preparation of the runtime environment

1. Preparation database.
* install mysql server ^5.7,
* create database "scadalts"

3. Preparation java.
* install jdk - "sudo apt-get install openjdk-8-jdk",
* install jre - "sudo apt-get install openjdk-8-jre",
* check version java - "java -version"

2. Preparation server.
* download the latest tomcat7 eg https://archive.apache.org/dist/tomcat/tomcat-7/v7.0.81/bin/apache-tomcat-7.0.81.tar.gz
* unzip to the directory that you created "/opt/scadalts"
* coppy mysql-connector: mysql-connector-java-3.1.8-bin.jar, mysql-connector-java-5.1.7-bin.jar, mysql-connector-java-5.1.38-bin.jar to "/opt/scadalts/tomcat../lib"

3. Preparation Scada-LTS.
* download the newest version of Scada-LTS http://scadalts.org/ScadaBR.war, http://scadalts.org/ScadaLTS.war or extract develop version from docker dockergb/scadalts-dev.
* copy to the directory /opt/scadalts/tomcat../webapps

## Preparation to start

1. Start ScadaLTS as program.
* run "/opt/scadalts/tomcat../bin/catalina.sh start"

2. Start ScadaLTS as service.
* install as service ScadaLTS You can follow the tutorial https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-16-04
 

## Change config connect to database

1. We have /opt/scadalts/tomcat../conf/context.xml where We may set config connect to database eg.

<?xml version="1.0" encoding="UTF-8"?>
<!-- The contents of this file will be loaded for each web application --><Context>
    <!-- Default set of monitored resources -->
    <WatchedResource>WEB-INF/web.xml</WatchedResource>
	 <Resource name="jdbc/scadalts"
          auth="Container"
          type="javax.sql.DataSource"
          factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
          testWhileIdle="true"
          testOnBorrow="true"
          testOnReturn="false"
          validationQuery="SELECT 1"
          validationInterval="30000"
          timeBetweenEvictionRunsMillis="30000"
          maxActive="100"
          minIdle="100"
          maxWait="10000"
          initialSize="10"
          removeAbandonedTimeout="1000"
          removeAbandoned="true"
          abandonWhenPercentageFull="75"
          logAbandoned="true"
          minEvictableIdleTimeMillis="30000"
          jmxEnabled="true"
          jdbcInterceptors="org.apache.tomcat.jdbc.pool.interceptor.ConnectionState;
                                                        org.apache.tomcat.jdbc.pool.interceptor.StatementFinalizer;
                                                        org.apache.tomcat.jdbc.pool.interceptor.ResetAbandonedTimer;
                                                        org.apache.tomcat.jdbc.pool.interceptor.SlowQueryReport(threshold=1500)"
          username="root"
          password="xxx"
          driverClassName="com.mysql.jdbc.Driver"
          defaultTransactionIsolation="READ_COMMITTED"
          url="jdbc:mysql://localhost:3306/scadalts"
         />
       
     <!-- Uncomment this to disable session persistence across Tomcat restarts -->
     <!--
    <Manager pathname="" />
    -->

    <!-- Uncomment this to enable Comet connection tacking (provides events
         on session expiration as well as webapp lifecycle) -->
    <!--
    <Valve className="org.apache.catalina.valves.CometConnectionManagerValve" />
    -->
</Context>



1. Install Tomcat server  
```apt-get install tomcat7```
2. Install MySQL server  
```apt-get install mysql-server```
3. Login and create **scadalts** database  
```mysql -u [user] -p```  
```create database scadalts;```
4. Download latest released WAR file from [GitHub](https://github.com/SCADA-LTS/Scada-LTS/releases).  
Copy downloaded file to Tomcat **webapps** directory  
```cp ScadaBR.war $CATALINA_HOME/webapps/```
5. Copy Tomcat configuration file:  
[Configuration](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/docker/config/context.xml) to be copied into:  
```$CATALINA_HOME/conf/context.xml```
7. Start Tomcat server  
```/etc/init.d/tomcat7 restart```
   