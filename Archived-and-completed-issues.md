The following is a list of completed issues, archived from ReCiter wiki hosted at WCMC. This is for reference only:

* Move code from local SVN to GitHub (Jie)
* Make Paul and Michael administrators (Jie)
* Meet with Lucas about project management in GitHub (Paul and Michael)
* Update class model with status (Jie)
* Create code repository: Git Hub or Bit Bucket (Jie)
* Write up a paragraph or two about random forest classifier (Jie)
* Add a parameter setting to the clustering code (Jie), to allow for the person running ReCiter to specify whether ReCiter should: download articles for a given input; or grab articles from a text file or database file that contains the downloaded articles (in cases where the articles have already been downloaded recently for the name)
* Finish XML retrieval for all CWIDs (Jie): will probably need to store this in the wcmc sql database because local storage might not be enough; if local storage is not enough, need to devise a way to store and retrieve data into sql database efficiently.
* Class diagram
* Double check on if stemming is used (Michael e-mailed Jie; it is not)
* Document formal process for error analysis (Michael) 
* Performance analysis on accuracy  (Jie): Format: CWID, Name, Precision, Recall, True Positive, False Positive, True Negative, False Negative, Total Record Count
* Send Prakash short list of names to use as test cases (Michael)
* Install Perl (Jie)
* Run ReCiter locally (Jie)
* Import ProposedDatabase-Populated.sql into localhost (Jie)
* Prepare thresholds above which a new querying strategy will be used (Michael)
* Review code comments to see how it works (Jie)
* Ingest Scopus data for a name query (Prakash)
* Work with Michael to produce updated class diagram and pseudocode (Jie and Prakash)
* Send sample input data for P. Albert to Jie (Prakash)
* Add ReCiter requirements, architecture, pseudocode, and class diagram to ReCiter wiki (Michael)
* Combine vectors by adding weighted vectors together (Jie)
* Implement method to visualize true positives, false positives, etc. in reports (Jie)
* Look up affiliation on Scopus (Jie)
* Create first functioning version of basic ReCiter algorithm using PubMed directly (Jie, in progress): Pubmed XML parsing. Do not use 3rd third party DOM xml parsing. Switching to SAX parsing. (Jie, Completed); Target name (Done); Co-authors (Done); Institution name (Done); Journal (Jie, Done); Title keywords (Jie, Done); MeSH (Jie, in progress) -- Institution name from Scopus (Need to incorporate data into ReCiter Algorithm): Search by PMID -- Example of finding the affiliations for a record of PMID = 23000000 - http://api.elsevier.com/content/search/index:SCOPUS?query=pmid(23000000)&view=COMPLETE&field=affilname&apikey=e0fa610418a4859d24f2457e021aea60 -- Else search by DOI -- Example of finding of the affiliations for a record with DOI = 10.1002/ca.22295 - http://api.elsevier.com/content/search/index:SCOPUS?query=doi(10.1002/ca.22295)&view=COMPLETE&field=affilname&apikey=e0fa610418a4859d24f2457e021aea60 -- Parsing: one article might have several affiliations.
* Try machine learning approaches such as SVM or regression trees (Jie)
* TF/IDF for affiliation, title/keywords, journal (Jie)
