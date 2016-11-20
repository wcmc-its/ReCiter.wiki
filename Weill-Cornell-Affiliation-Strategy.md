This strategy works as follows:

For each author in the article that it is currently considering, if the affiliation contains one of following (case insensitive):

`"weill cornell", "weill-cornell", "weill medical", "cornell medical center", "Memorial Sloan-Kettering Cancer Center", "Sloan-Kettering", "Sloan Kettering"`

then we select this entire cluster.

[WeillCornellAffiliationStrategy] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/grant/strategy/KnownCoinvestigatorStrategy.java)