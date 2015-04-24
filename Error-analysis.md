The purpose of ReCiter error analysis is to identify the cause of author name disambiguation errors. Errors may occur for a variety of reasons, and more than one factor may contribute to errors. We will conduct formal error analysis in an iterative process, identifying errors and making requisite changes to the code, and assessing changes in performance metrics. Publication lists for known authors in our local publications database; these publication lists serve as "ground truth" and comprise a reference standard, which is compared against ReCiter output. Formal error analysis will continue until we determine that additional error analysis will confer little benefit.

## Error classification

Errors fit into two main categories, problems with ReCiter and problems with the reference standard:

### Problems with ReCiter
* false negatives – False negatives may occur for two main reasons. In the first case, an article that was actually written by the target author is not identified by ReCiter because not included in the ReCiter input data, either because the the article was not in the source database or because the query did not retrieve the article. In the second case, an article that was actually written by the target author is not identified by ReCiter because it is assigned to a cluster that is not ultimately selected in Phase 2; in such cases it is necessary to document the system's calculations and logical operations that resulted in assignment of the article to the non-selected cluster, and (additionally) the reason that the cluster was not selected, if applicable.
* false positives – False positives occur when an article not written by the target author is incorrectly assigned by ReCiter to the target author. In such cases it is necessary to document the system's calculations and logical operations that resulted in the incorrect assignment of the article to the author.

### Problems with reference standard
* incorrectly assigned in reference standard – Occurs when an article not written by the target author is attributed by ReCiter to the target author but the article is incorrectly assigned to the author in the reference standard. In this case the reference standard is corrected by removing the article from the author's article list.
* missing from author's profile in reference standard – Occurs when an article that was actually written by the target author is assigned to the target author, but the article is not among the author's publications in the reference standard. In this case, the reference standard is updated with the author's article.

## Error analysis spreadsheet
A spreadsheet is used to record the findings of the error analysis. As of April 2015 the .csv file was formatted as follows:
| Similarity Threshold | Article ID | Title | Journal | Authors | Affiliations | Keywords | Cluster to which the article was assigned | Number of articles in the selected cluster | Cluster ultimately selected in Phase 2 matching | Status of ReCiter's determination for this article with respect to reference standard |
|----------------------|------------|-------------------------------------------------------------------------------------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|--------------------------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------|
| 0.3 | 16865647 | Genotype-phenotype correlations in Hungarian patients with hereditary medullary thyroid cancer. | Wiener klinische Wochenschrift | Attila Patocs, Izabella Klein, Aniko Szilvasi, Peter Gergics, Miklos Toth, Zsuzsa Valkusz, Erzsebet Forizs, Peter Igaz, Yousuf Al-farhat, Attila Tordai, Andras Varadi, Karoly Racz, Olga Esik, | 2nd Department of Medicine, Faculty of Medicine, Semmelweis University, Szentkiralyi u. 46, 1088 Budapest, Hungary., | Adolescent,Adult,Aged,DNA Mutational Analysis,Female,Genetic Predisposition to Disease,Genetic Testing,Genotype,Heterozygote,Humans,Hungary,Incidence,Male,Middle Aged,Multiple Endocrine Neoplasia Type 2a,Pedigree,Phenotype,Polymorphism, Genetic,Risk Assessment,Risk Factors,Statistics as Topic,Thyroid Neoplasms,Tumor Markers, Biological, | 1 | 172 | No | True Negative |
| 0.3 | 24292233 | Maternal hematopoietic TNF, via milk chemokines, programs hippocampal development and memory. | Nature neuroscience | Bingfang Liu, Bojana Zupan, Emma Laird, Shifra Klein, Georgia Gleason, Marjan Bozinoski, Judit Gal toth, Miklos Toth, | Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA., 1] Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA. [2], Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA., Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA., Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA., Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA., The Rockefeller University, New York, New York, USA., Department of Pharmacology, Weill Cornell Medical College, New York, New York, USA. | Analysis of Variance,Animals,Animals, Newborn,Animals, Suckling,Cytokines,Female,Glial Fibrillary Acidic Protein,Green Fluorescent Proteins,Hippocampus,Male,Maze Learning,Memory,Mice,Mice, Inbred C57BL,Mice, Transgenic,Milk,Mutation,Nestin,Pregnancy,RNA, Messenger,SOXB1 Transcription Factors,Silver Staining,T-Box Domain Proteins,Tumor Necrosis Factor-alpha, | 2 | 33 | Yes | True Positive |

## Protocol
1. Obtain list of names and known publications (reference standard) and error analysis spreadsheet.
2. Run ReCiter with verbose output indicating which publications are assigned to the author.
3. Use the reference standard to identify all false positives and false negatives. Determine whether each is an actual false positive or false negative, or an "incorrect" type as described above.
4. Research each error in detail to determine why it occurred.
5. Record your findings on the spreadsheet.
6. In the notes column, describe how ReCiter could be improved to reduce the occurrence of the error in question.

## Causes of errors
* Query doesn't pull in a person's record at all (e.g., name change)
* Affiliation is from another author (false negative)
* Publication was published after gold standard was generated
* Inconsistent use of middle name
* Switching topic
* New co-authors
* Too many (>100) co-authors breaks the system
* Matching person to article cluster too restrictive
* Incorrect assignment to group because of ordering due to the nature of greedy algorithms
* New Cornell person just arrived from previous affiliation; HR info doesn't contain knowledge about previous affiliation
* Marriage
* Local or English language differences
* Asian researcher publishing under a western European name
* Change of subject area
* Nicknames (e.g., Robert Smith vs. Bob Smith)
* Recent change in affiliation
* Authors having an identical affiliation and name (typically a common name) and publishing in the same field
* Family member with same last name in same profession (e.g., father/son)
* Citation data incomplete or inaccurate