# Welcome to the ReCiter Wiki!

## **Why ReCiter?**

ReCiter uses institutional data to make inferences regarding author identity. ReCiter is designed for use with PubMed data.

## **What are the basic technologies used in ReCiter?**

* MongoDB. Used by ReCiter to store data about researchers and publications.
* Java. ReCiter's main computation logic is written in Java.
* Spring Framework. Java-Based Application framework used to handle REST APIs and server requests.


## **What are data sources that are used by ReCiter for computation?**
* PubMed.
* Scopus (optional). Bibliographic database used to harvest affiliations – this is especially useful for cases where affiliation data is not present in the PubMed record.
* Institution specific data.

## **What are the system requirements?**

## **How do I use ReCiter?**

You'll need to install MongoDB on a server, get a copy of the source code, import data into MongoDB and start the Spring Boot application.

## **How accurate is ReCiter?**

Accuracy depends on the amount of data available to ReCiter. Certain types of data have greater disambiguation power than others. Data on ReCiter's accuracy at Weill Cornell is available at https://figshare.com/articles/Update_on_ReCiter_Author_Disambiguation_Engine/3750003.

## **Who do I contact for help with ReCiter?**

## **License**

# Installation
* [[Server Installation]]
* [[Client Installation]]
* [[Database Installation]]

# Importing data
* _[Searching PubMed article data](db.esearchresult)_
* _[Identity metadata](db.identity)_
* _[Importing MeSH terms](db.meshterm)_
* _[Importing PubMed article data](db.pubmedarticle)_
* _[Importing Scopus article data](db.scopusarticle)_

# Connecting to Server
[[Connecting to Mongo on server]]

# Technical Walkthrough
A walkthrough of how ReCiter operates, including pseudocode, is provided at _[Technical walkthrough](Technical-walkthrough)_.

# History of ReCiter
The original vision for ReCiter is at _[Original vision](original-vision)_. Details on the plan for implementing ReCiter at WCM are at _[Implementation of ReCiter at WCMC](Implementation-of-ReCiter-at-WCMC)_.

[_Downloads and additional documentation_](Downloads-and-additional-documentation) provides details on files that are required when developing specific functions within ReCiter. Links to the relevant issue(s) are provided.

[Error analysis](Error-analysis) provides background on the process of enumerating and documenting errors in ReCiter output, describes error types, and outlines a strategy of improving system performance by identifying and acting on the most common types of errors. A record of ReCiter's overall performance when run against the reference standard is at _[Log of performance](Log-of-performance)_. As of April 2015, we have begun investigating the use of various _[Machine learning approaches](Machine-learning-approaches)_ to improve overall performance.

In this project some issues involve adding functionality to improve the performance of the algorithm. These issues are to be closed when either 1) A significant improvement in performance is achieved; or 2) It is determined that the enhancement is not likely to achieve a significant improvement in performance. _[Archived and completed issues](Archived-and-completed-issues)_ is a list of issues, for reference, that were addressed before ReCiter was moved to GitHub in April 2015.