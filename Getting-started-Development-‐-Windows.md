
# Table of Contents
[1. Scada-LTS](#1-scada-lts-)

* [1.1 Installation](#11-installation-)

* [1.2 Configuration](#12-configuration-)

    * [Tomcat - Configuration](#tomcat---configuration-)

    * [jSerialComm - Configuration](#jserialcomm---configuration-)

[2. Database](#2-database-)

* [2.1 MySQL Client](#21-mysql-client-)

    * [Installation](#installation-)

    * [Configuration](#configuration-)

* [2.2 MySQL Server - Configuration](#22-mysql-server---configuration-)

[3. IntelliJ](#3-intellij-)

* [3.1 Node.js](#31-nodejs-)

* [3.2 Troubleshoot](#32-troubleshoot-)

[4. Docker Compose](#4-docker-compose-) 

* [4.1 Installation](#41-installation-)

* [4.2 Launching](#42-launching-)

* [4.3 Troubleshoot](#43-troubleshoot-)

[5. Tips for developers](#5-tips-for-developers-)  

* [5.1 Gradle Tasks](#51-gradle-tasks-)

    * [Logging JVM parameters](#logging-jvm-parameters-)

* [5.2 Error: Address already in use - Solution](#52-error-address-already-in-use---terminating-openjdk-processes-)

* [5.3 IntelliJ plugins](#53-intellij-plugins-)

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
| Node.js | [22.9.0](https://nodejs.org/download/release/v22.9.0/node-v22.9.0-x64.msi) | JavaScript runtime for New UI |
| Git | 2.17.1 | Version control for source code |
| Windows | 10/11 | Operating system (Must be updated to latest version ) |


# 1. Scada-LTS [↑↑↑](#table-of-contents) 

## 1.1 Installation [↑↑↑](#table-of-contents)

To install Scada-LTS go to the [windows-installer](https://github.com/SCADA-LTS/windows-installer) website and follow the instructions in the README. 

## 1.2 Configuration [↑↑↑](#table-of-contents)

### Tomcat - Configuration [↑↑↑](#table-of-contents)

#### System - Configuration of Enviroment variables

To add enviroment variables in Windows operating system:

1. (**WIN 11**) Type in bottom search bar "Edit the system enviroment variables", press *Enter* and window should pop up.   
    (**WIN 10**) On the Windows taskbar, right-click the **Windows** icon and select **System**. In the **Settings** window, under **Related Settings**, click **Advanced system settings**.

2. Select _Enviroment Variables..._ from the bottom of the window.

    > NOTE: Do steps below only if you don't see CATALINA_HOME variable in the bottom list.

3. Press *New...* at the bottom of the window.

    For CATALINA_HOME it should look like this:

    <img width="461" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/62dc174e-349f-4a8e-be10-9a9aa14d9f91">

    > **NOTE: Remember** to use your own paths, for Catalina it's path to tomcat folder inside Scada-LTS installation location.


#### Deleting unnecessary content from context.xml file.

1. Locate context.xml file. Default path is: C:\Program Files\Scada-LTS\tomcat\conf.

2. Open it with any available text editor.

3. Delete whole `<Resource>` block. File should look similar to image below:

<img width="450" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/f6eedfcf-bed6-4549-9a4e-2c13e626a9ed">

4. Save file and you are done. This should help with database information mismatch.

#### Setting start up type to manual for Tomcat service

After installing Scada on Windows you should have 4 icons on desktop. One of the is service manager. To turn on manual start up:

1. Launch **Scada-LTS service manager** 

2. Go to general tab and select **manual** from **Startup type:** droplist.

<img width="450" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/530898d6-26c6-4348-b629-8d3655eb5690">

3. Now you shouldn't have problem with launching and controlling Tomcat from IntelliJ level.

### jSerialComm - Configuration [↑↑↑](#table-of-contents)

Scada-LTS installer automatically installs jSerialComm.jar to your project. This .jar file will automatically select and load the correct native jSerialComm library for your platform and architecture.

In case of any problems with this library we refer to [official sources](https://fazecast.github.io/jSerialComm/) and their [Troubleshoot](https://github.com/Fazecast/jSerialComm/wiki/Troubleshooting) section.

***

# 2. Database [↑↑↑](#table-of-contents)

## 2.1 MySQL Client [↑↑↑](#table-of-contents) 

### Installation [↑↑↑](#table-of-contents) 

&nbsp;&nbsp;&nbsp;&nbsp;Download [Windows DBeaver Installer](https://dbeaver.io/files/dbeaver-ce-latest-x86_64-setup.exe), run it and wait for it to finish. To launch it use desktop icon.  

### Configuration [↑↑↑](#table-of-contents) 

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

## 2.2 MySQL Server - Configuration [↑↑↑](#table-of-contents) 


* ### Setting password for root

1. In DBeaver at left side in **Database Navigator** tab right-click on **scadalts** and select **Set as default**.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/d14ccf38-f6f5-4a9a-8c2d-4e98a5838f2f" width="450">

2. In tool bar located on top press dropdown arrow next to **SQL** and select **New SQL script**, script window should appear on the right.

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/a9064bdf-2b99-4aec-97b1-5c8dbbc8f212" width="450">

3. Copy two lines from below to script execution window and press **Execute SQL script** icon (<img width="11" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/e182eccd-0141-43ce-8ab5-3dcd0cbfab47">)

    ```sql
    ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
    FLUSH PRIVILEGES;
    ```  
![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/a5f6089d-ac1d-4956-a02f-4b5a362f5299)

4. After these steps password for root should be set.

* ### Changing default database port to 3306

1. Navigate to your Scada-LTS installation location, head to mysql folder (Default path: `C:\Program Files\Scada-LTS\mysql`) and edit **my.ini** file with any text editor.

2. Change `port=XXXX` to `port=3306`

3. This will help with running application correctly in IntelliJ software.

* ### Restarting MySQL server after modifications.

Scada installer should have created two icons on your desktop called **Start/Stop MySQL Community Server 8.0**. In order to restart your MySQL server:

1. Run **Stop MySQL Community Server 8.0** as administrator.

2. And than run **Start MySQL Community Server 8.0** as administrator.

    This should apply all changes you have made to MySQL server.

# 3. IntelliJ [↑↑↑](#table-of-contents)

1. Download desired version of IntelliJ [here](https://www.jetbrains.com/idea/download/?section=windows), run it and wait for installation to finish.

2. After installation is completed, on welcome screen select "Create New Project" and select "Get from VCS".

3. Choose repository URL and use Git Version Control. Paste the URL of the Scada-LTS project from below and click "Clone" button.

    `https://github.com/SCADA-LTS/Scada-LTS.git`

    > If there is a privilege dialog, click "Trust this project" button to load the gradle configuration.  
    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gradle will load the dependencies and prepare project for development. (It may take a while)

4. After everything loads, in Project tab, go to gradle > wrapper > gradle-wrapper.properties and change version of your gradle to 7.1.

5. Make sure to change your indent settings to be same as on Github repository, so code will be clean and easy to read. First, locate a indent configuration button in bottom right corner of your IDE.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/895642b9-15de-4d12-bd03-d810f0b9fcee)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tabs and Indents window should pop up, make sure to uncheck "Use tab character", your configuration should look like this:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img width="402" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/3f3fae3d-86c4-4aca-ae65-4cf8ec0a34f9">

## 3.1 Node.js [↑↑↑](#table-of-contents)

To install Node.js on Windows:

1. Download Node.js intaller from this website [Node.js](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started-Development-%E2%80%90-Windows#current-technology-stack-table)

2. Launch installer, choose install location.

3. When this window appears remember to choose "Will be installed on local hard drive" on *Add to PATH*.

<img width="381" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/f2ebe8e3-76e0-4a00-8325-bbef9639fbe8">

4. Proceed until installation is finished.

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

### Granting Access to a Scada-LTS Folder

1. Go to Scada-LTS folder location. (Default path: C:\Program Files)

2. Right click on Scada-LTS folder and select **Properties**.

3. Go to **Security** tab and press **Edit...**.  
![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/e31aa38d-aca0-4e47-b0a0-790765b39b98)

    If you don't see the user you want to grant access to on the list **Group or user names:**, you can add it by following instructons below:

    * In the **Edt...** menu press **Add...**

    * In the **Enter the object names to select** area type your user's name and press Check Names and press **Ok**.

    ![Animation](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/e90021de-8718-4896-870d-864669830cdb)

4. Select from the **Group or user names:** list, the user to whom you want to grant access.

5. In **Permissions for _username_** tab mark **Modify, Read & Execute, List Folder Contents, Read, Write** in **Allow** column, than press **Apply** and **OK**.

![Animation2](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/30daded9-af43-4383-8815-f47937406417)

6. Wait for the window, that is executing granting access to disapear and you are done.

### Problems with file encoding 

If you are getting some file encoding errors e.g.: `unmappable character (0x98) for encoding windows-1250` here is quick solution:

1. In IntelliJ, go to _Help_ > _Edit Custom VM Options..._

![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/f01692ea-4d3b-466a-8410-27702590f84f)

2. Add following line to file that just showed up:

* `-Dfile.encoding=UTF-8`

After editing your .vmoptions file, it should look like this:

![image](https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/b0f2fa6d-e98f-439a-b6ca-d5c1198d1897)

3. Restart your IntelliJ to apply the changes

# 4. Docker Compose [↑↑↑][↑↑↑](#table-of-contents)

## 4.1 Installation [↑↑↑](#table-of-contents)

1. Go to https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe and download **Docker Desktop Installer**

2. Launch installer.

3. Mark "Use WSL 2 instead of Hyper-V (recommended)" checkbox, otherwise you might have problems with virtualization.

    > NOTE: If you don't see the checkbox and you are having trouble launching Docker, go to [Troubleshoot](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started-Development#troubleshoot) section below.

4. Wait until insallation is finished and restart your PC.

## 4.2 Launching [↑↑↑](#table-of-contents)

1. Download [docker-compose.yml](https://raw.githubusercontent.com/SCADA-LTS/Scada-LTS/develop/docker-compose.yml) file to desired folder.

2. Right click on the folder where your _docker-compose.yml_ file is and press _Open in Windows Terminal_ and run:
```console
docker-compose up database
```
3. In second terminal and same location:
```console
docker-compose up scadalts
```   
> NOTE: You have to wait for `docker-compose up database` to finish, otherwise errors may appear.

After setup is finished you should be able to access Scada-LTS via web browser by typing `localhost:8080/Scada-LTS` URL in search bar.

## 4.3 Troubleshoot [↑↑↑](#table-of-contents)

Most common problem with Docker is disabled Virtualization, to turn it on you have to make sure that your processor supports virtualization and turn it on in BIOS settings. 

For Intel Processors virtualization technology in BIOS should be called:

* Virtualization Technology (VT-x)  
or  
* Intel Virtualization Technology (Intel VT)  

For AMD Processors virtualization technology in BIOS should be called:

* AMD Virtualization (AMD-V)  
or  
* AMD SVM (Secure Virtual Machine)

To check where exactly to look for such setting in BIOS check check documentation of your motherboard/laptop manufacturer.

> NOTE: For basic intructions how to enable virtualization you can try visiting [this](https://support.bluestacks.com/hc/en-us/articles/360058102252-How-to-enable-Virtualization-VT-on-Windows-10-for-BlueStacks-5) website and follow the instructions.

:warning: **Remember** to follow docker's instructions firstly, if they don't help proceed with further instructions.

If your docker doesn't work after first executing its instructions, you can try enabling and disabling certain Windows features.

* **Windows 10** - Enabling features from image below might help with virtualization errors.

If there is "Hyper-V" feature on your list, disable it.  

<img src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/e40ac46d-5724-4a74-960b-c40106a85a1e" width="450">  

To enter Windows features window type in bottom search bar "Turn Windows features on or off" and press enter.

# 5. Tips for developers [↑↑↑](#table-of-contents)

## Building the application [↑↑↑](#table-of-contents)

To build the application on your own environment you can use Gradle.We provide example scripts that can be used inside Scada-LTS project to perform specific operations. Commands with their explanations are listed below.

### 5.1 Gradle Tasks [↑↑↑](#table-of-contents)

To run Gradle Task you have to use gradle version 7 or similar with Java version 11. It should also work on other versions but you have to change the targetVersion in build.gradle file.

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

## 5.2 Error: Address already in use - terminating OpenJDK processes [↑↑↑](#table-of-contents)

This error occurs when you try to start new instance of Scada-LTS while other Java virtual machine is still working. This error occurs only in Widnows and there is easy fix for it:

1. Open task manager (You can use this key combination: Ctrl+shift+esc)

2. Look for **OpenJDK** processes and terminate them. Example:

<img width="450" alt="image" src="https://github.com/SCADA-LTS/Scada-LTS/assets/56111976/a84b96b4-75b5-4881-938a-377ad1e28656">

3. After that, you should be able to launch Scada-LTS with no error.

## 5.3 IntelliJ plugins [↑↑↑](#table-of-contents)

### Sonarlint

1. In any IntelliJ project go to: File > Settings > Plugins and select Marketplace.

2. In search bar type Sonarlint an press Install next to it.

3. IntelliJ will ask you to restart it. 

4. After restart your plugin is set and ready to go.

# 6. SeroUtils library license [↑↑↑](#table-of-contents)

Matthew Lohbihler [matthew@serotonin.ai](mailto:matthew@serotonin.ai) has granted us permission to use the SeroUtils.jar library for ScadaLTS team. ScadaLTS team can use the code seroUtils without limitation.

Fragement with the correspondence of Grzegorz Bylica and Matthew Lohbihler:

> "(...) The good news is that you may hereby and without limitation use the seroUtils code as you like. (...)"