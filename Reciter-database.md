Code to generate the rc_analysis table (last updated 12-7-15)
```sql
create table rc_analysis (
    cwid VARCHAR(50),
    analysis_status VARCHAR(50),
    gold_standard INT,
    target_name VARCHAR(255),
    pubmed_search_query VARCHAR(255),
    pmid VARCHAR(50),
    article_title TEXT,
    full_journal_title TEXT,
    publication_year VARCHAR(50),
    scopus_target_author_affiliation TEXT,
    scopus_coauthor_affiliation TEXT,
    pubmed_target_author_affiliation TEXT,
    pubmed_coauthor_affiliation TEXT,
    article_keywords TEXT,
    cluster_originator BOOl,
    cluster_article_assigned_to INT,
    count_articles_in_assigned_cluster INT,
    cluster_selected_in_phase_two_matching INT,
    email_score DECIMAL,
    department_score DECIMAL,
    known_coinvestigator_score DECIMAL,
    affiliation_score DECIMAL,
    scopus_score DECIMAL,
    coauthor_score DECIMAL,
    journal_score DECIMAL,
    citizenship_score DECIMAL,
    bachelors_year_discrepancy_score DECIMAL,
    doctoral_year_dicrepancy_score DECIMAL,
    article_title_starts_with_bracket DECIMAL,
    education_score DECIMAL
);
```
The ReCiter database consists of the following tables:

| Table name                       | Description                                                                         |
|----------------------------------|-------------------------------------------------------------------------------------|
| rc_gold_standard                 | Known publications of full-time WCMC faculty, represented as paired CWIDs and PMIDs |
| rc_identity                      | Data on active WCMC people, including title, appointment type, primary and secondary department (see issue <a href="../issues/46">46</a>), and primary affiliation                                                                                    |
| rc_identity_board_certifications | Board Certifications for WCMC faculty; see issue <a href="../issues/45">45</a>                                                                                    |
| rc_identity_degree               | Year of bachelor, masters, and doctoral degrees for WCMC faculty; see issue <a href="../issues/40">40</a>      |
| rc_identity_grant                | Grants and WCMC CWIDs; see issue <a href="../issues/49">49</a>                                                               |
| rc_identity_person               |                                                                                     |
| rc_output                        | ReCiter output; includes data on whether specific publications have been accepted or rejected; see issue <a href="../issues/46">36</a>                                                                                    |
| wcmc_journals                    | Journals and journal identifiers                                                                                    |
| wcmc_matching_journals_journals_compact | Journal-journal similarity scores. Scores indicating the degree to which two journals are similar, based on shared MeSH terms; see issue <a href="../issues/21">21</a> |