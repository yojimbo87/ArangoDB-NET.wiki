[Collections](http://www.arangodb.org/manuals/current/HandlingCollections.html) are managed through `Collection` property in `ArangoDatabase` class. Basic entity is represented by `ArangoCollection` class which contains properties that hold data about specific collection. Below is a list of operations with usage examples for collections API:

 - [Create collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#create-collection)
 - [Get collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#get-collection)
 - [Clear collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#clear-collection)
 - [Delete collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#delete-collection)

### Create collection

```
public void Create(ArangoCollection collection)
```

Creates collection in database and assigns additional data to referenced object.

```
var db = new ArangoDatabase("myDatabaseAlias");

// create collection object
var collection = new ArangoCollection();
collection.Name = "MyTestCollection";
collection.Type = ArangoCollectionType.Document;

// create collection in database
db.Collection.Create(collection);

// collection object should now contain data in the following properties:
// - Id
// - Name
// - Status
// - Type
// - WaitForSync
// - IsVolatile
// - IsSystem
```

### Get collection

```
public ArangoCollection Get(string name)
```

Retrieves collection object from database identified by its name.

```
var db = new ArangoDatabase("myDatabaseAlias");

// get collection from database
var collection = db.Collection.Get("MyTestCollection");

// collection variable should now contain data in the following properties:
// - Id
// - Name
// - Status
// - Type
```

### Clear collection

```
public bool Clear(string name)
```

Removes all documnets from specified collection and returns boolean value which indicates if the collection was successfuly cleared.

```
var db = new ArangoDatabase("myDatabaseAlias");

// clear collection data
var isCleared = db.Collection.Clear("MyTestCollection");
```

### Delete collection

```
public bool Delete(string name)
```

Deletes specified collection from database and returnes boolean value which indicates if the collection was successfuly deleted.

```
var db = new ArangoDatabase("myDatabaseAlias");

// delete collection from database
var isDeleted = db.Collection.Delete("MyTestCollection");
```