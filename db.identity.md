# Java class

```java
@Document(collection = "identity")
public class Identity {

	private String cwid; // cwid of the user
	private AuthorName authorName; // name of the user
	private List<AuthorName> aliases; // aliases
	private List<String> emails; // list of emails
	private List<String> departments; // list of department
	private String title; // title of the person
	private List<String> affiliations; // affiliations
	private List<AuthorName> relatedAuthorNames; // related authors
	private List<Long> knownPmids; // known pmids.
	private List<String> boardCertifications; // board certifications
	private String citizenship; // citizenship
	private Education bachelor;
	private Education masters;
	private Education doctoral;
	private List<Grant> grants;
	private List<String> keywords;
	private List<PubMedAlias> pubMedAliases;
```
# Document json format example
```javascript
{ 
    "_id" : ObjectId("57b35b7a96126326707a8065"), 
    "_class" : "reciter.database.mongo.model.Identity", 
    "cwid" : "mbe9001", 
    "authorName" : {
        "firstName" : "Marc", 
        "firstInitial" : "M", 
        "middleName" : "B.", 
        "middleInitial" : "B", 
        "lastName" : "Ehrenpreis"
    }, 
    "emails" : [
        "mbe9001@nyp.org"
    ], 
    "departments" : [
        "Anesthesiology"
    ], 
    "title" : "Clinical Assistant Professor of Anesthesiology", 
    "affiliations" : [
        "New York Presbyterian - Queens"
    ], 
    "bachelor" : {
        "degreeYear" : NumberInt(1976)
    }, 
    "masters" : {
        "degreeYear" : NumberInt(0)
    }, 
    "doctoral" : {
        "degreeYear" : NumberInt(1981)
    }
}
```

# Sample Code
### find all identity

```javascript
db.identity.find();
```

### find a single identity
```javascript
db.identity.find({"cwid": "jil3004"});
```

### insert a document (i.e., entry)
```javascript
db.identity.insert({
"cwid": "jil3004", 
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

### deleting an entry
```javascript
db.identity.deleteOne({"cwid": "jil3004"});
```

### updating an entry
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