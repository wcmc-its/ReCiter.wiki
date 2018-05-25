# API Documentation

This section describes how to use the ReCiter RESTful API. the API is currently limited in functionality. Extending the functionality of the API is a possibility for future development.

The Java classes that handle API calls are:

* `src/main/java/reciter/controller/LdapIdentityController.java`
* `src/main/java/reciter/controller/ReCiterController.java`

To use these API calls you must be connected to a ReCiter database. Instructions for starting the database are [here](start-the-reciter-database.md).

API commands may be entered via a web browser.

## Display identity data for a given UID

To display identity data for a given UID, point your browser to `http://localhost:8080/reciter/ldap/get/identity/by/uid?uid=uidhere` \(Replace "uidhere" with the desired UID.\) This will display the data for the UID formatted as JSON in the browser window. The Java class invoked is `/src/main/java/reciter/controller/LdapIdentityController.java`.

## Download identity data for all the UIDs

An API call may be used to download identity information for all the UIDs in the list at _\*\*\_\*\*\_.java. Point your browser to: `http://localhost:8080/reciter/ldap/retrieve/test`.

# Additional API documentation

The API calls are for running three jobs:
* Update identity information for a given UID. Sample URL:
* Retrieval of PubMed (and, optionally, Scopus) articles. Sample URL: http://localhost:8080/reciter/retrieve/article/by/uid?uid=myuid
* Run analysis for a given user ID. Sample URL: http://localhost:8080/reciter/analysis/by/uid?uid=myuid
* Run analysis for all user IDs. Sample URL:

To operate the ReCiter RESTful API from a web browser:
* Open a web browser
* Ensure that you are able to connect to a ReCiter server, either one running on your local machine or one running on a remote server
* Compose the URL that corresponds to the type of job you would like to run
* Enter the URL into the browser
* The results will display within the browser
* To run analyses on the results, run queries to the MongoDB