# What is DBpedia?

DBpedia is a linked-data data extraction of Wikipedia. For each entry in Wikipedia
there is a suitable entry in DBpedia.
The size of the total dataset across all languages is a whopping 2.46 billion triples. 
Because it uses triples, it can be queried using SPARQL by sending query requests to dbpedia.org/sparql.

# The format of a DBpedia entry

For each entry there is a set of properties it has. For example we will show some of the
properties of Paul McCartney: 
 * Entity of Type : person
 * background: solo_singer
 * birthDate: 1942-06-18
 * birthPlace: Liverpool
 * wikiPageID: 13736167 
and many many more properties.
Each value has its tag in order to determine the type (date, integer, etc.).

# Why do we need DBpedia in our project?

Since we are dealing with queries that require information from Wikipedia, we need to use a platform 
that allows us to get data from Wikipedia- DBpedia or an API that gets the Wikipedia entries.
DBpedia has some advantages and disadvantages that we took under consideration:

## Advantages
- It is very easy to make a breadth search in order to find lists of entries that satisfies a specific condition by using SPARQL queries.
- The data in DBpedia is stored under labels which can save us some analysis work and let us focus on the massive NLP missions.

## Disadvantages
- Not all the data from the Wikipedia entry is stored in the dataset.
- The DBpedia is updated only once a year, so some of the information may be irrelevant.

In order to enjoy the advantages and avoid the disadvantages, we will combine both ways of extracting Wikipedia data.
If we have a DBpedia entry, we can use The property "wikiPgeID" in order to get the appropriate Wikipedia entry.

# How the extraction is done?

We will now show 2 examples of queries and their results:
### People who were born in Haifa before 1930:

The query:
 SELECT ?name ?birth ?death ?person WHERE {      ?person dbo:birthPlace :Haifa .      ?person dbo:birthDate ?birth .      ?person foaf:name ?name .      ?person dbo:deathDate ?death .      FILTER (?birth < "1930-01-01"^^xsd:date) . } ORDER BY ?name

The results:
![](https://cloud.githubusercontent.com/assets/23153327/24586958/3f50b29e-17b5-11e7-85e8-d6fdcec3e42d.png)

### Musicians who were born in Holon:

The query:
SELECT ?name ?birth ?description ?person WHERE {
      ?person a dbo:MusicalArtist .
      ?person dbo:birthPlace :Holon .
      ?person dbo:birthDate ?birth .
      ?person foaf:name ?name .
      ?person rdfs:comment ?description .
      FILTER (LANG(?description) = 'en') . 

The results:
![](https://cloud.githubusercontent.com/assets/23153327/24586990/054ca494-17b6-11e7-8351-c80bf3839a2f.png)