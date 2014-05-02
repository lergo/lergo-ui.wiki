# LerGo #

Welcome, LerGo developers!

This page will describe the necessary steps one should make in order to become a LerGo developer.<br>
Please don't hesitate to ask questions, suggest improvements, or even improve by yourself, this or any other page in this wiki.

## Important URLs ##
First, a list of URLs that we use:<br>
 1. The live website is http://www.lergo.org. Make sure to have a user in the system.
 1. Version Control: We manage our code on GitHub, here are the repositories: [LerGo Frontend](https://github.com/lergo/lergo-ui) and [LerGo Backend](https://github.com/lergo/lergo-ri). The main page can be found [here](https://github.com/lergo).
 1. Issue Tracking: We manage the project's issues on [Jira](https://lergoedu.atlassian.net/browse/LERGO/?selectedTab=com.atlassian.jira.jira-projects-plugin:summary-panel). If you don't have a user, create one [here](https://www.google.com/url?q=https%3A%2F%2Fid.atlassian.com%2Fprofile%2FsignUp.action%3Fapplication%3Dmac%26continue%3Dhttps%3A%2F%2Fmy.atlassian.com&sa=D&sntz=1&usg=AFrqEzdX34p_HrTY8ctrZ5_MTwrNY7PROA).
 1. CI: The projects is continuously integrated using [CloudBees](http://www.lergodev.info/#/public/about). Instructions to connecting to the CI machine can be found [here](https://sites.google.com/site/lergodevwiki/home).
 1. Discussions: Handled with [Google Groups](https://groups.google.com/forum/#!forum/lergo-dev).
 1. Some project sensitive information is documented in http://wiki.lergodev.info. You'll have to request permissions in order to read that, there we store certificates and etc.

## Contributing to LerGo ##
 1. Make sure to have accounts on GitHub and Jira.
 1. Clone [LerGo UI](https://github.com/lergo/lergo-ui.git) and [the backend](https://github.com/lergo/lergo-ri.git)
 1. Prepare the environment (see below).
 1. Run the code (see below).
 1. Once you're ready to fire, grab a ticket from Jira and get going :smiley:

## Prepare the Environment ##
This page describe the steps necessary to take in order to prepare the local developer environment.
 1. install ruby 1.8.7
 1. install node
 1. run "npm install -g yo" . This is a framework for creating/building/running node projects. it uses:
  1.yeoman for creating new files. 
  1. grunt for building
  1. bower for front end dependencie
 1. run "npm install -g generator-angular"
  1. this will install yeoman's angular generator that we use for the project. 
  1. yo angular:controller SomeName
  1. yo angular:view somePage
  1. yo angular:service SomeService
 1. go to "lergo-ri" and 
  1. run "npm install" (This will install the dependencies for the project using "node package manager". (npm))
  1. run "git submodule init"
  1. run "git submodule update"
 1. go to "lergo-ui" 
  1. run "gem install compass --version 0.12.2" (version 0.12.2 is important as later versions have an error on windows!)
  1. run "npm install" 
  1. run "bower install" (Just like npm install but for front-end dependencies)
 1. install mongodb
  1. make sure mongodb in running when you work. 

## Run the code ##
### Running from command line ###
 1. install node
 1. go to project lergo-ri. 
 1. run command "node server.js" 
 1. go to project lergo-ui
 1. run the command "grunt server"

### Running from IDE ###
#### Running from Intellij ####
 1. install "node" plugin 
 1. edit run configuration
 1. create new node configuration
 1. point to node executable if needed
 1. point to server.js file. 
 1. run "play". 