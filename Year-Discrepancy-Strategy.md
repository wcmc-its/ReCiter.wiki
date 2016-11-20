Bachelors:

Check the difference between journal publication year of the article and the target author's bachelors degree year:

`difference = year - identity.getBachelor().getDegreeYear()`

If the difference is less than 1, then this article is removed.

Doctoral:

Check the difference between journal publication year of the article and the target author's doctoral degree year:

If the doctoral year is < 1998 and if the difference is < -6, then this article is removed.
Else if the doctoral year is >=1998 and if the difference is < -13, then this article is removed.

[YearDiscrepancyStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/targetauthor/degree/strategy/YearDiscrepancyStrategy.java)
