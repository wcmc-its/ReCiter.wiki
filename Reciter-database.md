Code to generate the rc_analysis table (last updated 12-7-15)

create table rc_analysis (<br>
    cwid VARCHAR(50),<br>
    analysis_status VARCHAR(50),<br>
    gold_standard INT,<br>
    target_name VARCHAR(255),<br>
    pubmed_search_query VARCHAR(255),<br>
    pmid VARCHAR(50),<br>
    article_title TEXT,<br>
    full_journal_title TEXT,<br>
    publication_year VARCHAR(50),<br>
    scopus_target_author_affiliation TEXT,<br>
    scopus_coauthor_affiliation TEXT,<br>
    pubmed_target_author_affiliation TEXT,<br>
    pubmed_coauthor_affiliation TEXT,<br>
    article_keywords TEXT,<br>
    cluster_originator BOOl,<br>
    cluster_article_assigned_to INT,<br>
    count_articles_in_assigned_cluster INT,<br>
    cluster_selected_in_phase_two_matching INT,<br>
    email_score DECIMAL,<br>
    department_score DECIMAL,<br>
    known_coinvestigator_score DECIMAL,<br>
    affiliation_score DECIMAL,<br>
    scopus_score DECIMAL,<br>
    coauthor_score DECIMAL,<br>
    journal_score DECIMAL,<br>
    citizenship_score DECIMAL,<br>
    bachelors_year_discrepancy_score DECIMAL,<br>
    doctoral_year_dicrepancy_score DECIMAL<br>
);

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