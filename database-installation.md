#
Installing the database

## Installing MongoDB

Follow the steps on the [MongoDB installation page](https://docs.mongodb.com/manual/installation/?jmp=footer) to install it onto your operating system.

## Creating Users in MongoDB

Follow the steps on [https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/](https://docs.mongodb.com/manual/tutorial/manage-users-and-roles/) to create users.

## Setting up the database

To set up the database, Install [MongoChef](http://3t.io/mongochef/) \(freely available\). Once MongoChef is installed, check the database connection is established by giving the following command in the `IntelliShell` editor window.

```
use reciter;
```

In the `Text` window, you should see the message "switched to db reciter".

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/mongochef-use-reciter3.png]]

## Importing Sample ReCiter data

The code block below contains sample data for one target author, formatted for the `identity` collection in the database. To import, run the following query in the `IntelliShell` editor window from within MongoChef:

```
db.reciter.insertOne(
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
)
```

## Importing MeSH term collection

The link to download the MeSH term MongoDB collection is [https://www.dropbox.com/s/1m9k7jvv5kyfgcw/meshterm.7z?dl=0](https://www.dropbox.com/s/1m9k7jvv5kyfgcw/meshterm.7z?dl=0)

