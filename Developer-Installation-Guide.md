# Info-Evaluation Developer installation guide

## Requirements
* JDK 8 : <br/>
  Install using the following command: <br/>
  `sudo apt install git`

* Maven command line <br/>
  Install using the following command: <br/>
  `sudo apt install maven`

* Git <br/>
  Install using the following commands: <br/>
   `sudo apt-get update ` <br/>
    `sudo apt-get install git`
* Curl <br/>
  Install using the following command: <br/>
  `sudo apt install curl`
  
* node.js LTS <br/>
  Install using the following commands: <br/>
  `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
  sudo apt-get install -y nodejs`

* npm <br/>
  Install using the following command: <br/>
  `sudo apt install npm`
## What should you do?
### Installing
* Clone the project
* download the [config file](https://goo.gl/LaAujg) and put it in `src/infoeval/main/WikiData` folder
*  **IMPORTANT** : Open the terminal in `Info-Evaluation/GUI` and run the following:
* * `$ sudo npm install -g cordova` 
* * `$ sudo npm install -g ionic`
* * `sudo npm install --save-dev --save-exact @ionic/cli-plugin-ionic1@latest`
* * `$ sudo npm install -g bower`
* * `$ bower install ionic-material`
* * `$ bower install robotodraft`
* * `$ sudo npm install`
* * `$ bower install`
* * `$ sudo npm uninstall --save-dev gulp-sass`
* * `$ sudo npm install --save-dev gulp-sass@2`
* * ` sudo npm install --save-dev --save-exact @ionic/cli-plugin-gulp@latest`
* * `sudo npm rebuild node-sass`
### Running the project
`$ ionic serve`