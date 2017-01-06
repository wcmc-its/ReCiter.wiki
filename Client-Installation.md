There are two main options for running ReCiter on your local machine. If you just want to use ReCiter for author name disambiguation you might wish to run it as a standalone tool. If you want to contribute to ReCiter or if you are using it for research, you may choose to install and run it within Eclipse, an integrated development environment (IDE).

## Installing and running ReCiter as a standalone tool.
1. Open a terminal window.
2. Navigate to the directory where you would like to install ReCiter
3. Enter the command: git clone `https://github.com/wcmc-its/ReCiter-AdminPanel.git`.
4. Install ReCiter using Apache Maven by running the following command in your terminal window: mvn spring-boot:run
5. Open a web browser and point it to: localhost:8080/reciter/all/analysis/

## Installing and running ReCiter using the Eclipse integrated development environment
1. Download the latest version of Eclipse from http://www.eclipse.org
2. Install Eclipse using the install method appropriate for your operating system
3. Run Eclipse
4. From the Eclipse Welcome screen, click on "Checkout projects from Git"
5. Click "Clone URI"
6. Click Next
7. In the "URI" box, type https://github.com/wcmc-its/ReCiter-AdminPanel.git
8. In the Authentication panel, enter your login username and password for the GitHub repository
9. Once the ReCiter project has finished compiling, right-click on the parent directory for the ReCiter project in the Package Explorer in Eclipse and select "Team, Pull"
10. In the Package Explorer, right-click on src/main/java/reciter/Application.java and select "Run As, Java Application"
11. Open a web browser and point it to: localhost:8080/reciter/all/analysis/