![Scada-LTS logo](http://scada-lts.org/img/Scada-LTS.png)

***
Open Source project for Supervisory Control and Data Acquisiton system. It is an Web-based, multi-platform solution to build your own SCADA environment. 

# Quick start
The easiest way to start is launch the Scada-LTS Docker image using the [instruction](https://github.com/SCADA-LTS/Scada-LTS/wiki/Run-ScadaLTS-on-docker---instruction). You can find the official Docker Images on the our [Docker Hub repository](https://hub.docker.com/r/scadalts/scadalts).  
There is also another [image repository](https://hub.docker.com/r/reggsoft/scadalts_dev) for develop versions of the Scada-LTS. Following repository contains only images for specific feature branches. 

Other way to start is cloning the repository and build it on your own. Step by step instruction how to do in on Linux was described [here](https://github.com/SCADA-LTS/Scada-LTS/wiki/Install-Scada-LTS-on-linux). 

To start using the Scada-LTS application we suggest to use ScadaBR tutorial that is available on [SourceForge](https://sourceforge.net/p/scadabr/wiki/Manual%20ScadaBR%20English%200%20Summary/). Most features are very similar to that which was presented there. Some of them may not be available or could be changed. This application has many HELP messages included so user can just read them when something is not obvious.

# Development
First time to our project? You want to start adding some awesome stuff? Firstly you have to deal with installation all required libraries and dependencies. Then if your application will have been built successfully you can start developing a new features. For people who do not know what to do at the beginning we prepared instructions for two most popular Java IDE. 
## Preparing the environment
- [Eclipse J2E IDE](https://github.com/SCADA-LTS/Scada-LTS/wiki/Prepare-environment-to-develop-(Eclipse-J2E-IDE))
- [IntelliJ Community](https://github.com/SCADA-LTS/Scada-LTS/wiki/Prepare-environment-to-develop-(IntelliJ-Community))

## Code Documentation
ScadaBR code was not well documented and the most important information was described at [CERTI ScadaBR page](https://sites.google.com/a/certi.org.br/certi_scadabr/home) and as comments inside code.  To make it easier to maintain that project by other developers we started to preparing README.md files that explains how specific feature has been implemented (eg. [System Settings in Vue.js](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/scadalts-ui/src/views/SystemSettings/README.md)) and how to use prepared interfaces. Some functions are described with JavaDoc or JavaScriptDoc but most of them are not so that could be a difficulty to start development. 

# Rules
One rule to rule them all!   
To keep our project clean we introduced some rules that should be obey. They are described in following sections:
- [Contribution rules](https://github.com/SCADA-LTS/Scada-LTS/wiki/Contributing-rules)
- [Merge conflicts](https://github.com/SCADA-LTS/Scada-LTS/wiki/Rules-of-fixing-the-conflicts-in-ScadaLTS.)
- [Unit tests rules](https://github.com/SCADA-LTS/Scada-LTS/wiki/Rules-of-writing-unit-tests-in-ScadaLTS)

# Community
If you have any question about Scada-LTS feel free to ask on [our forum](http://stackoverflow.com/questions/tagged/scadalts).  
We have a community that has developed and implemented ScadaBR and for sure will try to help you if you have any issue or questions. We will try to solve your problems and suggest the best solutions.

# Authors
[Our team](https://github.com/SCADA-LTS/Scada-LTS/wiki/The-Team) tries to provide the best user experience while you are using this application. This application is still under development but it main business core is ready to be deployed. We are fixing the bugs and we are trying to implement a new User Interface that will be intuitive, fast and reliable. 