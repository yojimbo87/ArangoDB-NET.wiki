## Roadmap for future versions

 - Implementation of index API.
 - Fluent API for generating AQL queries.
 - Support for async execution.

### Next version (devel branch)

Tested against ArangoDB v1.4.11

 - [New] Ability to work with JSON.NET objects natively.
 - [New] Support of ArangoDB 2.0.x.
 - [Change] Refactored API.
 - [Fix] Fix getting of DateTime array from document field which consist of long/string values.

## Changelog

### v0.8.0 (current version)

Tested against ArangoDB v1.4.0

 - [New] Implement ArangoDB 1.4 database API.
 - [New] Implement API for handling AQL user functions.
 - [New] Add XML docs.
 - [Change] Improve connection handling.
 - [Fix] Fix checking for document field path which includes null value.

### v0.7.0

Tested against ArangoDB v1.3.2

 - [Change] Rename Run query method to ToList.

### v0.6.0

Tested against ArangoDB v1.3.2

 - [New] Option to deserialize DateTime objects as string values can be set globally through ArangoClient class.
 - [New] Add option to setup bind variables for AQL queries.
 - [Change] Fluent API for executing AQL queries.

### v0.5.0

Tested against ArangoDB v1.3.2

 - [New] Add option to deserialize DateTime objects as string values.

### v0.4.1

Tested against ArangoDB v1.3.2

 - [Fix] Fix document compare with fields that contain null values.

### v0.4.0

Tested against ArangoDB v1.3.2

 - [New] Add compare functionality to Document class which evaluates fields of two objects for equality.
 - [Change] Document deserialize method is now static.

### v0.3.0

Tested against ArangoDB v1.3.2

 - [New] Add Deserializable property for ArangoProperty class to flag selected properties for custom de/serialization functionality.

### v0.2.1

Tested against ArangoDB v1.3.2

 - [New] Add short version of edge Create method which accepts from and to parameters.

### v0.1.1

Tested against ArangoDB v1.3.2

 - [Fix] Fix collection creation with custom key options.

### v0.1.0

Tested against ArangoDB v1.3.2

 - [New] Add API for AQL queries (cursors).
 - [New] Add API for edges.
 - [New] Add API for documents.
 - [New] Add API for collections.
 - [New] Add API for managing database connections.