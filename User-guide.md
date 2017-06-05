# Info-Evaluation installation guide

## Requirements
* Jdk 8
* Maven command line
* npm
* Git
* node.js version 6.10.3- you can download from [here](http://nodejs.org/)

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

### Running the project
* Open the terminal in the Info-Evaluation folder and run 
`$ mvn spring-boot:run`
* Open another terminal window in Info-Evaluation/GUI and run
`$ ionic serve`