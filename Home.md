Welcome to the ReCiter wiki!

Documents available in the wiki are viewable in the navigation bar on the right.

When <a href="../docs/Data_flow_ReCiter.pptx" download>implemented at WCMC</a>, ReCiter will populate the PubAdmin Database.

## Pseudocode
Target individuals are extracted from institutional databases. For each target from a given list, publications are retrieved from a given publication source, sorted and partitioned into groups with different purported authorship. The publications ultimately assigned to each target individual are contained in the attribution group that best matches the characteristics of the target.

1. Append publication data from scholarly databases (Scopus and Medline) to local institutional database
2. Select target individuals from local database with accompanying descriptive information. 
3. Identify articles for each target individual:
  1. Retrieve a publication set for a given target from the local database.
  2. Sort the publication set according to completeness of target name and citation content. 
  3. Partition the publication set into attribution groups (identities), such that each group is likely to share the same author, as follows: For each publication in the publication set:
    1. Choose candidate groups out of all the attribution groups already formed.
    2. Select the attribution group that best matches the given publication (if any).
    3. Add the publication to the attribution group (or start a new group).
    4. Select the attribution group that is the best match for the given target.

## Data retrieval
The source files inside the package <b><i>main.pubmed.parser</b></i> handles the XML parsing and storage of PubMed data. The main purpose of this package is to handle an user's query for a given last name and first initial. For example, suppose we want to retrieve all publications for a researcher <i>"Paul Albert"</i>, a user would provide the last name <i>"Albert"</i> and first initial <i>"P"</i> along with the cwid <i>"paa2013"</i>. Searching for the first initial broadens the search criteria so that we will not miss retrieving publications where the researcher name is only <i>"P. Albert"</i> The cwid is needed so that we can use it to create a unique xml file name.

The query method works as follows:

The example code belows shows the first part <b>Search ("Albert", "P", paa2013)</b>:

Supply the arguments in the Eclipse workspace as follows:

Run the the supplied code above with the arguments. In this case we can see that the execution time was around seven seconds.


## Random forest classifier
Random forest classifier consists of multiple decision trees. The output from each of these decision trees are tallied and the outcome is the majority vote of the list of outputs. More information can be found on the <a href="http://en.wikipedia.org/wiki/Random_forest">random forest page in wikipedia</a>. In the ReCiter case, each cwid (researcher) can have its own random forest classifier. The data consists of publications retrieved using "last name, first initial" query from PubMed. A list of gold standard pmids are also known for this researcher. The data is split into training and testing. The positive examples consist of researcher's publications. The decision trees can select important terms within a corpus of terms in training data that clearly identifies positive correlation. The use case of this classifier is to classify any future publications.