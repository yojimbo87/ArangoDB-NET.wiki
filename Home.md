 - [Installation](https://github.com/yojimbo87/ArangoDB-NET/wiki#installation)
 - [Database connections and ArangoDatabase instance](https://github.com/yojimbo87/ArangoDB-NET/wiki#database-connections-and-arangodatabase-instance)
 - [Basic API](https://github.com/yojimbo87/ArangoDB-NET/wiki#basic-api)
    - [[Document class | Document-class]]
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

### Basic API

 - [[Document class | Document-class]]
 - [[Collections | Collections-API]]
 - [[Documents | Documents-API]]
 - [[Edges | Edges-API]]
 - [[AQL queries | AQL-queries-API]]