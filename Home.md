# LerGO #

Welcome, LerGO developers!<br>
LerGO is an open-source educational project, developed under the the [AGPL v3 license](http://www.gnu.org/licenses/agpl.html).

This page will describe the necessary steps one should make in order to become a LerGO volunteer developer.<br>
Please don't hesitate to ask questions, suggest improvements, or even improve by yourself, this or any other page in this wiki.

## Important URLs ##
First, a list of URLs that we use:<br>
 1. The **live website** is http://www.lergo.org. Make sure to have a user in the system.
 1. **Version Control**: We manage our code on GitHub, here are the repositories: [LerGO Frontend](https://github.com/lergo/lergo-ui) and [LerGO Backend](https://github.com/lergo/lergo-ri). The main page can be found [here](https://github.com/lergo).
 1. **Issue Tracking**: We manage the project's issues on [JIRA](https://lergoedu.atlassian.net/browse/LERGO/?selectedTab=com.atlassian.jira.jira-projects-plugin:summary-panel). If you don't have a user, create one [here](https://www.google.com/url?q=https%3A%2F%2Fid.atlassian.com%2Fprofile%2FsignUp.action%3Fapplication%3Dmac%26continue%3Dhttps%3A%2F%2Fmy.atlassian.com&sa=D&sntz=1&usg=AFrqEzdX34p_HrTY8ctrZ5_MTwrNY7PROA).
 1. **CI**: The projects is continuously integrated using [CloudBees](http://www.lergodev.info/#/public/about). Instructions to connecting to the CI machine can be found [here](https://sites.google.com/site/lergodevwiki/home).
 1. **Discussions**: Handled with [Google Groups](https://groups.google.com/forum/#!forum/lergo-dev).
 1. Some **project sensitive information** is documented in http://wiki.lergodev.info. You'll have to request permissions in order to read that, there we store certificates and etc.

## Contributing to LerGO ##
 1. Make sure to have accounts on GitHub and JIRA.
 1. Fork and clone [LerGO UI](https://github.com/lergo/lergo-ui.git) and [the backend](https://github.com/lergo/lergo-ri.git) (Check the detailed instructions in "Prepare the Environment").
 1. Prepare the environment (see [below](#prepare-the-environment)).
 1. Run the code (see [below](#run-the-code)).
 1. We are using [git-flow](http://danielkummer.github.io/git-flow-cheatsheet/) to manage the code life cycle. The feature branch should be named by the convention "lergo-XX-description", where "XX" is the JIRA issue #, eg. "[lergo-49-user-forgets-pass](https://lergoedu.atlassian.net/browse/LERGO-49)". Also, please make sure to branch from the develop, which is the most updated branch (according to git-flow).
 1. Once you're ready to fire, grab a ticket from JIRA and get going :smiley:
 1. Don't forget to follow [our coding guidelines](#coding-guidelines) :point_up:.
 1. Done coding? Issue a pull request and we will integrate your code.

## Prepare the Environment ##
This page describe the steps necessary to take in order to prepare the local developer environment.
 1. Install Ruby 1.8.7 (required for compass)
 1. Install Node.js
 1. Run "_npm install -g yo_" . This is a framework for creating/building/running Node projects. It uses:
  1. Yeoman for creating new files. 
  1. Grunt for building
  1. Bower for front end dependencies
 1. Run "_npm install -g generator-angular_"
  1. This will install Yeoman's Angular generator that we use for the project. 
  1. yo angular:controller SomeName
  1. yo angular:view somePage
  1. yo angular:service SomeService
 1. Go to "lergo-ri" and 
  1. Run "_npm install_" (This will install the dependencies for the project using "Node Package Manager". (npm))
  1. Run "_npm uninstall express_" and then "_npm install express@3.8.0_" (Downgrade Express).
  1. Run "_git submodule init_"
  1. Run "_git submodule update_"
  1. Under lergo-ri, create file "_me.json_" under "_conf/dev_" (so it would be "_lergo-ri/conf/dev/me.json_", with content similar to the file "_conf/prod.json_". Fill in the necessary details. Note that except for dbUrl, all the variables don't really matter, so you can fill whatever you want (e.g., ```hmacKey: "blabla"```).
  1. Under lergo-ri, create file "_meConf.js_" under "_conf/dev_" (so it would be "_lergo-ri/conf/dev/meConf.js_", with the following sample content (fill in the necessary details):
```
exports.cookieSessionSecret = 'Some arbitrary string that will be used as a session secret';
exports.dbUrl = 'mongodb://localhost';
exports.emailConfService = 'Gmail';
exports.emailConfUser =  'username@gmail.com';
exports.emailConfPass = 'DummyPassword';
```
**IMPORTANT NOTE**: The configuration is subject to changes, so if you get an error in the form of:
```
/home/ubuntu/lergo/lergo-ri/backend/managers/ConfManager.js:76
                        throw new Error('undefined configuration [' + i + ']');
                              ^
Error: undefined configuration [emailConfService]
    at Object.<anonymous> (/home/ubuntu/lergo/lergo-ri/backend/managers/ConfManager.js:76:10)
    at Module._compile (module.js:456:26)
```
Then check the current property names of the variable _privateConfiguration_ in the file _ConfManager.js_, and match them in meConf.js.
The email and password aren't really used right now, so you can fill in some garbage.

 1. Go to "lergo-ui" 
  1. Run "_gem uninstall sass_" and then "_gem install sass --version 3.2.18_" (sudo is needed in Linux\OS X. Also, We first uninstall sass so compass would install an older version of sass. See [this Stack Overflow discussion](http://stackoverflow.com/questions/21079342/cant-use-compass-after-installing-it))
  1. Run "_gem install compass --version 0.12.2_" (version 0.12.2 is important as later versions have an error on Windows!)
  1. Run "_npm install_" 
  1. Run "_bower install_" (Just like npm install but for front-end dependencies)
 1. Install mongodb
  1. Make sure mongodb in running when you work (execute ```mongod```, you might need to create _/data/db_ or _C:\data\db_ before that). 

## Run the code ##
### Running from command line ###
 1. Install Node
 1. Go to project lergo-ri. 
 1. Run command "_node server.js_" 
 1. Go to project lergo-ui
 1. Run the command "_grunt server_"

### Running from IDE ###
#### Running from Intellij ####
 1. Install "node" plugin 
 1. Edit run configuration
 1. Create new node configuration
 1. Point to node executable if needed
 1. Point to server.js file. 
 1. Run "play". 

## Coding Guidelines ##
1. Please adhere to conventions.
2. Follow open source development guidelines  - see below under [License](#License). 
3. Have your code thoroughly tested.
4. **Strings**: All static strings should be internationalized, even if you only "translate" them to English. To see examples, look at the files in _lergo-ui/app/translations_, and one of the HTML files which uses the translations (ie. _{{ 'some.object.path.and.property' | i18n }}_). If you choose to leave out certain languages, please report the missing languages in the pull request.


## License ##
* LerGO is an open-source educational project, run by the nonprofit organisation LerGO-Educate Yourself (R.A.) and developed under the the [AGPL v3 license](http://www.gnu.org/licenses/agpl.html). The [LICENSE.txt](https://github.com/lergo/lergo-ui/blob/master/LICENSE) file explains LerGO's license.
* By contributing code, you acknowledge that you are aware that this is an open source project, and that the contributed changes were either developed by yourself or is an imported component from other projects licensed under compatible Free and Open Source, or Free Culture, licenses (e.g. MIT, Apache, etc.).     
* In case you need to import a component from other projects licensed under open source Free and Open Source, or Free Culture, licenses, please specify the details of their licensing information in those components.