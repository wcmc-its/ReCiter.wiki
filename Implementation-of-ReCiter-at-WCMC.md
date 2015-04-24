When <a href="../docs/Data_flow_ReCiter.pptx" download>implemented at WCMC</a>, ReCiter will populate the PubAdmin Database.

### Users
* full-time faculty
* voluntary faculty, affiliated faculty
* lecturers and instructors
* postdocs and fellows
* graduate students
* alumni, who will use the system to manage their publication lists
* members of CTSC institutions (?)
* proxy users
* employees in the graduate school, who will manage publications of current students`
* administrative and research assistants`
* librarians, who will chip in when feedback/actions from others is wanting`

### Use case #1: Suggest publications for new author
* Office of Faculty Affairs (OFA) creates record for new faculty in Faculty Information System which includes name and department.
* OFA sends offer letter to faculty and link to login to Faculty Information System.
* Faculty logs in to Faculty Information System and provides data about him/herself including: previous institutional affiliations; year of terminal degree; keywords; block of previous publications from existing CV
* Preprocessing tool segments block of publications into individual citations
* Preprocessing tool retrieves from PubMed corresponding authoritative records.
* [Concurrent with above] ReCiter takes name (LastName, FirstInitial), does a lot of computational processing, and returns clusters of PubMed records containing that name.
* Reciter takes data supplied by end user including publications and uses it to match the target person to clusters.
* End user shown suggested publications and given the opportunity to accept, reject, and lookup new publications.
* If desired, end user may re-compute suggestions after accepting and rejecting several publications.
* Faculty clicks "Export to Faculty Information System" [necessary?]

### Use case #2: Match additional publication with affiliation = Weill to WCMC authors
* Scopus search by affiliation identifies publications with affiliation = Weill
* ReCiter suggests matches authorships against OFA
* Administrator/faculty approves or rejects suggestions

### Use case #3: Convert submissions in Faculty Review Tool into structured records
Faculty submits block of citations into Faculty Review Tool.
* Preprocessing tool segments block of publications into individual citations
* Preprocessing tool retrieves from PubMed corresponding authoritative records.
* End user shown suggested publications and given the opportunity to accept, reject, and lookup new publications.

### Use case #4: Faculty or administrators update records on an ongoing basis
* Faculty or administrators are presented with a list of publications including publications they have accepted and rejected as well as suggestions
* Feedback triggers re-running ReCiter to re-compute likely publications