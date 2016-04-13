These results are for trial runs of ReCiter using last name / first initial PubMed queries for a selection of names in the WCMC gold standard. As of 5-26-15 this selection is comprised of 63 unique IDs (CWIDs).

### Results

Operator | Date | Precision | Recall | Accuracy | MinToComplete  | Conditions | Notes |
------------- | ------------- | ------  | ----- | ----- | ------------- | ------------- | ------------------------ |
Jie | 2015-02-12 |  0.87  | 0.85 | 0.86 |  8 | ACD | 
Jie | 2015-05-11 | 0.72 | 0.56 | 0.64 | 23.2 | AEF |
Jie | 2015-05-16 | 0.76 | 0.61 | 0.69 | 12.44 | AEFG |
Jie | 2015-05-17 | 0.73 | 0.63 | 0.68 | 32 | AEFGH | Running time includes initial Scopus fetch
Jie | 2015-05-17 | 0.74 | 0.64 | 0.69 | 12.49 | BEFGH |
Jie | 2015-05-17 | 0.77 | 0.73 | 0.75 | 12.79 | BEFGHI | 
Jie | 2015-05-17 | 0.76 | 0.71 | 0.74 | 12.75 | BEFGHIJ |
Jie | 2015-05-17 | 0.77 | 0.61 | 0.69 | 12.92 | BEFGHIJK |  
Jie | 2015-05-21 | 0.87 | 0.74 | 0.81 | 18.02 | BEFGHIL |
Jie | 2015-07-14 | 0.71 | 0.47 | 0.59 | 4.96 | |
Michael | 2015-07-15 | 0.71 | 0.47 | 0.59 | 3.11 | |
Michael | 2015-07-16 | 0.71 | 0.48 | 0.60 | 6.97 | | First run after #78, #79, #46, #84, and #82 committed
Jie | 2015-08-12 | 0.81 | 0.84 | 0.83 | | MNO |
Michael | 2015-08-20 | 0.89 | 0.85 | 0.87 | | MNO |
Michael | 2015-08-31 | 0.87 | 0.85 | 0.86 | 6.97 | MNOPQ |
Michael | 2015-09-08 | 0.85 | 0.91 | 0.88 | 7.11 | RS |
Michael | 2015-09-09 | 0.86 | 0.91 | 0.89 | 2.27 | T | Ran much faster this time, with database.properties pointing to the ReCiter database at med.cornell.edu rather than to the ReCiter database on my local machine
Michael | 2015-09-10 | 0.89 | 0.90 | 0.90 | 2.71 | U |
Michael | 2015-09-14 | 0.88 | 0.92 | 0.90 | 2.34 | TV |
Michael | 2015-09-16 | 0.87 | 0.90 | 0.89 | 5.39 | W | Results archived at rc_analysis_20150916
Michael | 2015-09-21 | 0.88 | 0.89 | 0.89 | 3.05 | X | Results archived at rc_analysis_20150921
Michael | 2015-09-24 | 0.91 | 0.86 | 0.89 | 2.85* | Y | * Terminated with "String index out of range" error after 49 names processed; precision and recall are for these 49 names only
Michael | 2015-09-29 | 0.91 | 0.83 | 0.87 | 3.11 | Z | Ran for all 63 names
Michael | 2015-09-29 | 0.85 | 0.90 | 0.88 | 2.99 | A1 |
Michael | 2015-11-3 | 0.72 | 0.66 | 0.69 | 0.28 | A2 | Dramatic increase in speed -- ran for the 63 names in just 17 seconds
Michael | 2015-11-13 | 0.89 | 0.83 | 0.86 | 0.69 | A3 |
Michael | 2015-11-13 | 0.84 | 0.90 | 0.87 | 0.61 | A4 |
Michael | 2015-12-04 | 0.86 | 0.90 | 0.88 | 0.66 | A5 |
Michael | 2015-12-07 | 0.83 | 0.90 | 0.87 | 1.59 | A6 |
Michael | 2015-12-08 | 0.94 | 0.85 | 0.90 | 0.56 | A7 |
Michael | 2015-12-09 | 0.97 | 0.85 | 0.91 | 16.13 | A8 | Ran ReCiter remotely
Michael | 2015-12-11 | 0.98 | 0.87 | 0.93 | 0.66 | A9 |
Michael | 2016-01-13 | 0.97 | 0.87 | 0.92 | 10.3 | A10 | Re-retrieved data for jdw2003; ran ReCiter remotely
Michael | 2016-01-25 | 0.97 | 0.90 | 0.94 | 10.4 | A11 | Ran ReCiter remotely
Michael | 2016-02-02 | 0.953 | 0.948 | 0.951 | 117.3 | A12 | Downloaded anew
Michael | 2016-02-02 | 0.956 | 0.950 | 0.953 | 7.92 | A13 |
Michael | 2016-02-08 | 0.955 | 0.950 | 0.953 | 120.79 | A14 | Downloaded anew
Michael | 2016-02-08 | 0.975 | 0.946 | 0.961 | 4.95 | A15 | Significant decrease in speed
Michael | 2016-02-08 | 0.976 | 0.946 | 0.961 | 4.90 | A16 |
Michael | 2016-02-16 | 0.975 | 0.947 | 0.961 | 5.95 | A17 |
Michael | 2016-02-22 | 0.972 | 0.961 | 0.967 | 6.36 | A18 |
Michael | 2016-02-22 | 0.971 | 0.964 | 0.968 | 6.48 | A19 |
Michael | 2016-02-22 | 0.971 | 0.967 | 0.969 | 5.84 | A20 |
Michael | 2016-03-01 | 0.9722 | 0.9695 | 0.9708 | 5.57 | A21 |
Michael | 2016-03-01 | 0.9722 | 0.9696 | 0.9709 | 5.34 | A22 |
Michael | 2016-03-03 | 0.9725 | 0.9677 | 0.9701 | 5.83 | A23 | Slight decrease in recall
Michael | 2016-03-07 | 0.9737 | 0.9671 | 0.9749 | 41.17 | A24 |
Michael | 2016-03-15 | 0.9657 | 0.9792 | 0.9724 | 55.00 | A25 |
Michael | 2016-03-21 | 0.9654 | 0.9757 | 0.9706 | 5.25 | A26 | Added 38 PMIDs to gold standard
Jie | 2016-04-12 | 0.9467 | 0.9153 | 0.9310 | unknown (logged by MB) | A27 |
Michael | 2016-04-13 | 0.9703 | 0.9617 | 0.9660 | 35.65 | A28 |
### Conditions
- A - 64 CWIDs - https://github.com/wcmc-its/ReCiter/blob/master/test_data_64_cwid.txt
- B - 63 CWIDs (does not include cmedina)
- C - No TF-IDF weighting
- D - assuming optimal phase two matching
- E - Journal similarity
- F - Year discrepancy
- G - Middle initial
- H - includes Scopus affiliation data
- I - For Phase I matching, increased score if current article and the articles in the cluster both contains the text "weill cornell medical college".
- J - Increased email matching by 30%
- K - Increased first name matching by 30%. Decreased first name non-matching by 40%.
- L - May 21 Update to `rc_gold_standard_pmids` by Paul to update false positives.
- M - E-mail match
- N - Department match
- O - Grant co-authors
- P - Fixed truncated PMIDs
- Q - Commented out lines with errors in AuthorEducation.java
- R - Full first-name match
- S - Journal match
- T - Updated gold standard
- U - Fixed bug in which the journal matching iterates over already selected articles
- V - Checking Scopus author affiliation name for the term 'weill cornell' and its variants
- W - First run of ReCiterAlgorithmGeminiMerge; phase two enhancements are modularized but are not yet invoked
- X - Added year discrepancy logic for doctoral and bachelor's degrees
- Y - Updated version of ReCiterAlgorithmGeminiMerge after fix for #16 (normalize Unicode characters to Roman equivalents)
- Z - ReCiterAlgorithmGeminiMerge branch
- A1 - Master branch
- A2 - First run after major refactoring
- A3 - Fixed error in determining Scopus affiliation
- A4 - Update to prevent ReCiter from outputting only zeros for the department score
- A5 - Known co-investigator was null, now set; incorporated year discrepancy; added clustering information to clusterInfo field; added grant class for issue 89
- A6 - Outputting year discrepancy to the database; used updated data folder; some new publications not yet added to gold standard
- A7 - Added a function to allow clustering by both journal and name in Phase 1; removed 56 rows from gold standard for which author names are not indexed in Medline; removed 11 rows from gold standard for which MB could find no evidence that author actually wrote the paper.
- A8 - Added name variants generation
- A9 - Fixed problem where ReCiter does not match strings when a character is accented; if earliest terminal degree is prior to 1998, set terminal degree discrepancy to six years
- A10 - J.D. Warren still a problem
- A11 - Added implementation for https://github.com/wcmc-its/ReCiter/issues/127
- A12 - Re-retrieved articles based on the query provided in Issue 100
- A13 - Updated common affiliations query to include Rockefeller
- A14 - Updated common affiliations query to include additional institutions
- A15 - Updated code for #136 (Large clusters should have more than one or two pieces of evidence supporting authorship assertion)
- A16 - Six articles added to gold standard
- A17 - Added implementation details for parsing `QualifierName` from `MeshHeading` tag in PubMed xml; added model classes for reciter MeSH Heading, MajorTopicYN, DescriptorName, and QualifierName; added implementation details for translating the above from Medline to ReCiter; updated strategy context to allow counting of mesh major terms, looking up the count of a mesh term from sql table, checking of whether a mesh is a major or not; implemention for issue #131 (use MeSH major to improve recall after phase two)
- A18 - Updated name matching; removed assumption that a mesh heading is a major for all articles.
- A19 - Changed MeshMajorStrategy threshold from 0.4 to 0.35
- A20 - Removed assumption that a MeSH heading is a major term for all articles; fixed issue for selecting the wrong author - someone who shares the same surname but has a different first name - when removing articles by name
- A21 - Fixed name matching for bsg2001; updated gold standard for four articles
- A22 - Changed MeshMajorStrategy threshold from 0.35 to 0.38
- A23 - Fix for jdw2003 - 20489506 - this is matching to DT Warren but it is not logically conceivable. Cause of bug: When none of the authors in the article matches the name of the target author by last name and first name initial, that article should be removed from the selected cluster.
- A24 - Updated fix for jdw2003
- A25 - If an author in question doesn't have an "affiliation" listed in the PubMed article, an "affiliation" is selected from the first co-author in the author list in the PubMed article whose affiliation string has length greater than 1.
- A26 - Added PubMed article retrieval by sponsor award ids.
- A27 - Update to ESearch handler, issues 119 139 and 142, added ReCiterFetchArticles, updated ReCiter fetcher so that it first checks last name and first initial.
- A28 - Updated gold standard, then Ran ReCiterFetchArticles.java, ReCiterFetchUpdatedArticles.java, and ReCiterExample.java in sequence. Excludes ajmarcus due to article download problem.