Documents are managed through Document property in ArangoDatabase class. Basic entity is represented by ArangoDocument class which contains properties that hold data about specific document. Some methods have also generic overloads which work with strongly typed objects. Below is a list of operations with usage examples for documents API:

 - [Create document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#create-document)
 - [Get document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#get-document)
 - [Replace document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#replace-document)
 - [Update document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#update-document)
 - [Delete document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#delete-document)

### Create document

```
public void Create(string collection, ArangoDocument arangoDocument, bool waitForSync = false, bool createCollection = false)
public void Create<T>(string collection, T genericObject, bool waitForSync = false, bool createCollection = false)
```

Creates document in database collection and assigns additional data to referenced object.

```
var db = new ArangoDatabase("myDatabaseAlias");

// create document object with some data
var arangoDocument = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

// create document in database collection
db.Document.Create("MyTestCollection", arangoDocument);

// document object should now contain data also in the following properties:
// - Id
// - Key
// - Revision
```

### Get document

```
public ArangoDocument Get(string id)
public T Get<T>(string id)
```

Retrieves document object from database identified by ID.

```
var db = new ArangoDatabase("myDatabaseAlias");
            
// create document object
var document = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

// save it to database collection
db.Document.Create("MyTestCollection", document);
            
// get the very same document from database
var returnedDocument = db.Document.Get(document.Id);
```

### Replace document

```
public bool Replace(ArangoDocument arangoDocument, bool waitForSync = false, string revision = null)
public bool Replace<T>(T genericObject, bool waitForSync = false, string revision = null)
```

Replace existing document in database collection with another document object and retrieves boolean value indicating if the operation was successful.

```
var db = new ArangoDatabase("myDatabaseAlias");
            
// create document object
var document = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

// save it to database collection     
db.Document.Create(Database.TestDocumentCollectionName, document);
            
// create new document object
var newDocument = new ArangoDocument();
newDocument.Id = document.Id;
newDocument.SetField("baz.foo", "bar string value");

// replace previously created document with new one
var isReplaced = db.Document.Replace(newDocument);
```

### Update document

### Delete document