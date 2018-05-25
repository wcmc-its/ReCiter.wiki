#
Starting the database

To start the database:

* Open a terminal window and navigate to the directory where you installed mongodb. For example:
`cd /Users/myid/databases/mongodb-osx-x86_64-3.2.8/bin`

![](/assets/cd-mongodb.png)

* Start the database by indicating the path where you have installed the database, using a command like this:
`./mongod --dbpath /Users/myid/databases/mongodb-osx-x86_64-3.2.8/data/db` \(replace `/Users/myid/databases/mongodb-osx-x86_64-3.2.8/data/db` with the path to the database on your machine\)
![](/assets/Screen Shot 2017-02-03 at 3.10.36 PM.png)

* Change to the mysql directory on your local machine:
`cd /usr/local/mysql/support-files`
![](/assets/cd-mysql.png)
* Start the mysql server:
`./mysql.server start`
![](/assets/mysql-server-start.png)