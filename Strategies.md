This page describes strategies that may be used by ReCiter in matching publications to target authors. These strategies correspond to three operations that occur after ReCiter has finished sorting the list of articles into individual clusters. The three operations are cluster selection, article selection, and article removal.

# Cluster selection strategies

The purpose of cluster selection is to determine which group of articles (cluster), if any, corresponds to the target author.

## E-mail

For each author in the article that we are examining, it checks the author's affiliation (from both PubMed and Scopus), and if the affiliation contains the target author's email formats i.e, cwid + one of "@med.cornell.edu", "@mail.med.cornell.edu", "@weill.cornell.edu", or "@nyp.org", then it adds 1 to the output score.

Please note that use of Scopus is optional. In one experiment, we found that using Scopus data improved algorithm recall by approximately 5% and precision by 0.2%, when compared against using PubMed data alone.

[EmailStringMatchStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/3b9e0b1f727f49cdf5119f314190f38ae5106e8d/src/main/java/reciter/algorithm/evidence/targetauthor/email/strategy/EmailStringMatchStrategy.java)

## Department

For each author in the article that it currently is examining, it extracts the department string using regex `Department of (.+?)[\\.,]` and check if the extracted department matches one of the departments that the target author is in. If the department strings match and the first name initials match, then it selects that entire cluster.

[DepartmentStringMatchStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/department/strategy/DepartmentStringMatchStrategy.java)

## Known co-investigator

For each co-author in the article that it is currently examining, if the co-author's first initial and last name matches one of the known co-investigator's first initial and last name, then it selects that cluster.

[KnownCoinvestigatorStrategy] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/grant/strategy/KnownCoinvestigatorStrategy.java)

## CommonAffiliationStrategy

In cases where an author's affiliation is not listed, the presence of a co-author from a frequently collaborating institution significantly increases the likelihood that the article was written by the target author. In the case of Weill Cornell, for example, we have learned that approximately 12 percent of articles for which one or more author affiliations is the Hospital for Special Surgery, also includes at least one author from Weill Cornell. You may want to experiment with different queries to identify the effect on your gold standard.

For each author in the article that it is currently considering, if the affiliation contains one of following (case insensitive):

`"weill cornell", "weill-cornell", "weill medical", "cornell medical center", "Memorial Sloan-Kettering Cancer Center", "Sloan-Kettering", "Sloan Kettering"`

then we select this entire cluster.

[WeillCornellAffiliationStrategy] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/affiliation/strategy/WeillCornellAffiliationStrategy.java)

# Article selection strategies

The purpose of article selection is to determine whether any additional articles should be added to the cluster selected for the target author.

## String matching affiliation

For the article that it is currently considering, it checks its Scopus article (not PubMed) and if the Scopus article contains any of the following affiliations and the first name from the Scopus article's author matches that of the target author's, then it puts this article into a selected cluster pile. (Please note that use of Scopus with ReCiter is optional.)

`"weill cornell", "weill-cornell", "weill medical", "cornell medical center", "Memorial Sloan-Kettering Cancer Center", "Sloan-Kettering", "Sloan Kettering"`

[StringMatchingAffiliation.java] (https://github.com/wcmc-its/ReCiter/blob/8a33c616509e91c15d06ce648e40bab0424cd4f0/src/main/java/reciter/algorithm/evidence/targetauthor/scopus/strategy/StringMatchingAffiliation.java)

## Co-author

This strategy works by comparing the current article that we are considering and all the articles in an already selected cluster. It checks the number of mutual coauthors by checking first name, middle name, and last name. And if the number of mutual coauthors is positive, then it moves this current article into that selected cluster.

[CoauthorStrategy] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/article/coauthor/strategy/CoauthorStrategy.java)

## Journal

This strategy works by comparing the current article that we are considering with articles in an already selected cluster. It checks if the journal of the two articles match, then it checks if the two articles' target author share the same first name. If both journal and first name match, then we add this article to that cluster.

[JournalStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/article/journal/strategy/JournalStrategy.java)

## Citizenship

This strategy works by comparing each of the affiliations present in the PubMed and Scopus articles to the target author's citizenship information (string). But first it checks if any of the authors' first name in the article matches that of the target author. If it matches, then we check citizenship using string matching. (Please note that use of Scopus with ReCiter is optional.)

[CitizenshipStrategy] (https://github.com/wcmc-its/ReCiter/blob/8a33c616509e91c15d06ce648e40bab0424cd4f0/src/main/java/reciter/algorithm/evidence/targetauthor/citizenship/strategy/CitizenshipStrategy.java)

## Article size

If a person has < 200 candidate publications, assume that the person wrote it in these circumstances:

1. Matching full first name (Richard Granstein, e.g., 6605225)
2. Matching first initial and middle initial (RD Granstein, e.g., 8288913)
3. If a person has < 500 candidate publications, assume that the person wrote it in these circumstances:
Both full first name and matching middle initial (Richard D. Granstein, e.g., 6231484, or Carl F. Nathan, e.g., 3989315)

[ArticleSizeStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/dee383ebe7035efc22ca2c3968752efe3ebe41ef/src/main/java/reciter/algorithm/evidence/targetauthor/articlesize/strategy/ArticleSizeStrategy.java)

# Article removal strategies

The purpose of article removal is to determine whether any articles should be removed from the cluster selected for the target author, on suspicion that they were not actually written by the target author.

## Year discrepancy

Bachelors:

Check the difference between journal publication year of the article and the target author's bachelors degree year:

`difference = year - identity.getBachelor().getDegreeYear()`

If the difference is less than 1, then this article is removed.

Doctoral:

Check the difference between journal publication year of the article and the target author's doctoral degree year:

If the doctoral year is < 1998 and if the difference is < -6, then this article is removed.
Else if the doctoral year is >=1998 and if the difference is < -13, then this article is removed.

[YearDiscrepancyStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/targetauthor/degree/strategy/YearDiscrepancyStrategy.java)

## Remove by name

This strategy works by comparing going through each article in the already selected clusters with the target author's information and removes the article based on the series of conditions. It's best to check the logic from the code.

[RemoveByNameStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/targetauthor/name/strategy/RemoveByNameStrategy.java)