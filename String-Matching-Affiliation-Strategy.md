This article selection strategy works as follows:

For the article that it is currently considering, it checks its Scopus article (not PubMed) and if the Scopus article contains any of the following affiliations and the first name from the Scopus article's author matches that of the target author's, then it puts this article into a selected cluster pile.

`"weill cornell", "weill-cornell", "weill medical", "cornell medical center", "Memorial Sloan-Kettering Cancer Center", "Sloan-Kettering", "Sloan Kettering"`

[StringMatchingAffiliation.java] (https://github.com/wcmc-its/ReCiter/blob/8a33c616509e91c15d06ce648e40bab0424cd4f0/src/main/java/reciter/algorithm/evidence/targetauthor/scopus/strategy/StringMatchingAffiliation.java)