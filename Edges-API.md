[Edges](http://www.arangodb.org/manuals/current/HandlingEdges.html) are special type of document which are managed through `Edge` property in `ArangoDatabase` class. Basic entity is represented by `Document` class which can hold data about specific edge. Some methods have also generic overloads which work with strongly typed objects. Below is a list of operations with usage examples for edges API:

- [Create edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#create-edge)
- [Get edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-edge)
- [Get list of edges](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-list-of-edges)
- [Replace edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#replace-edge)
- [Update edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#update-edge)
- [Delete edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#delete-edge)
- [Check for edge existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#check-for-edge-existence)

### Create edge

**Simple version**

Creates edge in specified collection.
```
public Document Create(string collection, string from, string to, bool waitForSync = false, bool createCollection = false)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var doc1 = new Document()
    .String("foo", "foo string value 1")
    .Int("bar", 12345);

var doc2 = new Document()
    .String("foo", "foo string value 2")
    .Int("bar", 54321);

db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);

var edge = db.Edge.Create("MyTestEdgeCollection", doc1.String("_id"), doc2.String("_id"));
```

**Standard version**

Creates edge in specified collection. Passed edge parameter will be updated with _id, _key and _rev fields.
```
public void Create(string collection, Document edge, bool waitForSync = false, bool createCollection = false)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var doc1 = new Document()
    .String("foo", "foo string value 1")
    .Int("bar", 12345);

var doc2 = new Document()
    .String("foo", "foo string value 2")
    .Int("bar", 54321);

db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);

var edge = new Document()
    .String("_from", doc1.String("_id"))
    .String("_to", doc2.String("_id"))
    .String("edgeFoo", "foo string value")
    .Int("edgeBar", 12345);

db.Edge.Create("MyTestEdgeCollection", edge);
```

**Strongly typed version**

Creates edge in specified collection. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.
```
public void Create<T>(string collection, T genericObject, bool waitForSync = false, bool createCollection = false)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person1 = new Person();
person1.FirstName = "Johny";
person1.LastName = "Bravo";
            
var person2 = new Person();
person2.FirstName = "Larry";
person2.LastName = "Page";
            
db.Document.Create("MyTestCollection", person1);
db.Document.Create("MyTestCollection", person2);
            
var edge = new Person();
edge.From = person1.Id;
edge.To = person2.Id;
edge.Foo = "edge foo string";
            
db.Edge.Create("MyTestEdgeCollection", edge);
```

### Get edge

**Standard version**

Retrieves edge document with specified identifier.
```
public Document Get(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var doc1 = new Document()
    .String("foo", "foo string value 1")
    .Int("bar", 12345);

var doc2 = new Document()
    .String("foo", "foo string value 2")
    .Int("bar", 54321);

db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);

var edge = db.Edge.Create("MyTestEdgeCollection", doc1.String("_id"), doc2.String("_id"));

var returnedEdge = db.Edge.Get(edge.String("_id"));
```

**Strongly typed version**

Retrieves edge with specified identifier mapped to object.
```
public T Get<T>(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var person1 = new Person();
person1.FirstName = "Johny";
person1.LastName = "Bravo";
            
var person2 = new Person();
person2.FirstName = "Larry";
person2.LastName = "Page";
            
db.Document.Create("MyTestCollection", person1);
db.Document.Create("MyTestCollection", person2);
            
var edge = new Person();
edge.From = person1.Id;
edge.To = person2.Id;
edge.Foo = "edge foo string";
            
db.Edge.Create("MyTestEdgeCollection", edge);

var returnedEdge = db.Edge.Get<Person>(edge.Id);
```

### Get list of edges

Retrieves list of edge documents from collection with specified direction.
```
public List<Document> Get(string collection, string vertexId, ArangoEdgeDirection direction = ArangoEdgeDirection.Any)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var doc1 = new Document()
    .String("foo", "foo string value 1")
    .Int("bar", 12345);
            
var doc2 = new Document()
    .String("foo", "foo string value 2")
    .Int("bar", 54321);
            
db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);
            
// create test edge
var edge1 = new Document()
    .String("edgeFoo", "foo string value 1")
    .Int("edgeBar", 12345)
    .String("_from", doc1.String("_id"))
    .String("_to", doc2.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge1);

// create another test edge 
var edge2 = new Document()
    .String("edgeFoo", "foo string value 2")
    .Int("edgeBar", 54321)
    .String("_from", doc2.String("_id"))
    .String("_to", doc1.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge2);
       
// get only outgoing edges (should be one)     
var outEdges = db.Edge.Get("MyTestEdgeCollection", doc1.String("_id"), ArangoEdgeDirection.Out);
```

### Replace edge

**Standard version**

Replaces specified edge. Passed edge parameter will be updated with _id, _key and _rev fields.
```
public bool Replace(Document edge, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var doc1 = new Document()
    .String("foo", "foo string value 1")
    .Int("bar", 12345);
            
var doc2 = new Document()
    .String("foo", "foo string value 2")
    .Int("bar", 54321);
            
db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);
            
var edge = new Document()
    .String("edgeFoo", "foo string value")
    .Int("edgeBar", 12345)
    .String("_from", doc1.String("_id"))
    .String("_to", doc2.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
var newEdge = new Document()
    .String("_id", edge.String("_id"))
    .String("baz.foo", "bar string value");
            
var isReplaced = db.Edge.Replace(newEdge);
```

**Strongly typed version**

Replaces specified edge. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.
```
public bool Replace<T>(T genericObject, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var person1 = new Person();
person1.FirstName = "Johny";
person1.LastName = "Bravo";
            
var person2 = new Person();
person2.FirstName = "Larry";
person2.LastName = "Page";
            
db.Document.Create("MyTestCollection", person1);
db.Document.Create("MyTestCollection", person2);
            
var edge = new Person();
edge.From = person1.Id;
edge.To = person2.Id;
edge.Foo = "edge foo string";
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
var replacedEdge = new Person();
replacedEdge.Id = edge.Id;
replacedEdge.FirstName = "Robert";

var isReplaced = db.Edge.Replace(replacedEdge);
```

### Update edge

**Standard version**

Updates specified edge. Passed edge parameter will be updated with _id, _key and _rev fields.
```
public bool Update(Document edge, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var doc1 = new Document()
     .String("foo", "foo string value 1")
     .Int("bar", 12345);
            
var doc2 = new Document()
     .String("foo", "foo string value 2")
     .Int("bar", 54321);
            
db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);
            
var edge = new Document()
    .String("edgeFoo", "foo string value")
    .Int("edgeBar", 12345)
    .String("_from", doc1.String("_id"))
    .String("_to", doc2.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
edge.String("baz.foo", "bar string value");
            
var isUpdated = db.Edge.Update(edge);
```

**Strongly typed version**

Updates specified edge. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.
```
public bool Update<T>(T genericObject, bool waitForSync = false, string revision = null)
```
```
var db = new ArangoDatabase("myDatabaseAlias");

var person1 = new Person();
person1.FirstName = "Johny";
person1.LastName = "Bravo";
            
var person2 = new Person();
person2.FirstName = "Larry";
person2.LastName = "Page";
            
db.Document.Create("MyTestCollection", person1);
db.Document.Create("MyTestCollection", person2);
            
var edge = new Person();
edge.From = person1.Id;
edge.To = person2.Id;
edge.LastName = "Bravo";
edge.Foo = "edge foo string";
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
edge.FirstName = "Robert";
edge.Foo = "other foo string";
            
var isUpdated = db.Edge.Update(edge);
```

### Delete edge

Deletes edge with specified identifier.
```
public bool Delete(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var doc1 = new Document()
     .String("foo", "foo string value 1")
     .Int("bar", 12345);
            
var doc2 = new Document()
     .String("foo", "foo string value 2")
     .Int("bar", 54321);
            
db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);

var edge = new Document()
     .String("edgeFoo", "foo string value")
     .Int("edgeBar", 12345)
     .String("_from", doc1.String("_id"))
     .String("_to", doc2.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
var isDeleted = db.Edge.Delete(edge.String("_id"));
```

### Check for edge existence

Determines if the edge with specified identifier is present in database.
```
public bool Exists(string id)
```
```
var db = new ArangoDatabase("myDatabaseAlias");
            
var doc1 = new Document()
     .String("foo", "foo string value 1")
     .Int("bar", 12345);
            
var doc2 = new Document()
     .String("foo", "foo string value 2")
     .Int("bar", 54321);
            
db.Document.Create("MyTestCollection", doc1);
db.Document.Create("MyTestCollection", doc2);

var edge = new Document()
     .String("edgeFoo", "foo string value")
     .Int("edgeBar", 12345)
     .String("_from", doc1.String("_id"))
     .String("_to", doc2.String("_id"));
            
db.Edge.Create("MyTestEdgeCollection", edge);
            
var exists = db.Edge.Exists(edge.String("_id"));
```