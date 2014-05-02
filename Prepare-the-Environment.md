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