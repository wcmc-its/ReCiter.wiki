#
Starting the database

To start the database:

* Open a terminal window and navigate to the directory where you installed mongodb. For example:
`cd /Users/myid/databases/mongodb-osx-x86_64-3.2.8/bin`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/cd-mongodb.png]]

* Start the database by indicating the path where you have installed the database, using a command like this:
`./mongod --dbpath /Users/myid/databases/mongodb-osx-x86_64-3.2.8/data/db` \(replace `/Users/myid/databases/mongodb-osx-x86_64-3.2.8/data/db` with the path to the database on your machine\)
[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/db-mongodb.png]]

* Change to the mysql directory on your local machine:
`cd /usr/local/mysql/support-files`
[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/cd-mysql.png]]
* Start the mysql server:
`./mysql.server start`
[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/mysql-server-start.png]]