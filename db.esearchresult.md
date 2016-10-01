```Java
@Document(collection = "esearchresult")
public class ESearchResult {

	private String cwid;
	private ESearchPmid eSearchPmid;
...
}
```

```javascript
{ 
    "_id" : ObjectId("57b3956091348618f43c95c6"), 
    "_class" : "reciter.database.mongo.model.ESearchResult", 
    "cwid" : "aas2004", 
    "eSearchPmid" : {
        "pmids" : [
            NumberLong(27374990), 
            NumberLong(27220207), 
            NumberLong(26914314), 
            NumberLong(26574704), 
            NumberLong(26529255), 
            NumberLong(26456827), 
            NumberLong(26404765), 
            NumberLong(25470550), 
            NumberLong(25308486), 
            NumberLong(25229978), 
            NumberLong(25091197), 
            NumberLong(24848064), 
            NumberLong(24825348), 
            NumberLong(24814483), 
            NumberLong(24814482), 
            NumberLong(24717514), 
            NumberLong(24598864), 
            NumberLong(24071780), 
            NumberLong(24043310), 
            NumberLong(24037427), 
            NumberLong(23618437), 
            NumberLong(23357756), 
            NumberLong(23312803), 
            NumberLong(23102634), 
            NumberLong(22733796), 
            NumberLong(22682224), 
            NumberLong(21517779), 
            NumberLong(21459330), 
            NumberLong(21459329), 
            NumberLong(21184005), 
            NumberLong(20979384), 
            NumberLong(20876576), 
            NumberLong(20853856), 
            NumberLong(20718419), 
            NumberLong(20547303), 
            NumberLong(20391198), 
            NumberLong(20307564), 
            NumberLong(20203397), 
            NumberLong(20132909), 
            NumberLong(19958035), 
            NumberLong(19812418), 
            NumberLong(19478080), 
            NumberLong(19149602), 
            NumberLong(18786390), 
            NumberLong(18729382), 
            NumberLong(18477450), 
            NumberLong(18165311), 
            NumberLong(18052316), 
            NumberLong(17914902), 
            NumberLong(17889652), 
            NumberLong(17233528), 
            NumberLong(16923962), 
            NumberLong(16756498), 
            NumberLong(16751189), 
            NumberLong(16684606), 
            NumberLong(15721262), 
            NumberLong(15632193), 
            NumberLong(15078167), 
            NumberLong(12899610), 
            NumberLong(12741826), 
            NumberLong(12502369), 
            NumberLong(12081495), 
            NumberLong(11971726), 
            NumberLong(11747420), 
            NumberLong(11715801), 
            NumberLong(9829038), 
            NumberLong(9748331), 
            NumberLong(9117954), 
            NumberLong(3745091)
        ], 
        "retrievalStrategyName" : "FirstNameInitialRetrievalStrategy", 
        "retrievalDate" : ISODate("2016-08-16T22:36:16.778+0000")
    }
}
```