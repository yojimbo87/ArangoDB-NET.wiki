AQL queries are managed through `Query` property in `ArangoDatabase` class. Fluent API which chains methods with specific functionality is used before executing the query. Below is a list of operations with usage examples for querying API:

- [Executing simple AQL query]()

### Executing simple AQL query

**Return list of items**

`ToList` method is used to return list of document from previously specified AQL query.
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var aql = 
    "FOR item IN MyTestCollection " +
    "RETURN item";

var documents = db.Query
    .Aql(aql)
    .ToList();

foreach (Document document in documents)
{
    // do something with document
}
```

`ToList<T>` method is used to return list of objects of specific type from previously specified AQL query.
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var aql = 
    "FOR item IN MyTestCollection " +
    "RETURN item.firstName";

var names = db.Query
    .Aql(aql)
    .ToList<string>();

foreach (string name in names)
{
    // do something with name
}
```

**Return single item**