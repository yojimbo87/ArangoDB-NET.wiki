[AQL](http://www.arangodb.org/manuals/current/Aql.html) queries are managed through `Query` property in `ArangoDatabase` class. Fluent API which chains methods with specific functionality is used before executing the query. Below is a list of operations with usage examples for querying API:

- [Executing AQL queries](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#executing-aql-queries)
- [AQL queries with parameters](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#aql-queries-with-bind-parameters)

### Executing AQL queries

**Return list of items**

`ToList` method is used to return list of documents from previously specified AQL query.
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

`ToList<T>` method is used to return list of strongly typed objects from previously specified AQL query.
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

`ToObject` method is used to return single (or first) document from previously specified AQL query.
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var aql = 
    "FOR item IN MyTestCollection " +
    "LIMIT 1 " +
    "RETURN item";

var document = db.Query
    .Aql(aql)
    .ToObject();

// do something with document
```

`ToObject<T>` method is used to return single (or first) stongly typed object from previously specified AQL query.
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var aql = 
    "FOR item IN MyTestCollection " +
    "LIMIT 1 " +
    "RETURN item.firstName";

var name = db.Query
    .Aql(aql)
    .ToObject<string>();

// do something with name
```

### AQL queries with bind parameters

`AddParameter` method is used to include bind parameters to the AQL query which will be executed.
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var aql = 
    "FOR item IN MyTestCollection " +
    "FILTER item.type == @itemType " +
    "RETURN item";
            
var documents = db.Query
    .Aql(aql)
    .AddParameter("itemType", "product")
    .ToList();
```