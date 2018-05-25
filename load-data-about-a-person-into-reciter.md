#
Running for a target author

When you run ReCiter it will perform a name-based query to PubMed \(and optionally, Scopus\) to retrieve articles that may belong to the target author. It then evaluates the retrieved articles to determine which of them match the target author, then outputs the result.

In typical use, data about target authors are automatically added to the ReCiter database on a routine basis. The automated scripts to perform these operations can be installed by a system administrator and invoked on a recurring basis by using the [Cron](https://en.wikipedia.org/wiki/Cron) time-based job scheduler.

If you wish to run ReCiter for an individual person \(target author\) you must first ensure that there is data corresponding to the target author's UID in the `identity` collection in MongoDB. To do so using MongoChef, click on IntelliShell and enter this command `db.identity.find()`, then click the "Execute entire script" button \(the round button with a triangle\), or press F5:

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/Intellishell.png]]

This will display MongoDB documents corresponding to all of the UIDs currently in the database.

Note that loading person data into ReCiter is performed by the class `Uids.java` at `src/main/java/reciter/Uids.java`. This class includes a list of UIDs. The Uids.java class iterates through these UIDs line by line and retrieves corresponding data from institutional databases \(in the case of Weill Cornell, LDAP and Oracle\).

To run ReCiter for a target author on your local machine:

1. In Eclipse, add the UID that you want to test into the string array in `src/main/java/reciter/Uids.java`.
2. Start the Spring application \(the Tomcat server that invokes the ReCiter code\) by running `/src/main/java/reciter/Application.java`. In Eclipse, right-click on "Application.java" and select "Run As", then "Java Application".
3. Once the ReCiter server is running, to run analysis for a target author, point your browser to `http://localhost:8080/reciter/analysis/by/cwid?cwid=uidhere` \(replace "uidhere" with the UID for which you'd like to run analysis\). This will launch reciter.controller.application.java as a Java application and will display the results in the browser window.

In addition to displaying the results in the browser window, ReCiter also outputs the results to the `analysis` collection in MongoDB. Instructions on querying this collection are available [here](query-the-mongodb-database.md).

Additional API calls are described [here](reciter-api.md).
