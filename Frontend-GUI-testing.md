
***
WMP includes GUI testing module. These tests setup Chrome browser and emulate user actions.     

It is required to have Google [Chrome browser] (https://support.google.com/chrome/answer/95346?co=GENIE.Platform%3DDesktop&hl=en-GB) installed.

### Build and run
1. [Run WMP project] (https://github.com/qreal/wmp/wiki/How-to-run)
2. Open root WMP directory in terminal
3. Type 'cd ui-testing'
4. Type 'mvn install'. It builds module and runs tests.

### Using Multirun plugin on Linux or Mac
This character proposes that Multirun plugin is already installed and used for 'all' configuration (see on [How to run] (https://github.com/qreal/wmp/wiki/How-to-run) page).

* Open terminal. 

  Type     _sudo  apt-get install curl_      if you have Linux 

  and      _brew install curl_               if you have Mac.


* Add maven configuration with command clean install -Dscanner=false and your profile.

![](https://dl.dropboxusercontent.com/u/7124053/runtests1.png)


* Add multirun configuration with all and configuration from point 1.

![](https://dl.dropboxusercontent.com/u/7124053/runtests2.png)


* If you run this configuration, it setups all modules of wmp and ui-tests them. 