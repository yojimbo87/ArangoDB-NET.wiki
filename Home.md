Currently supported ArangoDB version is **>= 1.4.0**.

- [Installation](https://github.com/yojimbo87/ArangoDB-NET/wiki#installation)
- [Driver usage](https://github.com/yojimbo87/ArangoDB-NET/wiki#driver-usage)
- [Database API](https://github.com/yojimbo87/ArangoDB-NET/wiki#database-api)
  - [[Collections | Collections-API]]
    - [Create collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#create-collection)
    - [Get collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#get-collection)
    - [Clear collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#clear-collection)
    - [Delete collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#delete-collection)
  - [[Documents | Documents-API]]
    - [Create document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#create-document)
    - [Get document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#get-document)
    - [Replace document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#replace-document)
    - [Update document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#update-document)
    - [Delete document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#delete-document)
    - [Check for document existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#check-for-document-existence)
  - [[Edges | Edges-API]]
    - [Create edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#create-edge)
    - [Get edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-edge)
    - [Get list of edges](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-list-of-edges)
    - [Replace edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#replace-edge)
    - [Update edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#update-edge)
    - [Delete edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#delete-edge)
    - [Check for edge existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#check-for-edge-existence)
  - [[AQL queries | AQL-queries-API]]
      - [Executing AQL queries](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#executing-aql-queries)
      - [AQL queries with parameters](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#aql-queries-with-bind-parameters)
  - [[AQL user functions | AQL-user-functions-API]]
    - [Create user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#create-user-function)
    - [Get all user functions](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#get-all-user-functions)
    - [Replace user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#replace-user-function)
    - [Delete user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#delete-user-function)
- [[Document class | Document-class]]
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

- [[Collections | Collections-API]]
  - [Create collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#create-collection)
  - [Get collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#get-collection)
  - [Clear collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#clear-collection)
  - [Delete collection](https://github.com/yojimbo87/ArangoDB-NET/wiki/Collections-API#delete-collection)
- [[Documents | Documents-API]]
  - [Create document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#create-document)
  - [Get document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#get-document)
  - [Replace document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#replace-document)
  - [Update document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#update-document)
  - [Delete document](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#delete-document)
  - [Check for document existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Documents-API#check-for-document-existence)
- [[Edges | Edges-API]]
  - [Create edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#create-edge)
  - [Get edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-edge)
  - [Get list of edges](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#get-list-of-edges)
  - [Replace edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#replace-edge)
  - [Update edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#update-edge)
  - [Delete edge](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#delete-edge)
  - [Check for edge existence](https://github.com/yojimbo87/ArangoDB-NET/wiki/Edges-API#check-for-edge-existence)
- [[AQL queries | AQL-queries-API]]
  - [Executing AQL queries](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#executing-aql-queries)
  - [AQL queries with parameters](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-queries-API#aql-queries-with-bind-parameters)
- [[AQL user functions | AQL-user-functions-API]]
  - [Create user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#create-user-function)
  - [Get all user functions](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#get-all-user-functions)
  - [Replace user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#replace-user-function)
  - [Delete user function](https://github.com/yojimbo87/ArangoDB-NET/wiki/AQL-user-functions-API#delete-user-function)