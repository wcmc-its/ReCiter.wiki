Identity has the following fields:

```java
`@Document(collection = "identity")`
`public class Identity {`

	`private String cwid; // cwid of the user`
	`private AuthorName authorName; // name of the user`
	`private List<AuthorName> aliases; // aliases`
	`private List<String> emails; // list of emails`
	`private List<String> departments; // list of department`
	`private String title; // title of the person`
	`private List<String> affiliations; // affiliations`
	`private List<AuthorName> relatedAuthorNames; // related authors`
	`private List<Long> knownPmids; // known pmids.`
	`private List<String> boardCertifications; // board certifications`
	`private String citizenship; // citizenship`
	`private Education bachelor;`
	`private Education masters;`
	`private Education doctoral;`
	`private List<Grant> grants;`
	`private List<String> keywords;`
	`private List<PubMedAlias> pubMedAliases;`
`...`
`}`