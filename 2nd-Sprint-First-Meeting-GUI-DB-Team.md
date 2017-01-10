We've come up with this features to be implemented for this sprint, and divided them into 2 parts:

GUI:
- Adding scrolling support to the results table.
- Right click on date and reason will filter the results by its content.
- Right click on name will pop up a window having 2 options:
 filter by this name and show a personal info screen using Wiki Databases(DBPedia).
- Support filtering by value given in autocomplete textbox.
- move search button to same line with filter and sort checkboxes. 


DB:
- switch server to a cloud one.
- Now DataList will contain a key foreach record - change impl in server side and GUI. 
- function that gets a part of field value(name/date/reason) and filters the records that begin with it.
- function that gets a name and outputs a list of records: the first will be general info(name, birth year, job, victim/criminal and so on) (from DBpedia), and the other records will be events that relate to him.  
