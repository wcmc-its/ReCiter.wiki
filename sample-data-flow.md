# Data flow

## Sample ReCiter integration – system architecture

The below diagram describes how Weill Cornell uses ReCiter in our publication management workflow. It illustrates how data flow between institutional databases, ReCiter, PubMed and (optionally) Scopus, and collections in the ReCiter database.

1. ReCiter retrieves Scopus data, PubMed data, and institutional data about authors on a recurrent basis, and stores it in the database. \(Please note that use of Scopus is optional. In one experiment at Weill Cornell, we found that using Scopus data improved algorithm recall by approximately 5% and precision by 0.2%, when compared against using PubMed data alone.\)
2. ReCiter conducts analysis daily and outputs results to the database.
3. We are developing a web interface to ReCiter, planned for release by the end of 2017. This web interface will interact with the ReCiter RESTful API.

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/ReCiter_data_flow_20170202.gif]]