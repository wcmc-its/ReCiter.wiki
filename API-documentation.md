The API calls are for running three jobs:
* Update identity information for a given UID. Sample URL:
* Retrieval of PubMed (and, optionally, Scopus) articles. Sample URL: http://localhost:8080/reciter/retrieve/article/by/uid?uid=myuid
* Run analysis for a given user ID. Sample URL: http://localhost:8080/reciter/analysis/by/cwid?cwid=wcb2001
* Run analysis for all user IDs. Sample URL:

To operate the ReCiter RESTful API from a web browser:
* Open a web browser
* Ensure that you are able to connect to a ReCiter server, either one running on your local machine or one running on a remote server
* Compose the URL that corresponds to the type of job you would like to run
* Enter the URL into the browser
* The results will display within the browser
* To run analyses on the results, run queries to the MongoDB