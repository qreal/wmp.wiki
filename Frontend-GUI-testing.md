
***
WMP includes GUI testing module. These tests setup Chrome browser and emulate user actions.     

It is required to have Google [Chrome browser](https://support.google.com/chrome/answer/95346?co=GENIE.Platform%3DDesktop&hl=en-GB) installed.

### Build and run
1. [[Build WMP project|How-to-build]]
2. [[Run WMP project|How-to-run]]
3. Open a terminal in the root WMP directory
4. Type 'chmod u+x Travis/callTomcat.sh'
5. Type 'cd ui-testing'
6. Type 'mvn install'. It builds the testing module and runs tests.

### Using Multirun plugin on Linux or Mac
Install and setup IDEA Multirun plugin to run all the modules (see on [[How to run|How-to-run]] page).

* Open terminal. 

  Type     _sudo  apt-get install curl_      if you have Ubuntu Linux 

  and      _brew install curl_               if you have Mac.


* Add maven configuration with command clean install -Dscanner=false and your profile.

[[images/gui-config.png]]


* Add multirun `all` configuration and configuration from point 1 to new multirun.

[[images/gui-multirun.png]]


* If you run this configuration, it runs all WMP modules and GUI-testing. 