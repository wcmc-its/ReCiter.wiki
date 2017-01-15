## **What is ReCiter?**

ReCiter is an algorithm and web service for making highly accurate assertions about author identity publication metadata. It may be used to keep publication lists accurate and up-to-date.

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

## Why Should My Institution Use ReCiter? 
The purpose of ReCiter is to enable rapid and accurate and complete searching for articles by specific authors who are members of your institution. 

ReCiter does this by combining publication data from PubMed and Scopus with the data you provide about your institution's own authors.

With the more complete and efficient seaches enabled by combining this data, your institution can be made more productive and save money.

ReCiter's accuracy has been measured at over 95% for current full-time faculty at Weill Cornell Medicine.

## How Can My Institution Use ReCiter? 
* Currently, we expect every institution to run its own copy of ReCiter.  
* ReCiter is currently an open source application stack.
* Your staff will need to install the application.  
* Your staff will need to populate your own system with data about your authors.

## Who Has Access to the Data? 
* Data from PubMed about published articles is already publicly available.
* Each institution can set its own access rules for personnel information that is used by ReCiter to perform its searches.
* Your ReCiter enhanced searches will be restricted to authors whose data you have populated into ReCiter.

## What if I want to use ReCiter To Search For Authors' Work From Other Institutions? 
* The decision to share informations about staff authors resides with those authors and the institutions using ReCiter.
* We would encourage institutions and their staff to consider sharing some or all of their author data for the purposes of ReCiter searches.
* In the future we plan to enhance ReCiter to facilitate this type of data sharing

## What Additional Data About Authors Does ReCiter Use? 
* name variants (such as nicknames, name changes, spelling irregularities, etc) 
* current and former institutional affiliation and department
* e-mail addresses
* citizenship
* graduation year
* co-authorship 
* journal publication patterns

## A Use Case: 
**You wish to search for articles by Andrew Schwartz (not his real name! ) who currently works at Harvard, but used to work at Union County Community College.**

* The PubMed interface will retrieve over 3,500 results when searching for "A Schwartz" as an author.
* **Most of these are NOT from the A Schwartz we are looking for!**
	*  It will show results for all people who are named "A. Schwartz".  
	*  You *could* filter the search by Harvard University, but then would have to search again for works written for other institutions.  
	* You would also *have to research A. Schwartz* to identify those past affiliations.
		* LinkedIn anyone? 

### The ReCiter system can handle that search for you in one go, quickly and accurately.



************************

<br><br><br><br><br><br><br>





We are currently working on a GUI front end for ReCiter.  

As of this moment, ReCiter provides a JSON data feed for all searches and inquiries against its database.

We support two methods of working with ReCiter:

* **stand-alone**, for users only, and
* **with Eclipse IDE** for those who want to help develop ReCiter or read its source code.

### Installation as Stand-Alone:
#### Prerequisites: 
1. Java version 8+
2. Spring Boot framework.

## WE NEED TO : 
* explain how to install Maven and Spring-Boot and what they are.
* explain java install
* directions for Windows ( install bash? or instructs for win shell ) 
Try installing on a 'naive computer'

**ALSO System requirements.**


1. Open a bash terminal.
2. Navigate to an installation directory of your choosing.
3. Clone the source with: ```git clone https://github.com/wcmc-its/ReCiter.git```
4. Enter the cloned directory with: ```cd ReCiter```
5. 










Currently, all requests create a JSON formatted data set which you can use for any 

In order to fully use ReCiter, you will need 
