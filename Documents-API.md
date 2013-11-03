Documents are managed through `Document` property in `ArangoDatabase` class. Basic entity is represented by `Document` class which can hold data about specific document. Some methods have also generic overloads which work with strongly typed objects. Below is a list of operations with usage examples for documents API:

 - [Create document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#create-document)
 - [Get document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#get-document)
 - [Replace document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#replace-document)
 - [Update document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#update-document)
 - [Delete document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#delete-document)
 - [Check for document existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#check-for-document-existence)

### Create document

**Standard version**

```
public void Create(string collection, Document document, bool waitForSync = false, bool createCollection = false)
```

Creates document in specified collection. Passed document parameter will be updated with _id, _key and _rev fields.

```
var db = new ArangoDatabase("myDatabaseAlias");

// create document object with some data
var document = new Document()
    .String("foo", "foo string value")
    .Int("bar", 12345);

// create document in database collection
db.Document.Create("MyTestCollection", document);

// document object should now contain data in the following fields:
// - _id
// - _key
// - _rev
```

**Strongly typed version**

```
public void Create<T>(string collection, T genericObject, bool waitForSync = false, bool createCollection = false)
```

Creates document in specified collection. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.

```
var db = new ArangoDatabase("myDatabaseAlias");

var person = new Person();
person.FirstName = "Johny";
person.LastName = "Bravo";

db.Document.Create("MyTestCollection", person);
```

### Get document

**Standard version**

```
public Document Get(string id)
```

Retrieves document with specified identifier.

```
var db = new ArangoDatabase("myDatabaseAlias");
            
var document = db.Document.Get("MyTestCollection/1");
```

**Strongly typed version**

```
public T Get<T>(string id)
```

Retrieves document with specified identifier mapped to object.

```
var db = new ArangoDatabase("myDatabaseAlias");

var person = db.Document.Get<Person>("MyTestCollection/1");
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
db.Document.Create("MyTestCollection", document);
            
// create new document object
var newDocument = new ArangoDocument();
newDocument.Id = document.Id;
newDocument.SetField("baz.foo", "bar string value");

// replace previously created document with new one
var isReplaced = db.Document.Replace(newDocument);

// document object should now have following properties updated:
// - Id
// - Key
// - Revision
```

### Update document

```
public bool Update(ArangoDocument arangoDocument, bool waitForSync = false, string revision = null)
public bool Update<T>(T genericObject, bool waitForSync = false, string revision = null)
```

Updates existing document in database collection and retrieves boolean value indicating if the operation was successful.

```
var db = new ArangoDatabase("myDatabaseAlias");
            
// create document object
var document = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);
            
// save it to database collection
db.Document.Create("MyTestCollection", document);
            
// update data in that document
document.SetField("baz.foo", "bar string value");
            
// update document in database
var isUpdated = db.Document.Update(document);

// document object should now have following properties updated:
// - Id
// - Key
// - Revision
```

### Delete document

```
public bool Delete(string id)
```

Deletes specified document from database collection and returnes boolean value which indicates if the operation was successful.

```
var db = new ArangoDatabase("myDatabaseAlias");

// create document object with some data
var document = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

// create document in database collection
db.Document.Create("MyTestCollection", document);

// delete created document
var isDeleted = db.Document.Delete(document.Id);
```

### Check for document existence

```
public bool Exists(string id)
```

Check for existence of specific document.

```
var db = new ArangoDatabase("myDatabaseAlias");
            
// create document object
var document = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);
            
// save it to database collection
db.Document.Create("MyTestCollection", document);
            
// check if the created document exists in database        
var exists = db.Document.Exists(document.Id);
```