# Supported environments and technical requirements

The steps required for installing ReCiter vary depending on how you wish to use the system. If you just want to use ReCiter for author name disambiguation you might wish to run it as a standalone tool. If you want to contribute to ReCiter or if you are using it for research, you may choose to install and run it within Eclipse, an integrated development environment (IDE). ReCiter can run as a server on any modern laptop or desktop computer (or on a more powerful server) (see system requirements for more details.)
The table below is a summary of the requirements for three different ways of using ReCiter.

| Environment                                                 | Java     | Git      | Maven    | MongoDB with data for target UIDs | MongoChef |
|-------------------------------------------------------------|----------|----------|----------|-----------------------------------|-----------|
| Run ReCiter locally, connecting to local MongoDB database   | Required | Required | Required | Required                          | Optional  |
| Run ReCiter locally, connecting to external database server | Required | Required | Required | N/A                               | Optional  |
| Run on external server using browser                        | N/A      | N/A      | N/A      | N/A                               | Optional  |