# Querying PubMed

The code used to query PubMed is in the Java class [PubMedArticleRetriever](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/pubmed/retriever/PubMedArticleRetriever.java).

The Java class that stores the results of the query is [PubMedQueryResult](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/xml/retriever/pubmed/PubMedQueryResult.java).

Sample JSON code corresponding to this class is as follows:

```
{
"cwid": "wcb2001",
"pubMedQueryResults": [
{
"query": "wcb2001@med.cornell.edu", // query used to retrieve
"numResult": 2, // number of results
"used": true // was this query used (since ReCiter used two different types of queries, one with first name and another with first initial, we need a boolean to decide which one was used. However, this does not apply to email queries).
},
{
"query": "wcb2001@med.cornell.edu",
"numResult": 0,
"used": false
}
],
"esearchPmid": {
"pmids": [ // pmids retrieved using email strategy
11381530,
15465317
],
"retrievalStrategyName": "EmailRetrievalStrategy",
"retrievalDate": { // retrieval date
"dayOfYear": 332,
"dayOfWeek": "SUNDAY",
"dayOfMonth": 27,
"monthValue": 11,
"year": 2016,
"month": "NOVEMBER",
"hour": 15,
"minute": 27,
"second": 35,
"nano": 338000000,
"chronology": {
"calendarType": "iso8601",
"id": "ISO"
}
}
}
```