### Testing Sets

- Set 1: 64 CWIDs (https://github.com/wcmc-its/ReCiter/blob/master/test_data_64_cwid.txt)



### Results

Date | Precision | Recall | TimeToComplete  | Conditions | Change
------------ | -------------  | ------------- | ------------- | ------------- | -------------
2015-02-12 |  0.865  | 0.853 |  8 minutes  | Set 1; No TF-IDF weighting; assuming optimal phase two matching | 
2015-05-11 | 0.722 | 0.557 | 23.2 minutes | 64 cwids. Journal Similarity, Year Discrepancy
2015-05-16 | 0.76 | 0.608 | 12.44 minutes | 64 cwids. Journal Similarity, Year Discrepancy, and middle initial.
2015-05-17 | 0.73 | 0.632 | 32 minutes (including fetching scopus data) | 64 cwids. Journal Similarity, Year Discrepancy, and middle initial, including Scopus affiliation data.
2015-05-17 | 0.74 | 0.64 | 12.49 | 63 cwids. Journal Similarity, Year Discrepancy, and middle initial, including Scopus affiliation data. (removed cmedina)

