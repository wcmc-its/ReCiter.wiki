Strategies-combined.

# Cluster selection strategies

## E-mail strategy

For each author in the article that we are examining, it checks the author's affiliation (from both PubMed and Scopus), and if the affiliation contains the target author's email formats i.e, cwid + one of "@med.cornell.edu", "@mail.med.cornell.edu", "@weill.cornell.edu", or "@nyp.org", then it adds 1 to the output score.

[EmailStringMatchStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/3b9e0b1f727f49cdf5119f314190f38ae5106e8d/src/main/java/reciter/algorithm/evidence/targetauthor/email/strategy/EmailStringMatchStrategy.java)
