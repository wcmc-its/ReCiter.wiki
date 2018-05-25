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


text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/projects-from-git.png]]
text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/clone-uri.png]]
text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-reciter-git.png]]
text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-team-pull.png]]
text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/eclipse-run-as-java-application.png]]
text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/run-rc-browser.png]]

text

[[https://github.com/wcmc-its/ReCiter/blob/master/src/main/resources/images/reciter-ran-success.png]]
text