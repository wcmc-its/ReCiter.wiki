# Supported environments and technical requirements

The steps required for installing ReCiter vary depending on how you wish to use the system. If you just want to use ReCiter for author name disambiguation you might wish to run it as a standalone tool. If you want to contribute to ReCiter or if you are using it for research, you may choose to install and run it within Eclipse, an integrated development environment (IDE). ReCiter can run as a server on any modern laptop or desktop computer (or on a more powerful server) (see system requirements for more details.)
The table below is a summary of the requirements for three different ways of using ReCiter.

| Environment                                                 | Java     | Git      | Maven    | MongoDB with data for target UIDs | MongoChef |
|-------------------------------------------------------------|----------|----------|----------|-----------------------------------|-----------|
| Run ReCiter locally, connecting to local MongoDB database   | Required | Required | Required | Required                          | Optional  |
| Run ReCiter locally, connecting to external database server | Required | Required | Required | N/A                               | Optional  |
| Run on external server using browser                        | N/A      | N/A      | N/A      | N/A                               | Optional  |

# Java

If you wish to run ReCiter on your local machine, you must first install Java (if it is not already installed). Alternately, you may use a browser to run an instance of ReCiter installed on a different machine accessible through your local area network or via the internet. In this case, Java is not required on your local machine. Here are instructions for installing Java, which is freely available. You will need version 8 or higher: [Java Platform, Standard Edition Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html). To ensure that all required dependencies are available at runtime, ReCiter uses the [Spring Framework](https://en.wikipedia.org/wiki/Spring_Framework) for dependency injection.

# Git

Git is the distributed version control system being used to host the code for ReCiter. If you wish to run ReCiter on your local machine (rather than simply using your browser to run an instance of ReCiter on another machine), you must first install Git (if not already installed). Here are instructions for installing [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), which is freely available.

# Apache Maven

Apache Maven is a build automation tool that ensures that additional dependencies (required code libraries) are installed automatically along with ReCiter. If you wish to run ReCiter on your local machine, you must first install Maven (if not already installed). [Apache Maven](http://maven.apache.org/install.html) is freely available.

# Eclipse

Eclipse is an integrated development environment (IDE) that may be used to build, compile, and run ReCiter. You will need [Eclipse](https://eclipse.org/), which is also freely available, if you wish to [install ReCiter as a server](installing-reciter-as-a-server) and/or contribute to the ReCiter code base.

# MongoDB

The database program that ReCiter currently employs is [MongoDB](https://www.mongodb.com/). The [database](database-installation) stores data about target authors, as well as data from PubMed and (optionally) Scopus. In addition to displaying output in the browser window, ReCiter also writes the results of its analysis to MongoDB collection. These results can in turn be [queried](query-the-mongodb-database).

# MongoChef

[MongoChef](http://3t.io/mongochef/) is a graphical user interface (GUI) that can be used to manage and query MongoDB collections. You may use MongoChef to [query ReCiter output and to carry out other operations on ReCiter data](query-the-mongodb-database). MongoChef is free for noncommercial use.