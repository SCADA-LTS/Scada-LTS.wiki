<img src="https://github.com/user-attachments/assets/d06d59a1-0162-4b22-993e-8f9a8d5b638c" width=30% height=30%>

Open Source project for Supervisory Control and Data Acquisiton system. It is an Web-based, multi-platform solution to build your own SCADA environment. [SCADA-LTS Wiki Getting_Started](https://scadawiki.abilit.eu/mediawiki/index.php/Getting_Started)

[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/SCADA-LTS/Scada-LTS?include_prereleases&label=Latest%20Scada-LTS%20release&style=for-the-badge)](https://github.com/SCADA-LTS/Scada-LTS/releases)
![GitHub Release Date](https://img.shields.io/github/release-date/SCADA-LTS/Scada-LTS?style=for-the-badge)
![GitHub](https://img.shields.io/github/license/SCADA-LTS/Scada-LTS?style=for-the-badge)  
[<img alt="Docker" src="https://img.shields.io/badge/Scadalts%20docker%20-%230db7ed.svg?&style=for-the-badge&logo=docker&logoColor=white"/>](https://hub.docker.com/r/scadalts/scadalts)
[![Docker Image Size (tag)](https://img.shields.io/docker/image-size/scadalts/scadalts/siv_dev?color=%232496ed&label=Size&style=for-the-badge)](https://hub.docker.com/r/scadalts/scadalts)  
![Scada-LTS GH Actions Workflow](https://github.com/SCADA-LTS/Scada-LTS/actions/workflows/build.yml/badge.svg)

# Quick start
Works on:  
<img alt="Windows 10" src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
<img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
<img alt="MacOS" src="https://img.shields.io/badge/MacOS-FFFFFF?style=for-the-badge&logo=apple&logoColor=black" />
<img alt="Raspberry Pi" src="https://img.shields.io/badge/-Raspberry%20Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi"/>

## Booting the application
- **IMPORTANT**  
  If you decide to use docker in production, you need to configure volumes to permanently store data:
https://docs.docker.com/storage/volumes/

The easiest way to start with Scada-LTS is to launch the docker environment that is described inside [docker-compose.yml.zip](https://github.com/SCADA-LTS/Scada-LTS/releases/download/v2.6.17/docker-compose.yml.zip) file. You need to have a Docker engine installed on your machine.
Then you can download that file, unzip and in directory where you save that file you can type:

```shell
docker-compose up
```

That command will start "database" and "scadalts" docker containers and then you can access the application at the following address from your browser: `localhost:8080/Scada-LTS`. Default user: admin/admin.

- **IMPORTANT NOTE!**  
Sometimes "scadalts" docker container is loaded faster than the "database" so you can see that the application is not available.
To fix that problem you can start them manually in following order:
  ```
  docker-compose up database
  docker-compose up scadalts
  ```

That script download the latest stable version of Scada-LTS from our official [Docker Hub repository](https://hub.docker.com/r/scadalts/scadalts). More details how to configure the application can be found in our [docker tutorial](https://github.com/SCADA-LTS/Scada-LTS/wiki/Scada-LTS-docker-compose-tutorial).

- **Important note!**  
To download the latest version, use the `latest` tag in your `scadalts/scadalts` image name. You can also download the `nightly` version of Scada-LTS that is build from the pre-release workflow. It may not be stable but you can test the latest changes by your own.

*There is also another [image repository](https://hub.docker.com/r/reggsoft/scadalts_dev) for develop versions of the Scada-LTS. Following repository contains only images for specific feature branches.*

### Local deployment
You can download the latest Scada-LTS application `*.war` package from [release page](https://github.com/SCADA-LTS/Scada-LTS/releases).  Step by step instruction how to do in on Linux was described [here](https://github.com/SCADA-LTS/Scada-LTS/wiki/Scada-LTS-Linux-installation-tutorial). 

### Navigation within application
To start using the Scada-LTS application we suggest to use ScadaBR tutorial that is available on [SourceForge](https://sourceforge.net/p/scadabr/wiki/Manual%20ScadaBR%20English%200%20Summary/). Most features are very similar to that which was presented there. Some of them may not be available or could be changed. This application has many HELP messages included so user can just read them when something is not obvious.

#### 📚 Example scenario
**Are you new to the Scada-LTS? 👶🏻** You want to know how to use this application? No problem we have just created a basic tutorial scenario where you can follow the steps to create a fully functional Scada system. ["Home Scenario"](https://github.com/SCADA-LTS/Scada-LTS/tree/examples/doc/examples/home) will introduce you to basic business objects and show you relations within objects inside this app. 
If you do not want to create everything from scratch there is attached "Zip" file with ready configuration that you can just import into your app. 

# Social channels
[<img alt="Youtube" src="https://img.shields.io/badge/Scada%20LTS%20-%23FF0000.svg?&style=for-the-badge&logo=YouTube&logoColor=white"/>](https://www.youtube.com/channel/UCpdS61DC09NDlA11k5lfriQ)
[<img alt="Facebook" src="https://img.shields.io/badge/Facebook%20-%231877F2.svg?&style=for-the-badge&logo=Facebook&logoColor=white"/>](https://www.facebook.com/pg/ScadaLTS/posts/)
[<img alt="LinkedIn" src="https://img.shields.io/badge/-LinkedIn-blue?style=for-the-badge&logo=Linkedin&logoColor=white"/>](https://www.linkedin.com/company/abil'i.t./)


If you have any question about Scada-LTS feel free to ask on [GitHub Discussions](https://github.com/SCADA-LTS/Scada-LTS/discussions) or ask us directly on Community email <info@Scada-LTS.org> or Commercial email <info@Scada-LTS.com>..  
We have a community that has developed and implemented ScadaBR and for sure will try to help you if you have any issue or questions. We will try to solve your problems and suggest the best solutions. 

Video tutorials with example Scada-LTS configuration will be available on our [YouTube channel](https://www.youtube.com/watch?v=CMleh636cMU&list=PLcDTNW9LNZVXGB7hJdRiNn7eRSsdXVoKr).  
We try to publish also the short summary video with latest changes. Of course not every issue can be described there. If you want to be up to date with latest changes please subscribe our channel.

We have also some articles that was about latest changes in the code and project. 
That articles can be found [here on Grzesiekb](https://steemit.com/@grzesiekb/posts) profile. There you can find some explanations how specific features works.

# Development
<img alt="GitHub" src="https://img.shields.io/badge/github%20-%23121011.svg?&style=for-the-badge&logo=github&logoColor=white"/>
<img alt="Java" src="https://img.shields.io/badge/java-%23ED8B00.svg?&style=for-the-badge&logo=java&logoColor=white"/>
<img alt="Spring" src="https://img.shields.io/badge/spring%20-%236DB33F.svg?&style=for-the-badge&logo=spring&logoColor=white"/>
<img alt="Apache" src="https://img.shields.io/badge/apache%20-%23D42029.svg?&style=for-the-badge&logo=apache&logoColor=white"/>
<img alt="Vue.js" src="https://img.shields.io/badge/vuejs%20-%2335495e.svg?&style=for-the-badge&logo=vue.js&logoColor=%234FC08D"/>
<img alt="Mocha" src="https://img.shields.io/badge/-mocha-%238D6748?&style=for-the-badge&logo=mocha&logoColor=white"/>
<img alt="MySQL" src="https://img.shields.io/badge/mysql-%2300f.svg?&style=for-the-badge&logo=mysql&logoColor=white"/>

First time to our project? You want to start adding some awesome stuff? Firstly you have to deal with installation all required libraries and dependencies. To make it easier we prepared [step-by-step tutorial](https://github.com/SCADA-LTS/Scada-LTS/wiki/Getting-started---Development). Then if your application will have been built successfully you can start developing a new features. For people who do not know what to do at the beginning we prepared instructions for two most popular Java IDE. 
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


# Authors

SCADA-LTS has been developed since 2015 by the [SCADA-LTS team](https://github.com/SCADA-LTS/Scada-LTS/wiki/The-Team) on behalf of [Abil'I.T.](https://abilit.eu/index.php/home/), with the support and contributions of the open-source community.

The project is under continuous development, with a strong focus on stability, security, multipurpose usability, and long-term maintainability. Our goal is to provide a reliable, extensible, and production-ready Open Source SCADA platform for industrial automation, monitoring, data acquisition, and operational telemetry.

SCADA-LTS can also be used as an independent second source of truth in sandboxed or isolated deployments, supporting cyber-alarm functionality, emergency operation scenarios, and additional operational visibility for critical environments.

We continuously improve SCADA-LTS by modernizing the codebase, fixing bugs, addressing security issues, improving documentation, and extending the platform to meet real-world operational and security needs.
We welcome industrial community participation in shared development projects, including community-driven funding or crowdfunding initiatives for features and improvements that benefit the wider SCADA-LTS ecosystem.
