Edges are special type of document which are managed through `Edge` property in `ArangoDatabase` class. Basic entity is represented by `Document` class which can hold data about specific edge. Some methods have also generic overloads which work with strongly typed objects. Below is a list of operations with usage examples for edges API:

- [Create edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#create-edge)
- [Get edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-edge)
- [Replace edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#replace-edge)
- [Update edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#update-edge)
- [Delete edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#delete-edge)
- [Check for edge existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#check-for-edge-existence)

### Create edge

**Simple version**

```
public Document Create(string collection, string from, string to, bool waitForSync = false, bool createCollection = false)
```

Creates edge in specified collection.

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

```
public void Create(string collection, Document edge, bool waitForSync = false, bool createCollection = false)
```

Creates edge in specified collection. Passed edge parameter will be updated with _id, _key and _rev fields.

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

```
public void Create<T>(string collection, T genericObject, bool waitForSync = false, bool createCollection = false)
```

Creates edge in specified collection. Passed genericObject parameter will be updated with Identity, Key and Revision properties if they were mapped through ArangoProperty class.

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
edge.From = person1.ThisIsId;
edge.To = person2.ThisIsId;
edge.Foo = "edge foo string";
            
db.Edge.Create("MyTestEdgeCollection", edge);
```

### Get edge



### Replace edge



### Update edge



### Delete edge



### Check for edge existence

