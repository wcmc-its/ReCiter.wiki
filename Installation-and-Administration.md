# Server installation

## Installation prerequisites:
1. Install [jdk 8] (http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html) or higher.
2. Install `git`.
3. git clone `https://github.com/wcmc-its/ReCiter.git`

## To run ReCiter on your local machine, please do the following.

3. Import project into your favorite IDE.
4. Run `Application.java`.

## Deploying and running on a Unix server.
To deploy ReCiter onto a Unix server, please follow the below steps.

3. Do `cd installation location`.
4. Do `mvn spring-boot:run`.

# Client installation

There are two main options for running ReCiter on your local machine. If you just want to use ReCiter for author name disambiguation you might wish to run it as a standalone tool. If you want to contribute to ReCiter or if you are using it for research, you may choose to install and run it within Eclipse, an integrated development environment (IDE).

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