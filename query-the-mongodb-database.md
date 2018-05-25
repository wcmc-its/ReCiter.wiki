# Querying the database

To query the database:

* Open MongoChef.
* Click the "Connect" button and connect to the database.
* Click the IntelliShell button.
* In the window that appears, type your query. \(A list of queries can be found in the ReCiter project at src/main/resources/mongo\_sample\_queries/useful\_queries.js. You can access this file on GitHub [here](https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/mongo_sample_queries/useful_queries.js).\)
* To execute the query, click the "run query" button \(the blue circle with a triangle on it\).

# Examples of queries

Note: the below examples are to illustrate how to run selected queries found in the `useful_queries.js` file mentioned above. The examples are also described in `useful_queries.js`.

## Viewing data

### Count the total number of UIDs in the identity collection

To obtain a count of the total number of UIDs \(documents\) in the identity collection:

```javascript
db.identity.count();
```

### View available data for all UIDs

```javascript
db.identity.find();
```

### View available data for a given UID

To view all available data for a given UID, query the `db.identity` collection:

```javascript
db.identity.find({"_id": "rgcryst"});
```

### View available data for a given PMID

To view all available data for a given PMID, query the `db.pubmedarticle` collection:

```javascript
db.pubmedarticle.find({"_id": 18341570});
```

### View the PubMed search strategies for a given UID

To view the PubMed search strategies for a given UID, query the `db.esearchresult` collection:

```javascript
db.esearchresult.find({"uid": "wcb2001"});
```

## Working with identity data

### Inserting an identity

To insert an identity, use a `db.identity.insert` query:

```javascript
db.identity.insert({
"_id": "jil3004",
"authorName":
{
"firstName": "Jie",
"firstInitial": "J",
"middleName": "",
"middleInitial": "",
"lastName": "Lin"
},
"email": [
"jil3004@med.cornell.edu"
]
});
```

### Deleting an identity

To delete an identity, use a `db.identity.deleteOne` query:

```javascript
db.identity.deleteOne({"_id": "jil3004"});
```

### Updating an identity

To update an identity, use a `db.identity.update` query:

```javascript
db.identity.update(
{"cwid": "jil3004"},
{
$set: {
email: ["jie265@gmail.com"]
}
}
);
```

## Working with the gold standard

### Get a list of all UIDs in the gold standard

To see a list of all UIDs in the gold standard, query the `db.goldstandard` document:

```javascript
db.goldstandard.find();
```

### Get a list of all PMIDs in the gold standard for a given UID

To see a list of PMIDs in the gold standard that are assigned to a given UID:

```javascript
db.goldstandard.find({"_id" : "rak2007"});
```

### Update the gold standard for a given UID

To add a list of articles to the gold standard for a given UID, do an update on the `db.goldstandard` collection:

```javascript
db.goldstandard.update({"_id": "rgcryst"}, {$addToSet: {"knownPmids": {$each: [
NumberLong(26771416),
NumberLong(26116571),
NumberLong(26728717)
]}}});
```

### Add or remove single articles to/from the gold standard

To add or remove PMIDs to/from the gold standard, use the `db.goldstandard.update` query.

For example, to add PMID 26976629 to the gold standard for UID 'cnathan':

```javascript
db.goldstandard.update({"_id": "mlg2007"}, {$addToSet: {"knownPmids": NumberLong(26898884)}});
```

To remove the erroneous PMID from the gold standard for UID 'cnathan':

```javascript
db.goldstandard.update({"_id": "cnathan"}, {$pull: {"knownPmids": [26976629]}});
```

### Determine whether a given PMID is assigned to a given UID

To determine whether a given PMID is assigned in the gold standard to a given UID:

```javascript
db.goldstandard.find({"_id": "rgcryst", "knownPmids": {$in: [NumberLong(26927796)]}});
```

## Working with analysis results

### Access ReCiter's verbose log

After running ReCiter you can access detailed information on ReCiter's logical processing operations by querying the `recitercluster` collection. This query will return all documents in the collection:

db.recitercluster.find({})

You may find it useful to select "JSON View" when viewing the results of this query.

Among the fields in this output is `esearchResults`, which includes the following information:

* pubmedSearchQuery (list of queries submitted to PubMed for retrieval)
* email (query + count of results returned)
* initial name lookup (query + count)
* query for people with a lot of candidate records (query + count)
* query where retrieving new name variant (query + count)
* additionalNameAliasesRetrievedFromEmailLookup (list of name aliases)

`esearchResults` may be useful for determining how many PubMed articles were retrieved for a given strategy.

### Determine the average precision and recall of an analysis

After running ReCiter you can query the `db.analysis` collection to determine the average precision and recall:

```javascript
db.analysis.aggregate([
{
$group: {
_id:null, precision: {$avg:"$analysis.precision"}, recall: {$avg:"$analysis.recall"}
}
}
]);```
```

### Display the results of the analysis for a given UID

To display the results of the analysis for a given UID:

```javascript
db.analysis.find({"_id": "rbaergen"});
```

### Query and filter analysis results

To identify UIDs matching a desired threshold for precision and recall, query the `analysis.precision` and `analysis.recall` documents.

For example, to find all UIDs with a precision of less than 0.1:

```javascript
db.analysis.find({"analysis.precision": {"$lt" : 0.1}});
```

To find all UIDs with a recall of less than 0.1:

```javascript
db.analysis.find({"analysis.recall": {"$lt" : 0.1}});
```


