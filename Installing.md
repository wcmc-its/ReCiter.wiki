This section describes the steps required to install and maintain ReCiter.
* [Supported environments and technical requirements](Supported-environments-and-technical-requirements)
* [Installing on a server](installing-reciter-as-a-server)
* [Installing the database](database-installation)
* [Starting the database](start-the-reciter-database)
* [Connecting to the database](connecting-to-mongo-on-server)
* [Running for a target author](load-data-about-a-person-into-reciter)
* [Querying the database](query-the-mongodb-database)
* [Configuring the application.properties file](sample-application.properties-file-format)
* [Sample data flow](sample-data-flow)


# Installing on a server

## Installation prerequisites

To install ReCiter as a server you will first need to install Java, Git, and Apache Maven, as described [here](what-is-required-for-me-to-use-reciter). These tools are freely available.

## Install ReCiter as a server without Eclipse
* Open a terminal window or command prompt as follows:

If you are using a Mac (OS X, click the magnifying glass in your menu bar to open Spotlight.

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/magnifying%20glass.png]]

Enter "Terminal" in the search box and double-click the application.

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/terminal-s.png]]

You can also use Finder to navigate to your Applications folder, open the Utilities folder, and then open the Terminal application.

If you are using Windows, instructions for opening a command prompt for Windows 7, 8, and 10 are available [here](https://www.lifewire.com/how-to-open-command-prompt-2618089).

* Use the change directory command `cd` to navigate to the directory where you would like to install ReCiter. For example: `cd /Users/myaccount/reciter`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/cd-reciter-command.png]]

* Enter the following command to use git to clone ReCiter to your local machine: `git clone https://github.com/wcmc-its/ReCiter.git`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/git-command.png]]

* Enter the following command to star ReCiter by using the Spring Boot framework: `mvn spring-boot:run`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/mvn-spring-boot-command.png]]

## Install ReCiter as a server with Eclipse

Download the latest version of [Eclipse](http://www.eclipse.org/)
* Install Eclipse using the install method appropriate for your operating system
* Run Eclipse
* From the `File` menu, select `Import`
* Click the triangle next to `Git`, then select `Projects from Git` and click the `Next` button.

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/projects-from-git.png]]

* From the Eclipse welcome screen, click on "Checkout projects from Git". (If you do not see the Eclipse welcome screen it may be accessed by selecting "Help", then "Welcome".)
* Click "Clone URI"

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/clone-uri.png]]

* Click Next
* In the "URI" box, type `https://github.com/wcmc-its/ReCiter.git`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-reciter-git.png]]

* In the Authentication panel, enter your login username and password for the GitHub repository and click the `Finish` button
* Once the ReCiter project has finished compiling, right-click on the parent directory for the ReCiter project in the Package Explorer in Eclipse and select "Team, Pull"

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-team-pull.png]]

* In the Package Explorer, right-click on `src/main/java/reciter/Application.java` and select "Run As, Java Application"

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-run-as-java-application.png]]

* After running ReCiter, you can look at the results by [querying the database](query-the-mongodb-database).

## Run ReCiter on the server

After installing ReCiter with either of the two methods above (i.e., with or without Eclipse), you can use the RESTful API to operate ReCiter.

Prior to running ReCiter, you must first [install the database](database-installation), populate it with identity data for the target author(s), and [connect to the database](connecting-to-mongo-on-server).

* To use API calls to run ReCiter, open your web browser, where you may operate ReCiter by using [API commands](reciter-api). For example, if the ReCiter server is on your local machine, to run ReCiter for all UIDs, enter the following: `localhost:8080/reciter/all/analysis/`

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/run-rc-browser.png]]

If ReCiter runs successfully, you should see the "Success" message appear in your browser window.

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/reciter-ran-success.png]]