DRAFT - to be updated. MB
# Installing ReCiter as a server
ReCiter can run as a server on any modern laptop or desktop computer (or on a more powerful server) (see [system requirements] for more details.)<br>
There are two main options for running ReCiter on your local machine. If you just want to use ReCiter for author name disambiguation you might wish to run it as a standalone tool. If you want to contribute to ReCiter or if you are using it for research, you may choose to install and run it within Eclipse, an integrated development environment (IDE).

## Installation prerequisites
To install ReCiter as a server you will first need to install three freely-available tools.<br>
1. [Java Platform, Standard Edition Development Kit (JDK)] (http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html), version 8 or higher.
2. Distributed version control system [Git] (https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
3. [Apache Maven] (http://maven.apache.org/install.html) build automation tool.

## Install ReCiter as a server to your local machine
1. Open a terminal window or command prompt as follows:<br>
* If you are using a Mac (OS X), click the magnifying glass in your menu bar to open Spotlight. Enter "Terminal" in the search box and double-click the application. You can also use Finder to navigate to your Applications folder, open the Utilities folder, and then open the Terminal application.
* If you are using Windows, instructions for opening a command prompt for Windows 7, 8, and 10 are available [here] (https://www.lifewire.com/how-to-open-command-prompt-2618089).
2. Use the change directory command (`cd`) to navigate to the directory where you would like to install ReCiter. For example:<br>
`cd /Users/myaccount/reciter`
6. Enter the following command to use git to clone ReCiter to your local machine:<br>
`git clone https://github.com/wcmc-its/ReCiter.git`

## Run ReCiter on your local machine

3. Import project into your favorite IDE.
4. Run `Application.java`.

## Deploying and running on a Unix server.
To deploy ReCiter onto a Unix server, please follow the below steps.

3. Do `cd installation location`.
4. Do `mvn spring-boot:run`.

# Client installation



## Installing and running ReCiter as a standalone tool.
1. Open a terminal window.
2. Navigate to the directory where you would like to install ReCiter
3. Enter the command: git clone https://github.com/wcmc-its/ReCiter.git.
4. Start ReCiter using Spring-Boot framework by running the following command in your terminal window: mvn spring-boot:run
5. Open a web browser to run analysis: localhost:8080/reciter/all/analysis/

## Installing and running ReCiter using the Eclipse integrated development environment
1. Download the latest version of Eclipse from http://www.eclipse.org
2. Install Eclipse using the install method appropriate for your operating system
3. Run Eclipse
4. From the Eclipse Welcome screen, click on "Checkout projects from Git"
5. Click "Clone URI"
6. Click Next
7. In the "URI" box, type https://github.com/wcmc-its/ReCiter.git
8. In the Authentication panel, enter your login username and password for the GitHub repository
9. Once the ReCiter project has finished compiling, right-click on the parent directory for the ReCiter project in the Package Explorer in Eclipse and select "Team, Pull"
10. In the Package Explorer, right-click on src/main/java/reciter/Application.java and select "Run As, Java Application"
11. Open a web browser and point it to: localhost:8080/reciter/all/analysis/

# Database installation

## Installing MongoDB

Followed the steps in the [MongoDB installation page] (https://docs.mongodb.com/manual/installation/?jmp=footer) to install it onto your operating system.