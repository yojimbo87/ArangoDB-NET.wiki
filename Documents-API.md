[Documents](http://www.arangodb.org/manuals/current/HandlingDocuments.html) are managed through `Document` property in `ArangoDatabase` class. Basic entity is represented by `Document` class which can hold data about specific document. Some methods have also generic overloads which work with strongly typed objects. Below is a list of operations with usage examples for documents API:

 - [Create document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#create-document)
 - [Get document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#get-document)
 - [Replace document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#replace-document)
 - [Update document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#update-document)
 - [Delete document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#delete-document)
 - [Check for document existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#check-for-document-existence)

### Create document

**Standard version**

Creates document in specified collection. Passed document parameter will be updated with _id, _key and _rev fields.
```
public void Create(string collection, Document document, bool waitForSync = false, bool createCollection = false)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var document = new Document()
    .String("foo", "foo string value")
    .Int("bar", 12345);

db.Document.Create("MyTestCollection", document);
```

**Strongly typed version**

Creates document in specified collection. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.
```
public void Create<T>(string collection, T genericObject, bool waitForSync = false, bool createCollection = false)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person = new Person();
person.FirstName = "Johny";
person.LastName = "Bravo";

db.Document.Create("MyTestCollection", person);
```

### Get document

**Standard version**

Retrieves document with specified identifier.
```
public Document Get(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var document = db.Document.Get("MyTestCollection/1");
```

**Strongly typed version**

Retrieves document with specified identifier mapped to object.
```
public T Get<T>(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person = db.Document.Get<Person>("MyTestCollection/1");
```

### Replace document

**Standard version**

Replaces specified document. Passed document parameter will be updated with _id, _key and _rev fields.
```
public bool Replace(Document document, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var document = new Document()
    .String("foo", "foo string value")
    .Int("bar", 12345);
     
db.Document.Create("MyTestCollection", document);
            
var newDocument = new Document()
    .String("_id", document.Id)
    .String("baz.foo", "bar string value");

var isReplaced = db.Document.Replace(newDocument);
```

**Strongly typed version**

Replaces specified document. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.
```
public bool Replace<T>(T genericObject, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person = new Person();
person.FirstName = "Johny";
person.LastName = "Bravo";

db.Document.Create("MyTestCollection", person);

var replacedPerson = new Person();
replacedPerson.Id = person.ThisIsId;
replacedPerson.FirstName = "Nicola";
replacedPerson.LastName = "Tesla";

var isReplaced = db.Document.Replace(replacedPerson);
```

### Update document

**Standard version**

Updates specified document. Passed document parameter will be updated with _id, _key and _rev fields.
```
public bool Update(Document document, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var document = new Document()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);
            
db.Document.Create("MyTestCollection", document);
            
document.SetField("baz.foo", "bar string value");
            
var isUpdated = db.Document.Update(document);
```

**Strongly typed version**

Updates specified document. Passed genericObject parameter will be updated with Identifier, Key and Revision properties if they were mapped through ArangoProperty class.
```
public bool Update<T>(T genericObject, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person = new Person();
person.FirstName = "Johny";
person.LastName = "Bravo";

db.Document.Create("MyTestCollection", person);
            
person.FirstName = "Robert";
            
var isUpdated = db.Document.Update(person);
```

### Delete document

Deletes document with specified identifier.
```
public bool Delete(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var document = new Document()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

db.Document.Create("MyTestCollection", document);

var isDeleted = db.Document.Delete(document.Id);
```

### Check for document existence

Determines if the document with specified identifier is present in database.
```
public bool Exists(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var document = new Document()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);

db.Document.Create("MyTestCollection", document);
            
var exists = db.Document.Exists(document.Id);
```