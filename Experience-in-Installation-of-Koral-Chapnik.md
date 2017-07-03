# Installation Process 
* The apk ease the user in the project installation, but it could be much easier if been in the PlayStore.
* nice if it was working for networks outside the Technion 
# Usage
nice GUI, very positive user experience.
I don't understand the advantage of your app over a simple google search or Wikipedia search.
The use cases I've run is:
1. entering into immigrated and then see information of people who don't really interesting for me.
   seems too much hard coded and not attractable for users.
2. entering into Born Before and try the following inputs:
    * empty input: message of empty input was show
    * trying to insert only one field and the massage is only missing input.
      try to be more specific with which field is empty.
    * when inserting Hebrew characters in all the fields there is still missing input massage
3. same occupation : seems pretty unnecessary. why would I be interested in couples having the same occupation?
   also seems hard coded.
4. Awards: 
   * trying to show results with empty string shows missing input massage - good.
   * inserting 1123 in the name field shows illegal input massage - good.
   * inserting "koral" shows Ambiguity massage and let me choose from all the options and pressing on Alexander Koral there is a fetching error which shouldn't be
5. Arrests: 
   * when inserting "non marley" there was a spelling error massage - good
   * when inserting "bob marley" there is results - good
6. Search for info:
   * missing input - shows relevant massage
   * inserting arbitrary letters shows input error - good
   * inserting performer, shakira shows the results - good

# Bugs
opened relevant issues:
1. when entering to immigrated, after data is loaded the loading massage didn't disappear: #322
2. when entering to Born Before and inserting Hebrew characters in all the fields there is still missing input massage instead of illegal input massage : #323
3. headers are cut: #317
4. half spinner in "show more information" option:#304
5. when inserting "koral" in Awards section and pressing on Alexander Koral there is a fetching error : #324

# Main Conclusions
* Nice GUI design, maybe too much colorful, and very nice animations any layout.
* Don't see any advantage over regular search in Wikipedia