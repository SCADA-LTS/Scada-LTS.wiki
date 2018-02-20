# **To prepare ScadaLTS for development:**
Instruction for IntelliJ Community version

***
## Before:
* Download and install MySQL server (Workbench is also recommended) with default settings (login:root, password:root).
 [Download](https://dev.mysql.com/downloads/file/?id=471660)
* Download and install Tomcat Server v7.X [Download](http://tomcat.apache.org/download-70.cgi)

## Installing
* Open the project on github.com page and copy the repository URL to clipboard.
* Open IntelliJ and import a new project from Version Control _(Check out from Version Control / GitHub)_
* From ScadaLTS GitHub code page copy the repository URL.
* Paste it into IntelliJ filed **Git Repository URL** and CLONE.
* When the project has loaded download required ("seroUtils.jar") by running ["get_seroUtils.sh"](https://master.dl.sourceforge.net/project/scadabr/Dependency/seroUtils.jar) shell command.
* Move downloaded file to **_project_folder/WebContent/WEB-INF/lib/_**
* Find the directory where the Tomcat has been installed and to **_tomcat/lib/_** directory copy all 3x **MySQLConnectorsJava.jar's** from **_project>WebContent>WEB-INF>lib_**
* Find **context.xml** file in **_tomcat/conf_** and open it:

* Replace the content between **context** tags of this file with following code from the bottom:
* Open project structure (_Ctrl+Alt+Shift+S_) and set:
  * **Project/** Project SDK to Java 1.8
  * **Libraries/** Add new project library **Java**
  * Find **_tomcat/lib/_** directory and select it. Accept and OK.
  * **Modules/** find ScadaRR-1/1/0-RC and open Dependencies tab:
  * Make sure that seroUtils.jar is selected and Module SDK has been selected.
  * (if there are still problems) Deselect from Dependencies list org.eclipse.jst.* modules
* Apply and OK.
 Now everything is ready!

### Run ScadaLTS
* Before each Run make sure that MySQL Database Server is started with scadalts schema!
* Run ScadaLTS using **_build.xml_** file.
  * from command line type: `ant war clean_and_tomcat_deploy run`
  * `ant war` - compiles all project to single _*.war_ file
  * `ant clean_and_tomcat_deploy` - uses yours _CATALINA_HOME_ environment variable to clone war to tomcat dir
  * `ant run` runs tomcat server.
* Run ScadaLTS using IntelliJ build in **Run Button** (_Shift + F10_) 
  * Edit _Run/Debug Configuration_
  * Add new Ant Target Configuration and Name it as Run
  * Select _Target name:_ as **Run**
  * Add _Before launch:_ **Run ant target** and select war
  * Add _Before launch:_ **Run ant target** and select clean_and_tomcat_deploy
  * Apply and Ok.

  
### Code to **_tomcat/config/context.xml_**
`<?xml version="1.0" encoding="UTF-8"?>
<Context>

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
          maxActive="80"
          minIdle="10"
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
          password="root"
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

</Context>` ([Source from StackOverflow.com topic](https://stackoverflow.com/questions/39724146/scada-lts-no-datasource-specified-error/39724413))