# Connecting to the database

Once you have a MongoDB database set up and started, you can connect to it using MongoChef. This document describes how we connect to the MongoDB database at Weill Cornell. These steps may serve as a model for connecting to the database at your institution.
In order to connect to the Mongo Server on reciter.med.cornell.edu, we follow these steps:
1. VPN into Weill Cornell network.
2. Once it's installed, open MongoChef and go to 'File' -> 'Connect' -> 'New Connection'
3. Edit 'Server' tab as follows: 
![](https://cloud.githubusercontent.com/assets/5439378/19215719/d93b43a0-8d73-11e6-8dd5-64dc0e4acc03.PNG)
4. Edit 'Authentication' tab as follows:
![](https://cloud.githubusercontent.com/assets/5439378/19215728/16deca9c-8d74-11e6-9453-0f7b1f915ba4.PNG)
5. Edit 'SSH Tunnel' tab as follows: (Replace 'SSH User name' with your UNIX username)
![](https://cloud.githubusercontent.com/assets/5439378/19215739/4cff2b9e-8d74-11e6-83db-ebf7409cec8c.PNG)
6. Click 'Test Connection' and enter your UNIX password.
7. Connection should be successful.
![](https://cloud.githubusercontent.com/assets/5439378/19215751/8b6ef67a-8d74-11e6-8aa8-41bbce482209.PNG)
9. Do a simple query on collection 'testcollection'.
![](https://cloud.githubusercontent.com/assets/5439378/19215779/4f7390ee-8d75-11e6-9457-b6826388ce7b.PNG)
