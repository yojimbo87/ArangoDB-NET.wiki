Currently supported ArangoDB version is **>= 1.4**.

- [Installation](https://github.com/yojimbo87/ArangoDB-NET/wiki#installation)
- [Driver usage](https://github.com/yojimbo87/ArangoDB-NET/wiki#driver-usage)
- [Database API](https://github.com/yojimbo87/ArangoDB-NET/wiki#database-api)
  - [[Document class | Document-class]]
  - [[Managing collections | Collections-API]]
  - [[Managing documents | Documents-API]]
  - [[Managing edges | Edges-API]]
  - [[AQL queries | AQL-queries-API]]
  - [[Managing AQL user functions | Functions-API]]
- [[Roadmap and changelog | Roadmap-and-changelog]]

### Installation

There are two ways how to install the driver:
- download and install [nuget package](http://nuget.org/packages/ArangoDB-NET/) which contains latests stable version
- or clone [ArangoDB-NET repository](https://github.com/yojimbo87/ArangoDB-NET) and build master branch which contains most recent code

### Driver usage

Entire driver's public API is exposed through `Arango.Client` namespace. `ArangoClient` static class provides several methods and properties for global settings and management of databases and connections. `ArangoClient.AddConnection` static method is used to pre-initialize connection with specific existing database by supplying parameters to specific endpoint:

```
ArangoClient.AddConnection(
    "127.0.0.1",
    8529,
    false,
    "myDatabase",
    "myDatabaseAlias",
    "usr",
    "pwd"
);
```

Database alias string is used to identify pre-created connections which can be used later. `ArangoDatabase` class constructor takes alias string as parameter which will use previously created connection to specific database and expose it's functionality through object:

```
var db = new ArangoDatabase("myDatabaseAlias");

// use db ...
```

### Database API

- [[Document class | Document-class]]
- [[Managing collections | Collections-API]]
- [[Managing documents | Documents-API]]
- [[Managing edges | Edges-API]]
- [[AQL queries | AQL-queries-API]]
- [[Managing AQL user functions | Functions-API]]