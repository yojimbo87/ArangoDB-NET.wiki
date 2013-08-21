 - [Installation](https://github.com/yojimbo87/ArangoDB-NET/wiki#installation)
 - [Database connections and ArangoDatabase instance](https://github.com/yojimbo87/ArangoDB-NET/wiki#database-connections-and-arangodatabase-instance)
 - [Document class](https://github.com/yojimbo87/ArangoDB-NET/wiki#document-class)
 - [Basic API](https://github.com/yojimbo87/ArangoDB-NET/wiki#basic-api)
    - [[Collections | Collections-API]]
    - [[Documents | Documents-API]]
    - [[Edges | Edges-API]]
    - [[AQL queries | AQL-queries-API]]
 - [[Roadmap and changelog | Roadmap-and-changelog]]

### Installation

Download/install [nuget package](http://nuget.org/packages/ArangoDB-NET/) or clone [repository](https://github.com/yojimbo87/ArangoDB-NET) and build Arango.Client project. Entire functionality of driver is accessible through `Arango.Client` namespace.

### Database connections and ArangoDatabase instance

Pre-initialized connections to various databases can be created through `ArangoClient.AddDatabase` static method by supplying parameters to specific endpoint.

```
ArangoClient.AddDatabase(
    "127.0.0.1",
    8529,
    false,
    "usr",
    "pwd",
    "myDatabaseAlias"
);
```

Connections to databases are then referenced with alias parameter and used transparently in ArangoDatabase instance.

```
var db = new ArangoDatabase("myDatabaseAlias");

// use db ...
```

### Document class

ArangoDB stores data in JSON format which is represented by `Document` class in driver. Structure of this class is based on `Dictionary<string, object>` and API similar to JSON style documents:

```
public Document()
public Document(string json)

public bool HasField(string fieldPath)
public T GetField<T>(string fieldPath)
public Document SetField<T>(string fieldPath, T value)
public Document RemoveField(string fieldPath)
public Document Except(params string[] fields)
public bool Compare(Document document)

public static string Serialize<T>(T obj)
public static Document Deserialize(string json)
public static Document Deserialize(string json, bool dateTimeAsString = false)

public T To<T>()
public void From<T>(T genericObject)
public void MapAttributesTo<T>(T genericObject)
```

### Basic API

 - [[Collections | Collections-API]]
 - [[Documents | Documents-API]]
 - [[Edges | Edges-API]]
 - [[AQL queries | AQL-queries-API]]