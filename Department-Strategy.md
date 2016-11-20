The department strategy works as follows:

For each author in the article that it currently is examining, it extracts the department string using regex `Department of (.+?)[\\.,]` and check if the extracted department matches one of the departments that the target author is in. If the department strings match and the first name initials match, then it selects that entire cluster.

[DepartmentStringMatchStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/department/strategy/DepartmentStringMatchStrategy.java)