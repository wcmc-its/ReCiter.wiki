These results are for trial runs of ReCiter using last name / first initial PubMed queries for a selection of names in the WCMC gold standard. As of 5-26-15 this selection is comprised of 63 unique IDs (CWIDs).

### Results

Operator | Date | Precision | Recall | TimeToComplete  | Conditions | Notes |
------------- | ------------- | ------  | ----- | ------------- | ------------- | ------------------------ |
Jie | 2015-02-12 |  0.865  | 0.853 |  8 minutes  | ACD | 
Jie | 2015-05-11 | 0.722 | 0.557 | 23.2 minutes | AEF |
Jie | 2015-05-16 | 0.76 | 0.608 | 12.44 minutes | AEFG |
Jie | 2015-05-17 | 0.73 | 0.632 | 32 minutes (initial scopus fetch) | AEFGH |
Jie | 2015-05-17 | 0.74 | 0.64 | 12.49 minutes | BEFGH |
Jie | 2015-05-17 | 0.77 | 0.73 | 12.79 minutes | BEFGHI | 
Jie | 2015-05-17 | 0.76 | 0.71 | 12.75 minutes | BEFGHIJ |
Jie | 2015-05-17 | 0.77 | 0.61 | 12.92 minutes | BEFGHIJK |  
Jie | 2015-05-21 | 0.87 | 0.74 | 18.02 minutes | BEFGHIL |
Jie | 2015-07-14 | 0.71 | 0.47 | 4.96 minutes | |
Michael | 2015-07-15 | 0.71 | 0.47 | 3.11 minutes | |
Michael | 2015-07-16 | 0.71 | 0.48 | 6.97 minutes | | First run after #78, #79, #46, #84, and #82 committed
Jie | 2015-08-12 | 0.81 | 0.84 | | MNO |
Michael | 2015-08-20 | 0.89 | 0.85 | | MNO |
Michael | 2015-08-31 | 0.87 | 0.85 | 6.97 minutes | MNOPQ |
Michael | 2015-09-08 | 0.85 | 0.91 | 7.11 minutes | RS |
Michael | 2015-09-09 | 0.86 | 0.91 | 2.27 minutes | T | Ran much faster this time, with database.properties pointing to the ReCiter database at med.cornell.edu rather than to the ReCiter database on my local machine
Michael | 2015-09-10 | 0.89 | 0.90 | 2.27 minutes | U |
### Conditions
- A - 64 CWIDs - https://github.com/wcmc-its/ReCiter/blob/master/test_data_64_cwid.txt
- B - 63 CWIDs (does not include cmedina)
- C - No TF-IDF weigthing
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
- T - Updated gold standard to include 48 recently added PMIDs
- U - Fixed bug in which the journal matching iterates over already selected articles