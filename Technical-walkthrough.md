![ReCiter architecture](https://github.com/wcmc-its/ReCiter/blob/master/ReCiter%20Architecture.png)
## Components of ReCiter
The code for ReCiter consists of four main parts: database storage utilities, PubMed retriever and parser, Scopus retriever and parser, and ReCiter algorithm.

## ReCiter constants
ReCiter constants are as follows
* cluster threshold similarity
* target person to cluster
* cluster threshold value
* hierarchical agglomerative clustering (HAC) value
* similarity vectors
  * affiliation
  * co-authors
  * journals
  * keywords

## ReCiter class descriptions and completeness
| Class | Lines of code | Description | Completeness |
|--------------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| AbstractCosineSimilarity | 16 | Abstract class that implements DocumentSimilarity; calculates cosine similarity between two DocumentVectors. | Completed. Requires Testing. |
| ArticleCompleteness | 8 | Computes completeness with respect to ReCiterArticle article and ReCiterAuthor target. | Completed. |
| AuthorAffiliation | 18 | Getter and setter for author affiliation. | Completed. |
| AuthorName | 289 | Completed. Requires Testing. |  |
| Clusterer | 21 | Constructs a String from last name and first initial into a format that can be used to search the name in PubMed; matches two names accounting for variants; performs partial match on part of a name; returns name variants. |  |
| CosineSimilarity | 30 | Calculates cosine similarity between two DocumentVectors. | Completed. Requires Testing. |
| DocumentIndexReader | 143 | Checks whether cwid has been indexed before; creates directory if the directory cwid doesn't exist; opens the indexer; initializes all the document terms (for Sparse vector index); reads the indexed files into a ReCiterDocument; gets PMID of current article; creates a new ReCiterDocument; adds the DocumentVector (sparse vectors containing feature data) to current ReCiterDocument; reads the co-authors; creates new co-authors; adds them to list. | Requires Testing. Need to add logging. |
| DocumentIndexWriter | 134 | Writes Lucene indexes. | Requires Testing. Need to add a boolean to choose custom stemming or default Lucene stemming. |
| DocumentTerm | 189 | All document terms for a feature. Includes word to document map of which documents have particular words. Initializes allAuthorTerms by reading from index. | Completed. Requires Testing. |
| DocumentTranslator | 85 | Converts a ReCiterArticle to a Lucene Document; returns a Lucene Document which contains Fields corresponding to the fields of the ReCiterArticle object. Fields in Lucene Document are PMID, author, article title, journal title, keywords, and affiliations. | Completed. Requires Testing. |
| DocumentVector | 88 | Includes PMID of the ReCiterArticle, term to frequency map, type of vector, sparse vector containing frequency of the term, and DocumentVectorSimilarity similarity measure. | Completed. |
| DocumentVectorGenerator | 89 | Creates a DocumentVector for a specific field of a ReCiterArticle; creates a document array of a specific ReCiterArticle. | Need to add an option to allow for an user to select between TF-IDF weighting and unweighted terms. |
| DocumentVectorSimilarity | 12 | Calculates similarity between two document vectors. | Completed. |
| MaxCosineSimilarity | 33 | To be updated | Completed. Requires Testing. |
| ReCiterArticle | 123 | Defines ReCiterArticle object; articleID, articleTitle, articleCoAuthors, journal, articleKeywords, completenessScore, articleCompleteness, documentVectors, documentSimilarity | Completed. |
| ReCiterArticleCoAuthors | 49 | Defines ReCiterArticleCoAuthors object, an ArrayList of ReCiterAuthor objects | Completed. |
| ReCiterArticleKeywords | 51 | Provides methods for handling ReCiter keywords | Completed. |
| ReCiterAuthor | 26 | Defines ReCiterAuthor object consisting of AuthorName and AuthorAffiliation | Completed. |
| ReCiterCluster | 156 | Calculates the similarity of two clusters; calculates the similarity between a ReCiterArticle and a ReCiterCluster; checks whether the current cluster contains an author who has a name variant of that of the target author; gets the number of matching co-authors (excluding the target author) for each of the articles in the current cluster; returns the maximum number of matching co-authors among the articles in the current cluster. | Requires extensive testing. |
| ReCiterClusterer | 315 | Initializes finalCluster map data structure; performs hierarchical agglomerative clustering; identifies candidate clusters; if groups have matching co-authors, selects the group that has the most matching names; if two or more have the same number of co-authors, selects the one with the highest matching score; if groups have no matching co-authors, selects the group with the highest match based on cosine similarity, provided that the score exceeds a given threshold; computes co-author matches of current article with all current clusters. | Requires extensive testing. |
| ReCiterCompleteness | 36 | Implements ArticleCompleteness; calculates completeness given a ReCiterArticle and ReCiterAuthor | Completed. Requires Testing. |
| ReCiterJournal | 20 | ReCiterArticle journal field | Completed. |
| ReCiterArticleTitle | 21 | ReCiterArticle title field. | Completed. |
| WeightedCosineSimilarity | 55 | Computes cosine similarity between two documentVectors with respect to affiliation, article title, journal title, and keyword. | Completed. Requires Testing. |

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

![eFetch process](https://github.com/wcmc-its/ReCiter/blob/master/img/eFetch.png)

The example code belows shows the first part <b>Search ("Albert", "P", paa2013)</b>:

```
public class PubMedXmlFetcherExample {
    public static void main(String[] args) throws MalformedURLException, IOException, SAXException, ParserConfigurationException {
        if (args.length != 3) {
            System.out.println("Please enter last name, first initial, and cwid");
        } else {
            String lastName = args[0];
            String firstInitial = args[1];
            String cwid = args[2];
            PubmedXmlFetcher fetcher = new PubmedXmlFetcher();
            long startTime = System.currentTimeMillis();
            fetcher.fetch(lastName, firstInitial, cwid); // should store xml for this person.
            long stopTime = System.currentTimeMillis();
            long elapsedTime = stopTime - startTime;
            System.out.println("Total fetch time: " + elapsedTime + " ms.");
        }
    }
}
```
Supply the arguments in the Eclipse workspace as follows:
![ReCiter run configurations in Eclipse](https://github.com/wcmc-its/ReCiter/blob/master/img/run_config.png)
Run the the supplied code above with the arguments. In this case we can see that the execution time was around seven seconds.

![ReCiter execution time](https://github.com/wcmc-its/ReCiter/blob/master/img/exec_time.png)

Now we should be able to see the xml files in the directory <i><b>data/xml/paa2013</b></i>. The file name should be <i>"paa2013_0.xml"</i>. I will explain why the underscore part in a bit. The following screen snippet should show you where to find this file:

![Location of downloaded XML files in Eclipse](https://github.com/wcmc-its/ReCiter/blob/master/img/xml_file.png)

That's it!

Now we will get into the gritty details of the retrieval process.

The PubMed retrieval works in two steps. The first step relies on the ESearch query. The ESearch query returns a webenv (which is a unique id that PubMed gives you so that you can retrieve your xml files) See this link for more information on PubMed query formats: http://www.ncbi.nlm.nih.gov/books/NBK25499/. An example ESearch query is the following:

<a href="http://www.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmax=1&usehistory=y&term=Kukafka%20R[au]">http://www.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmax=1&usehistory=y&term=Kukafka%20R[au]</a>

Putting this into your browser should produce something similar to the following (your webenv value is probably different):

![XML files in Eclipse](https://github.com/wcmc-its/ReCiter/blob/master/img/xml_url.png)

Now we can use this webenv value (NCID_1_2018526_130.14.22.215_9001_1425247118_1494784469_0MetA0_S_MegaStore_F_1) to retrieve our desired XML contents for the "Kukafka, R."

<a href="http://www.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?retmode=xml&db=pubmed&retstart=retstart&retmax=retmax&query_key=1&WebEnv=webenv">http://www.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?retmode=xml&db=pubmed&retstart=retstart&retmax=retmax&query_key=1&WebEnv=webenv</a>

You should replace the value "retstart=retstart" which is the starting UID (unique PubMed id for a publication) with some sensible value (for example 1) and "retmax=retmax" (maximum number of retrieved UIDs) with some value that's suitable (ie: doesn't crash your browser). A value of 100 is fine although PubMed's maximum value for retmax is 10,000. You can try to load 10,000 publications into your browser, but most of the time it won't work.

Now we can get into the question of what happens when a query returns more than 10,000 records. For example, we might be interested in retrieving the XML contents for Yi Wang with this query "Wang Y[au]." As of the time of this writing, the number of publications is 70294 which is a lot of publications! In this case, we will retrieve all these publications 10,000 at a time. This explains the underscore part in the xml file names. For example, the xml files for Wang Y[au] will look like this:

![Appearance of XML files in Eclipse](https://github.com/wcmc-its/ReCiter/blob/master/img/xml_files_downloaded.png)

The time to retrieve will depend on the network speed. I was able to retrieve all 70,294 publications in under 10 minutes. Of course, one can parallelize these steps to make it faster, but it's currently not implemented.

```
public class ScopusXmlFetcherExample {
    public static void main(String[] args) {
        if (args.length != 3) {
            System.out.println("Please enter last name, first initial, and cwid");
        } else {
            String lastName = args[0];
            String firstInitial = args[1];
            String cwid = args[2];
            ScopusXmlFetcher fetcher = new ScopusXmlFetcher();
            long startTime = System.currentTimeMillis();
            fetcher.fetch(lastName, firstInitial, cwid);
            long stopTime = System.currentTimeMillis();
            long elapsedTime = stopTime - startTime;
            System.out.println("Total fetch time: " + elapsedTime + " ms.");
        }
    }
}
```
### Scopus

The Scopus XML fetcher should be able to fetch XML data from Scopus by providing the PMID of an article.
Specifications for Scopus XML parser:


The code for Scopus currently only fetches affiliation information by PMID. An example of Scopus fetching the affiliation is the following. The data fetched by Scopus is stored in data/scopus.

## ReCiter algorithm

The file <i>ReCiterExample.java</i> provides an example of how the code the set up and run. The file <i>config.properties</i> provides a list of configuration settings.

<i>config.properties</i>:

1. <i>cwid</i>: cwid of the person
2. <i>firstName</i>: first name of the person
3. <i>middleName</i>: middle name of the person
4. <i>lastName</i>: last name of the person
5. <i>authorAffiliation</i>: author affiliation of the person
6. <i>authorDepartment</i>: department which the person is associated (not currently used in code)
7. <i>performRetrievePublication</i>: true if user would like to retrieve the publications for the user
8. <i>performRetreiveScopus</i>: true if the user would like to retrieve the Scopus publications
9. <i>useStemming</i>: true if the user would like to use stemming

The ReCiter algorithm uses Lucene for indexing the fields.

It uses the following function to index a particular Lucene document.

```
public void index(Document document) throws IOException {
    luceneIndexWriter.addDocument(document);
}
```
Now we can use a Lucene IndexReader to read out the relevant information for a given article.

### Lucene IndexReader

```
public DocumentVector[] getDocumentVectors(IndexReader indexReader, int documentID, DocumentTerms documentTerms) throws IOException {
         
        DocumentVector[] docVectorArray = new DocumentVector[4];
         
        int maxDocs = indexReader.maxDoc();
         
        docVectorArray[0] = createDocumentVector(
                indexReader.getTermVector(documentID, DocumentVectorEnum.AFFILIATIONS.name()), 
                documentID, DocumentVectorEnum.AFFILIATIONS, documentTerms, maxDocs);
         
        docVectorArray[1] = createDocumentVector(
                indexReader.getTermVector(documentID, DocumentVectorEnum.ARTICLE_TITLE.name()), 
                documentID, DocumentVectorEnum.ARTICLE_TITLE, documentTerms, maxDocs);
         
        docVectorArray[2] = createDocumentVector(
                indexReader.getTermVector(documentID, DocumentVectorEnum.JOURNAL_TITLE.name()),
                documentID, DocumentVectorEnum.JOURNAL_TITLE, documentTerms, maxDocs);
         
        docVectorArray[3] = createDocumentVector(
                indexReader.getTermVector(documentID, DocumentVectorEnum.KEYWORDS.name()), 
                documentID, DocumentVectorEnum.KEYWORDS, documentTerms, maxDocs);
         
        return docVectorArray;
    }
```
Algorithm: The algorithm uses the object ReCiterCluster to represent a cluster of articles. The class ReCiterClusterer performs the clustering on these articles:

### ReCiterCluster
```
public class ReCiterCluster {
    private final int clusterID;
    private List<ReCiterArticle> articleCluster;
    ...
}
```

The following function iterates through each article and tries to assign this article to a cluster.

```
public void cluster(List<ReCiterArticle> articleList, ReCiterAuthor targetAuthor) {
    ReCiterArticle first = articleList.get(0);
    ReCiterCluster firstCluster = new ReCiterCluster();
    firstCluster.add(first);
    finalCluster.put(firstCluster.getClusterID(), firstCluster);
    for (int i = 1; i < articleList.size(); i++) {
        ReCiterArticle article = articleList.get(i);
        int selection = selectCandidateCluster(article, targetAuthor);
        if (selection == -1) {
            // create its own cluster.
            ReCiterCluster newCluster = new ReCiterCluster();
            newCluster.add(article);
            finalCluster.put(newCluster.getClusterID(), newCluster);
        } else {
            finalCluster.get(selection).add(article);
        }
    }
}
```