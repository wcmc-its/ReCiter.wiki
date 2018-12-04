ReCiter ships with a set of microservices, each of which accomplishes function. For example, the `/reciter/identity/` API allows you to update identity information in the Identity DynamoDB table.

Most experienced developers will choose to interact with ReCiter's APIs through the command line. To understand what the APIs are and how they function, developers can refer to this article and to the Swagger-based user interfaces.


## Using Swagger

ReCiter comes with Swagger, a toolset that provides a user interface with helpful cues for how to interact with the application's RESTful APIs. 

Upon navigating to the Swagger webpages, administrators can:
- browse through the different APIs
- review the data model associated with the API
- select different parameters
- input different values
- click execute and see the resulting output in JSON format
- view how the different selected parameters and values can be put together in the form of a Curl command or URL request




## Identity controller

The following APIs come with the [main ReCiter codebase](https://github.com/wcmc-its/ReCiter).

### /reciter/find/identity/by/uid/

- **Purpose:** retrieve identity information from DynamoDB for a single identity
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html#/identity-controller/findByUidUsingGET`
- **Key parameters:** uid (primary identifier for the user)

### /reciter/find/identity/by/uids/

- **Purpose:** retrieve identity information from DynamoDB for a single identity
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html#/identity-controller/findByUidsUsingGET`
- **Key parameters:** uids (primary identifier for the user) separated by comma

### /reciter/identity/

- **Purpose:** update identity information in DynamoDB 
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html#/identity-controller/addIdentityUsingPOST`
- **Key parameters:** all fields in the Identity table


### /reciter/save/identities/ (How is this different than above?)

- **Purpose:** update identity information in DynamoDB 
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html#operations-identity-controller-saveIdentitiesUsingPUT`
- **Key parameters:** all fields in the Identity table


## ReCiter controller

The following APIs come with the [main ReCiter codebase](https://github.com/wcmc-its/ReCiter).


### /reciter/feature-generator/by/uid 

- **Purpose:** Output suggestions for a given user ID including article metadata, evidence, and evidence scores
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html#operations-re-citer-controller-runFeatureGeneratorUsingGET`
- **Key parameters:** The following options that can be passed in as parameters at runtime.
  - **uid** - unique institutional identifier associated with your target person; no default
  - **totalStandardizedArticleScore** - final standardized score on a scale of 1-10 for each candidate article for your target author; a score of 5 would only return articles that had a score of 5 or greater; the raw score (totalArticleScoreNonStandardized) is mapped to this score using the thresholds defined in the standardizedScoreMapping parameter in application.properties. If you do not select a score, the system defaults to only suggest articles that have a standardized score of greater than or equal to totalArticleScore-standardized-default.
  - **useGoldStandard** - assertions that your target author did or did not write an article are store in the GoldStandard table in DynamoDB. You have two options for electing how such assertions are used: 
    - Option #1: AS_EVIDENCE - assertions are used during cluster scoring (as opposed to clustering); in cases where we know a candidate article was written by an author, the score of every other article in that cluster increases; in cases where we know a candidate article was not written by an author, the score of every other article in that cluster decreases  
    - Option #2: FOR_TESTING_ONLY - assertions are not used during cluster scoring; they only come into play once it's time to determine whether an article is a true positive, false positive, true negative, or false negative
  - **filterByFeedback** - allows you to specify articles by the type of feedback you have on record in the GoldStandard table; you have the option to return varying combinations of articles that are accepted, rejected, and/or null 
  - **analysisRefreshFlag** 
    - Option #1: if "TRUE", ReCiter will re-compute analyses; this is useful if you're changing settings in application.properties
    - Option #2: if "FALSE", ReCiter will not re-compute its suggested publications unless there are no existing analyses as stored in DynamoDB's Analysis table and/or S3
  - **retrievalRefreshFlag**
    - Option #1: "ALL_PUBLICATIONS" reruns the search returning all publications
    - Option #2: "ONLY_NEWLY_ADDED_PUBLICATIONS" runs the search but only for publications that returned since the last time the search has been run; this option was put in place to allow institutions to easily run ReCiter on a daily basis for thousands of users without having re-retrieve all the existing articles
    - Option #3: "FALSE" does not do any new search



## Gold standard

- **Purpose:** 
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html`
- **Key parameters:** 


## Scopus

- **Purpose:** 
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html`
- **Key parameters:** 


## PubMed

- **Purpose:** 
- **URL:** `https://[application-subdomain].[Amazon-region].elasticbeanstalk.com/swagger-ui.html`
- **Key parameters:** 






/reciter/feature-generator/by/uid
This api generates all the suggestion for a given uid along with its relevant evidence.

/reciter/goldstandard/
Update the goldstandard by passing GoldStandard model(uid, knownPmids, rejectedPmids)

/reciter/goldstandard/
Update the goldstandard by passing a list of GoldStandard model(uid, knownPmids, rejectedPmids)
This api updates the goldstandard by passing list of GoldStandard model(uid, knownPmids, rejectedPmids).

/reciter/goldstandard/{uid}
Get the goldStandard by passing an uid
This api gets the goldStandard by passing an uid.






/reciter/retrieve/articles/
Retrieve Articles for all UID in Identity Table
This API retrieves candidate articles for all uid in Identity Table from pubmed and its complementing articles from scopus

/reciter/retrieve/articles/by/uid
Retrieve Articles for an UID.
This API retrieves candidate articles for a given uid from pubmed and its complementing articles from scopus