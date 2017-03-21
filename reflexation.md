### Reflection on the previous semester:
We had big assignments and therefore each one could take a couple of weeks. In order to show that we are making progress each week the assignments should be separated into smaller tasks which are achievable in a span of a week.

### Documentation standards:
There is a need to look at all our current classes and add @Author, @Since and a short Description. 
Each function that may be unclear for a person working on the project should have documentation on it.
Keep using this standard for the rest of the projcet

### Code conventions:
We'll keep using spartanizer however we choose to disable the dollars and cents.

### Keeping track of errors and exceptions that occured on runtime:
We'll keep a single log file which will include - date, time, execption, stack calls
(In addition, if an error occurs the user will be notified)
	
### Architecture changes:
In the previous semester we used a local DB server. In order to allow users to share more data and to avoid installation complications we need to use a global DB instead.

### Test conventions:
In addition to testing using jUnit we decided to add the use of mockito and DI
we'll use at least 70% of code coverage (the exact percentage will be determined later)
	
### Important to do this week: 
Make sure maven commands run from the command line	

### Current work that we talked about during the last week of the semester:
* the CoreNLP library loads slowly, load the GUI in a seperate thread
* create a loading screen with a message to the user that the library/program is loading. Add an animation
* add an option for the user to input his/hers own analysis if he/she thinks the one he/she got is incorrect