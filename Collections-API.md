Collections are managed through `Collection` property in `ArangoDatabase` class. Basic entity is represented by `ArangoCollection` class which contains properties that hold data about specific collection. Below is a list of operations with usage examples for collections API:

 - [Create collection](wiki#create-collection)
 - [Get collection](#create-collection)
 - [Clear collection](#create-collection)
 - [Delete collection](#create-collection)

### Create collection

```
public void Create(ArangoCollection collection)
```

Creates collection in database and assigns additional data referenced object.

```
var db = new ArangoDatabase("myDatabaseAlias");

// set collection data
var collection = new ArangoCollection();
collection.Name = "MyTestCollection";
collection.Type = ArangoCollectionType.Document;

// create collection in database
db.Collection.Create(collection);

// collection variable should now contain data in following properties:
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

var collection = db.Collection.Get("MyTestCollection");

// collection variable should now contain data in following properties:
// - Id
// - Name
// - Status
// - Type
```

### Clear collection

```
public bool Clear(string name)
```

Removes all documnets from specified collection and returns boolean values which indicates if the collection was successfuly cleared.

```

```
var db = new ArangoDatabase("myDatabaseAlias");

var isCleared = db.Collection.Clear("MyTestCollection");
```

### Delete collection

```
public bool Delete(string name)
```

Deletes specified collection from database and returnes boolean value which indicates if the collection was successfuly deleted.

```

```
var db = new ArangoDatabase("myDatabaseAlias");

bool isDeleted = db.Collection.Delete("MyTestCollection");
```