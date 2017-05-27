## How to run WMP


WMP is a multi-application environment that encompasses a number of web services, so this page describes how it could be properly run. 


## Project structure


Currently WMP consists of the following applications:
* db-diagram-service -- a back-end service providing data and CRUD-like operations for diagrams
* db-user-service -- a back-end service providing data and CRUD-like operations for users
* db-robot-store-service -- a back-end service providing data and CRUD-like operations for robots (was used only in RobotStore project)
* auth-service -- a web service providing authentication and authorization facilities for all other services
* dashboard-service -- a web service providing a dashboard for RobotStore project
* editor-service -- a web service for diagram editors and other modeling tools. Currently acts as a web version of TRIK Studio IDE, but will be refactored someday soon.
* selector-service -- a service which provides selectors for web-services. It is used because of GUI-testing.   


_db-*_ services start as stand-alone applications, while auth-service, dashboard-service and editor-service require an instance of tomcat web server to run. selector service starts separately as a spring boot application.   


## Maven profiles 
There are currently two ways to run tomcat-based services.


1. Run them all on one instance of tomcat server. 
2. Run each of the services on a separate tomcat server.


The first option is available with _"one-tomcat-for-all"_ Maven profile and is active by default (if you don’t specify the profile explicitly). To start separate tomcat servers use _“different-ports"_ or _"travis"_ Maven profile (this is the profile that Travis CI and production servers are meant to use).


See examples of running the services below.

### Manual console run


If the goal is to just start everything once, the console way is the simplest. Use `mvn exec:java -P <profile>` command for each _db-*_ service, `mvn tomcat7:run-war-only -P <profile>` for all other services and `mvn spring-boot:run` for selector-service. For example, this is exactly how Travis CI starts the services (see [Travis config file](https://github.com/qreal/wmp/blob/master/.travis.yml#L45) file for complete commands list). 


However if you want to restart the services (e.g. while developing one of them), this approach is not not very useful since you have to kill the process to restart the service.

### Manual run from IDEA using Maven goals


All profile setup and service running activities could be performed using IDEA's _Maven Projects_ tab.

[[/images/maven-profiles.png]]

To run the service (expect selector-service) double click `exec:java` or `tomcat7:run-war`/`tomcat7:run-war-only` goals (`tomcat7:run-war-only` goal just starts the web server and `tomcat7:run-war` performs _install_ goal before). 


[[/images/maven-goal-run.png]]


[[/images/maven-tomcat-run.png]]

To run selector-service do following steps.

1. Click the `Execute Maven Goal` icon.

[[/images/maven-execute-goal.png]]

2. Enter the command `spring-boot:run`.

[[/images/maven-execute-boots.png]]
 
This will create more usable environment: IDEA will create a tab for each maven goal run and all of them can be shut and re-run separately. 


### Automatic run from IDEA using Multirun plugin


Install Multirun IDEA plugin (_Settings -> Plugins_).


Using _Maven Projects_ tool window or _Run -> Edit Configurations_ window create one run configuration for each maven goal that need to be run. Add maven goals (click the `+` top-left icon, select _Maven_). When done _Edit Configurations_ window should look like this:


[[/images/maven-config.png]]

Tomcat configuration should look like this:

[[images/tomcat-config.png]]

Create a new Multirun run configuration (click the `+` top-left icon, select _Multirun_). Add all maven configurations in the _Choose configurations to run_ window. The order of the configurations matters, to work correctly _tomcat_ should be **the last one** in the list. Set the delay value into 2-3 seconds (should be even more if your hardware is super slow).


[[/images/multirun-config.png]]


To start everything just run this newly created Multirun configuration. IDEA should start a tab for each running sub-configuration. 

Keep in mind that `git clean` command deletes all run configurations, so if you plan to do it regularly, you better backup your .idea/workspace.xml file.


**NOTE:** current Multirun version has some issues with re-using tabs when re-running the configuration, so be careful to stop everything using _Run -> Stop Multirun_ command. _Run -> Stop_ could also be used if the goal is to start everything and restart only some services later using their own (not Multirun-based) configurations.


