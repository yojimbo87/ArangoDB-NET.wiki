ArangoDB stores [documents](http://www.arangodb.org/manuals/current/HandlingDocuments.html) and [edges](http://www.arangodb.org/manuals/current/HandlingEdges.html) in JSON format which is represented by `Document` class in driver. Data structure of this class is based on `Dictionary<string, object>` since JSON is a list of mapped keys and values (or fields). Functionality of this class could be separated into following groups:

- [Field getters]
- [Field setters]
- [Field checkers]
- [Other field operations]
- [Conversion operations]
- [Static operations]
- [Cloning]
- [Serialization]
- [Deserialization]

### Field getters

