This page describes how, once information retrieval is complete, ReCiter employs a series of strategies to match publications to target authors.

| Phase |Description |Strategies |
|------|----|------|
|**1. Cluster creation**     | Independent of what is know about the target author, group articles in clusters in cases where articles share distinctive characteristics. |<ul><li>Coauthor clustering</li><li>Journal clustering</li></ul> |
|**2. Cluster selection**      |Use what is known about a person (e.g., email address) to select matching clusters.      |<ul><li>Email matching</li><li>[Department](#department)</li><li>[Known relationship](#known-relationship)</li><li>[Common affiliation](#common-affiliation)</li><li>[Article size](#article-size)</li></ul> |
|**3. Individual article selection** |Select articles that were not picked up during cluster selection. |<ul><li>[Common affiliation](#common-affiliation)</li><li>[Common coauthor](#common-coauthor)</li><li>[Common journal](#common-journal)</li><li>[Article size](#article-size)</li></ul>   |
|**4. Individual article removal** |Remove individual articles that are unlikely matches. |<ul><li>[Degree year discrepancy](#degree-year-discrepancy)</li><li>[Remove by name](#remove-by-name)</li></ul>     |
|**5. Matching MeSH major** |Add articles that share MeSH major terms with selected articles. |<ul><li>[MeSH Major](#5-matching-mesh-major)</li> |


# 1. Cluster creation


# 2. Cluster selection

## E-mail

For each author in the article under consideration, ReCiter check the affiliation field (as indexed in both PubMed and Scopus). If the field contains the target author's actual email, then the cluster is selected. Note that at Weill Cornell, there are several different email domains, so ReCiter also looks at other variants of the email (i.e., cwid + one of "@med.cornell.edu", "@mail.med.cornell.edu", "@weill.cornell.edu", or "@nyp.org").

See [EmailStringMatchStrategy.java](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/email/strategy/EmailStringMatchStrategy.java)

## Department

Affiliations in papers often include "Department of...." Especially for smaller departments like Dermatology, this is a strong signal.

For each author in the article that it currently is examining, ReCiter extracts the department string using regex `Department of (.+?)[\\.,]` and checks if the extracted department matches one of the departments that the target author is in. If the department strings match and the first name initials match, then it selects that entire cluster.

See [DepartmentStringMatchStrategy.java](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/department/strategy/DepartmentStringMatchStrategy.java)

## Known relationship

Institutions tend to have a lot of information on how people are connected. Person A and Person B are on the same grant. They're in the same HR unit or sub-unit (e.g. a research lab). They have an advisor/advisee relationship....

Here, ReCiter looks to see if there any co-authors in the candidate cluster that have a last name and first initial which matches a known relationship. ReCiter selects such clusters.

See [KnownCoinvestigatorStrategy](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/knownrelationship/strategy/KnownRelationshipStrategy.java)


## Common affiliation

In cases where an author's affiliation is not listed, the presence of a co-author from a frequently collaborating institution significantly increases the likelihood that the article was written by the target author. In the case of Weill Cornell, for example, we have learned that approximately 12 percent of articles for which one or more author affiliations is the Hospital for Special Surgery, also includes at least one author from Weill Cornell. You may want to experiment with different institutions to identify the effect on performance.

If one of these institutions appears in the affiliation string, ReCiter selects the entire cluster.

See [WeillCornellAffiliationStrategy] (https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/affiliation/strategy/CommonAffiliationStrategy.java)

# 3. Individual article selection

At this point, ReCiter goes back and looks for cases where it can select individual articles.

## Common affiliation

For the article that it is currently considering, it checks its Scopus article (not PubMed) and if the Scopus article contains any of the following affiliations and the first name from the Scopus article's author matches that of the target author's, then it puts this article into a selected cluster pile. (Please note that use of Scopus with ReCiter is optional.)

`"weill cornell", "weill-cornell", "weill medical", "cornell medical center", "Memorial Sloan-Kettering Cancer Center", "Sloan-Kettering", "Sloan Kettering"`

See [String Matching Affiliation Strategy](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/targetauthor/scopus/strategy/StringMatchingAffiliation.java)

## Common coauthor

ReCiter compares the current article under consideration against all the articles in an already selected cluster. ReCiter checks if there are any matching mutual coauthors by checking first, middle, and last name. Such a match must be 100% (Junie B. Jones ≠ Junie Jones). If the number of mutual coauthors is at least one, then the article is also selected.

See [Coauthor Strategy](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/article/coauthor/strategy/CoauthorStrategy.java)

## Common journal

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

# 4. Individual article removal

## Degree year discrepancy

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


# 5. Matching MeSH major

National Library of Medicine indexes articles with the MeSH vocabulary. In cases where a MeSH term is judged to be especially relevant to an article, the major designation is also added. 

We have noticed that a given author tends to be recurrently indexed with the same MeSH major terms. As an example, Ronald G. Crystal has published 123 papers in which "adenoviridae" is an indexed MeSH major term. Only 19,097 articles have been so indexed. Dr. Crystal personally accounts for over 0.6% of all papers. That is a lot!

The MeSH major strategy works as follows:
* Identify papers in the non-selected group that share MeSH major terms with those in the selected group.
* Count up how often that term is used in the selected pile. Suppose, in all the other selected articles, a MeSH major is used 12 times.
* Look up how common that MeSH major terms is used in PubMed. Suppose there are 2,000 papers in all of PubMed that also have that term.
* Multiple 12 * 10,000 (a constant) and then divide by 2,000. If the resulting number exceeds some threshold (currently 0.4), then move the article into the selected pile.

See [MeSH Major Strategy](https://github.com/wcmc-its/ReCiter/blob/master/src/main/java/reciter/algorithm/evidence/article/mesh/strategy/MeshMajorStrategy.java) 
