[AQL user functions](http://www.arangodb.org/manuals/current/ExtendingAql.html) are managed through `Function` property in `ArangoDatabase` class. Below is a list of operations with usage examples for AQL user functions API:

- [Create user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#create-user-function)
- [Get all user functions](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#get-all-user-functions)
- [Replace user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#replace-user-function)
- [Delete user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#delete-user-function)

### Create user function

Creates AQL user function with specified name and code.
```
public bool Create(string name, string code)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var created = db.Function.Create(
    "myfunctions::temperature::celsiustofahrenheit", 
    "function (celsius) { return celsius * 1.8 + 32; }"
);
```

### Get all user functions

Retrieves list of all registered AQL user functions.
```
public List<Document> Get()
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var name1 = "myfunctions::temperature::celsiustofahrenheit1";
var code1 = "function (celsius) { return celsius * 1.8 + 40; }";
var created1 = db.Function.Create(name1, code1);
            
var name2 = "myfunctions::temperature::celsiustofahrenheit2";
var code2 = "function (celsius) { return celsius * 1.8 + 32; }";
var created2 = db.Function.Create(name2, code2);
            
var functions = db.Function.Get();
```

### Replace user function

Replaces existing AQL user function with new one.
```
public bool Replace(string name, string code)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var created = db.Function.Create(
    "myfunctions::temperature::celsiustofahrenheit", 
    "function (celsius) { return celsius * 1.8 + 40; }"
);
            
var replaced = db.Function.Replace(
    "myfunctions::temperature::celsiustofahrenheit", 
    "function (celsius) { return celsius * 1.8 + 32; }"
);
```

### Delete user function

Deletes specified AQL user function.
```
public bool Delete(string name)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var created = db.Function.Create(
    "myfunctions::temperature::celsiustofahrenheit", 
    "function (celsius) { return celsius * 1.8 + 40; }"
);
            
var deleted = db.Function.Delete("myfunctions::temperature::celsiustofahrenheit");            
```