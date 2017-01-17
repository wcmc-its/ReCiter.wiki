This page describes how, once information retrieval is complete, ReCiter employs a series of strategies to match publications to target authors.

| Phase |Description |Strategies |
|------|----|------|
|**1. Cluster Creation**     | Independent of what is know about the target author, group articles in clusters in cases where articles share distinctive characteristics. |<ul><li>Coauthor clustering</li><li>Journal clustering</li></ul> |
|**2. Cluster Selection**      |Use what is known about a person (e.g., email address) to select matching clusters.      |<ul><li>Email matching</li><li>Department matching</li><li>Known co-investigator</li><li>Common affiliation</li><li>[Article size](#article-size)</li></ul> |
|**3. Individual Article Selection** |Select articles that were not picked up during cluster selection. |    |
|**4. Individual Article Removal** |Remove individual articles that are unlikely matches. |<ul><li>[Year discrepancy](#year-discrepancy)</li><li>[Remove by name](#remove-by-name)</li></ul>     |
|**5. Matching MeSH Major** |Add articles that share MeSH major terms with selected articles. |<ul><li>[MeSH Major](#5-matching-mesh-major)</li> |


# 1. Cluster Creation


# 2. Cluster Selection

## E-mail

For each author in the article that we are examining, the algorithm checks the author's affiliation (from both PubMed and Scopus), and if the affiliation contains the target author's email formats i.e, cwid + one of "@med.cornell.edu", "@mail.med.cornell.edu", "@weill.cornell.edu", or "@nyp.org", then it adds 1 to the output score.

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

# 3. Individual Article Selection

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



## Article size

Some people have relatively unique names. Using number of candidate records as an indication, we can be more aggressive in assuming such people wrote an article.

If a target author has < 200 candidate publications, assume that such a person wrote it in these circumstances:

1. Matching full first name (Richard Granstein, e.g., 6605225), or
2. Matching first initial and middle initial (RD Granstein, e.g., 8288913), or

If a target author has < 500 candidate publications, assume that such a person wrote it in these circumstances:

1. Full first, middle initial, and last name match, and
2. Matching institutional affiliation

Example: Richard D. Granstein, e.g., 6231484, or Carl F. Nathan, e.g., 3989315)

See [ArticleSizeStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/articlesize/strategy/ArticleSizeStrategy.java)

# 4. Individual Article Removal

## Year discrepancy

See [YearDiscrepancyStrategy.java] (https://github.com/wcmc-its/ReCiter/blob/a216dbfe6a658599bb1cff671ea978d02376ee34/src/main/java/reciter/algorithm/evidence/targetauthor/degree/strategy/YearDiscrepancyStrategy.java)
### Bachelors

Check the difference between journal publication year of the article and the target author's year of bachelor's degree.  If the candidate article is published any more than one year prior to their bachelor's degree, remove the article from the selected cluster.

### Doctoral

Check the difference between journal publication year of the article and the target author's year of terminal or doctoral degree.  

* If the doctoral year is < 1998 and if the difference is < -6, then this article is removed.
* Else if the doctoral year is >= 1998 and if the difference is < -13, then this article is removed.

This variability was included because starting around 1998, doctoral students became much more likely to author articles with their names indexed as co-authors.


## Remove by name

This strategy works by comparing going through each article in the already selected clusters with the target author's information and removes the article based on the series of conditions. It's best to check the logic from the code.

See [RemoveByNameStrategy.java](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/name/RemoveByNameStrategyContext.java) 


# 5. Matching MeSH Major

National Library of Medicine indexes articles with the MeSH vocabulary. In cases where a MeSH term is judged to be especially relevant to an article, the major designation is also added. 

We have noticed that a given author tends to be recurrently indexed with the same MeSH major terms. As an example, Ronald G. Crystal has published 123 papers in which "adenoviridae" is an indexed MeSH major term. Only 19,097 articles have been so indexed. Dr. Crystal personally accounts for over 0.6% of all papers. That is a lot!

The MeSH major strategy works as follows:
* Identify papers in the non-selected group that share MeSH major terms with those in the selected group.
* Count up how often that term is used in the selected pile. Suppose, in all the other selected articles, a MeSH major is used 12 times.
* Look up how common that MeSH major terms is used in PubMed. Suppose there are 2,000 papers in all of PubMed that also have that term.
* Multiple 12 * 10,000 (a constant) and then divide by 2,000. If the resulting number exceeds some threshold (currently 0.4), then move the article into the selected pile.

See [MeSHMajorStrategy.java](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/article/mesh/strategy/MeshMajorStrategy.java) 
