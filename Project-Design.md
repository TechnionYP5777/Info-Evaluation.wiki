![](https://github.com/TechnionYP5777/Info-Evaluation/blob/1e983efd9220666bbc1e10f129f111c4e3c24c2f/project%20design.png)

# Classes description:

## AnalyzeParagraph 
This class is in charge of getting the information we are looking for from a paragraph.
It is guaranteed that in each paragraph there is the information of exactly one tuple in the final table 
that is shown to the user. The analysis is done by the Stanford coreNLP library.
After running the analysis, this class can provide a "TableTuple" with the information from the paragraph.

## AnalyzePage
This class is in charge of parsing a source page into paragraphs so each paragraph there is the information
of exactly one tuple in the final table that is shown to the user. This class gets all the "TableTuple"s 
of all it's paragraphs, and store them in a "DataList".

## AnalyzeSources
This class is in charge of getting all the sources that are relevant and then pass them to AnalyzePage 
in order to do the analysis.
This class gets all the "DataList"s of all it's sources, and then merges them into one "DataList",
which can be provided to the GUI and DB in order to show the results to the user. 

