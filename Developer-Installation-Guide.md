# Info-Evaluation installation guide

## Requirements
* Jdk 8 : 
  Install using the following command:
 'sudo apt install git'
* Maven command line
  Install using the following command:
  'sudo apt install maven'
* Git
* node.js LTS - you can download from [here](http://nodejs.org/)

## What should you do?
### Installing
* Clone the project
* download the [config file](https://goo.gl/LaAujg) and put it in `src/infoeval/main/WikiData` folder
* Open the terminal in Info-Evaluation/GUI and run the following:
* * `$ sudo npm install -g cordova` 
* * `$ sudo npm install -g ionic`
* * `$ sudo npm install -g bower`
* * `$ bower install ionic-material`
* * `$ bower install robotodraft`
* * `$ sudo npm install`
* * `$ bower install`
* * `$ sudo npm uninstall --save-dev gulp-sass`
* * `$ sudo npm install --save-dev gulp-sass@2`

### Running the project
`$ ionic serve`