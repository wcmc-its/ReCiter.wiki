# Java class

```java
public class Identity {

	private String cwid; // cwid of the user
	private AuthorName primaryName; // primary name of the user
	private List<AuthorName> alternateNames; // aliases
	private List<String> emails; // list of emails
	private List<KnownRelationship> knownRelationships; // known relationships
	private List<String> departments; // list of department
	private String title; // title of the person
	private List<String> institutions; // institutions
	private Education degreeYear; // degreeYear
	private List<String> personTypes; // types of person: i.e., academic, academic-faculty, etc...
	private String program; // program the person is in.
	private List<String> boardCertifications; // board certifications
	private String citizenship; // citizenship
	private List<String> grants; // grants
	private List<String> keywords; // keywords
	private List<PubMedAlias> pubMedAlias; // name alias from PubMed
	private LocalDateTime dateInitialRun; // the date of the first time that ReCiter perform the retrieval
	private LocalDateTime dateLastRun; // the date of the most recent retrieval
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
    "alternateNames" : [
    	{"firstName":"Marc", "firstInitial": "M", "middleName":"Byron", "middleInitial": "B", "lastName":"Ehrenpreis"}, 
    	{"firstName":"Mark", "firstInitial": "M", "middleName":"", "middleInitial": "", "lastName":"Ehrenpreis-Smith"}, 
    ], 
    "emails" :  {
        "mbe9001@med.cornell.edu",
        "mbe9001@nyp.org"
    }, 

    "knownRelationships" : [
    	"knownRelationships" : [
            {
                "cwid" : "nyc2001", 
                "name" : {
                    "firstName" : "Noel", 
                    "firstInitial" : "N", 
                    "middleName" : "Y", 
                    "middleInitial" : "Y", 
                    "lastName" : "Calingasan"
                }, 
                "type" : "co-investigator"
            }, 
            {
                "cwid" : "yac2002", 
                "name" : {
                    "firstName" : "Yana", 
                    "firstInitial" : "Y", 
                    "middleName" : "", 
                    "middleInitial" : "", 
                    "lastName" : "Cen"
                }, 
                "type" : "co-investigator"
            }, 
            {
                "cwid" : "fbeal", 
                "name" : {
                    "firstName" : "M", 
                    "firstInitial" : "M", 
                    "middleName" : "Flint", 
                    "middleInitial" : "F", 
                    "lastName" : "Beal"
                }, 
                "type" : "co-investigator"
            }
    ], 
    "grants" :  [
        "NS048120",
        "NS030687"
    ], 
    "departments" : [
        "Anesthesiology",
        "Public Health"
    ], 
    "personTypes" : [
        "academic",
        "academic-faculty",
        "academic-faculty-weillfulltime"
    ], 
    "title" : "Clinical Assistant Professor of Anesthesiology", 
    "institutions" : [
        {"New York Presbyterian - Queens", "type":"primaryAffiliation"},
        {"Weill Cornell", "type":"residency"}
        {"Hospital for Special Surgery", "type":"education"}
    ], 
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