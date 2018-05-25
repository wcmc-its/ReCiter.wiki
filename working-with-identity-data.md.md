# Working with identity data

## Java class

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

## JSON example

```javascript
{
"_id": "ccole",
"_class": "reciter.database.mongo.model.IdentityMongo",
"identity": {
"uid": "ccole",
"primaryName": {
"firstName": "Curtis",
"firstInitial": "C",
"middleName": "L",
"middleInitial": "L",
"lastName": "Cole"
},
"alternateNames": [
{
"firstName": "Curtis",
"firstInitial": "C",
"middleName": "L.",
"middleInitial": "L",
"lastName": "Cole"
},
{
"firstName": "Curtis",
"firstInitial": "C",
"middleName": "Leland",
"middleInitial": "L",
"lastName": "Cole"
}
],
"emails": [
"sample@med.cornell.edu"
],
"knownRelationships": [
{
"uid": "rak2007",
"name": {
"firstName": "Rainu",
"firstInitial": "R",
"middleName": "",
"middleInitial": "",
"lastName": "Kaushal"
},
"type": "co-investigator"
},
{
"uid": "err2004",
"name": {
"firstName": "Elizabeth",
"firstInitial": "E",
"middleName": "R",
"middleInitial": "R",
"lastName": "Pfoh"
},
"type": "co-investigator"
}
],
"departments": [
"Office of the CIO"
],
"title": "Chief Information Officer",
"institutions": [
"Weill Cornell Medicine, Cornell University",
"NewYork-Presbyterian Hospital",
"Bowdoin College",
"Cornell University Medical College"
],
"degreeYear" : {
"bachelorYear" : NumberInt(1986),
"doctoralYear" : NumberInt(1994)
},
"personTypes" : [
"academic",
"academic-faculty",
"academic-faculty-weillfulltime",
"academic-faculty-associate",
"employee-nonacademic",
"employee-exempt",
"employee",
"affiliate",
"affiliate-nyp",
"affiliate-nyp-weillcampus-credentialed"
],
"grants" : [
"FD004494",
"HS017029",
"RR024996",
"RR029822",
"TR000457"
],
"pubMedAlias" : [
]
}
}
```