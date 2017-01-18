The API calls are for running three jobs:
1. Update identity information for a given UID<br>
Sample URL:
2. Retrieval of PubMed (and, optionally, Scopus) articles<br>
Sample URL: http://localhost:8080/reciter/retrieve/article/by/uid?uid=myuid
3. Run analysis for a given user ID<br>
Sample URL: http://localhost:8080/reciter/analysis/by/cwid?cwid=wcb2001
4. Run analysis for all user IDs<br>
Sample URL:

To operate the ReCiter RESTful API from a web browser:
1. Open a web browser
2. Ensure that you are able to connect to a ReCiter server, either one running on your local machine or one running on a remote server
3. Compose the URL that corresponds to the type of job you would like to run
4. Enter the URL into the browser
5. The results will display within the browser
6. To run analyses on the results, run queries to the MongoDB
