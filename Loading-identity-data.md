Tracking down identity information can be challenging and involve a lot of institutional politics, but the more complete picture ReCiter has of an individual, the better its performance. The application supports several methods for importing identity data. See also [Getting Identity Data](https://github.com/wcmc-its/ReCiter/wiki/Getting-identity-data).

## Data model

All identity data must be prepared according to ReCiter's [Identity Data model](https://github.com/wcmc-its/ReCiter-Identity-Model).

Consistent with best practices, this data model is described at [Maven Central](https://search.maven.org/artifact/edu.cornell.weill.reciter/reciter-identity-model/). If this is confusing, one can always emulate the sample JSON that ships with ReCiter as a default (see below).

FYI - the [pom.xml file](https://github.com/wcmc-its/ReCiter/blob/master/pom.xml) must contain a reference to this artifact in order to enforce and validate the proper data model.


## Loading identity data

### Option 1. Load identity data from file at startup

In [application.properties](https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/application.properties), set the following value to true:
```
aws.dynamodb.settings.file.import=true
```

If this setting is set to true, ReCiter will look for an "identity.json" file in `/src/main/resources/files`

The current version of ReCiter comes with 21 sample identities, including some individuals who are difficult to disambiguate, which can be used for testing ReCiter's performance and accuracy.


### Option 2. Load identity data from DynamoDB

In [application.properties](https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/application.properties), set the following value to false:
```
aws.dynamodb.settings.file.import=false
```
If this setting is set to true, ReCiter will look in DynamoDB, whether DynamoDB is configured locally or on Amazon Web Services.

Obviously, in this case, you will need to develop a method for loading data into DynamoDB. At Weill Cornell Medicine, this is done with a Java-based institutional client, which updates identity data on a nightly basis.