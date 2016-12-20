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
# JSON example
```javascript


{ 
    "_id" : ObjectId("57b35b7a96126326707a8065"), 
    "_class" : "reciter.database.mongo.model.Identity", 
    "cwid" : "mbe9001", 
    "primaryName" : {
        "firstName" : "Marc", 
        "firstInitial" : "M", 
        "middleName" : "B.", 
        "middleInitial" : "B", 
        "lastName" : "Ehrenpreis"
    }, 
    "alternateNames" : {
    	{"firstName":"Marc", "firstInitial": "M", "middleName":"Byron", "middleInitial": "B", "lastName":"Ehrenpreis"}, 
    	{"firstName":"Mark", "firstInitial": "M", "middleName":"", "middleInitial": "", "lastName":"Ehrenpreis-Smith"}, 
    }, 
    "emails" :  {
        "mbe9001@med.cornell.edu",
        "mbe9001@nyp.org"
    }, 

    "knownRelationships" : {   
    	{"name": {"firstName":"John", "firstInitial": "J", "middleName":"H.", "middleInitial": "H", "lastName":"Doe"}, "type":"advisor"}, 
    	{"name": {"firstName":"Anna", "firstInitial": "A", "middleName":"Mary", "middleInitial": "M", "lastName":"Smith"}, "type":"co-investigator"}, 
    	{"name:" {"firstName":"Peter", "firstInitial": "P", "middleName":"Mark", "middleInitial": "M", "lastName":"Jones"}, "type":"co-investigator"}
    }, 
    "grants" :  {
        "NS048120",
        "NS030687"
    }, 
    "departments" : {
        "Anesthesiology",
        "Public Health"
    }, 
    "title" : "Clinical Assistant Professor of Anesthesiology", 
    "institutions" : {
        {"New York Presbyterian - Queens", "type":"primaryAffiliation"},
        {"Weill Cornell", "type":"residency"}
        {"Hospital for Special Surgery", "type":"education"}
    }, 
    "degreeYear" : {
		"bachelorYear": NumberInt(1976),
		"doctoralYear": NumberInt(1982)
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

### insert an identity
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

### deleting an identity
```javascript
db.identity.deleteOne({"cwid": "jil3004"});
```

### updating an identity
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