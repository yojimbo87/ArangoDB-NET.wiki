

```
var db = new ArangoDatabase("myTestDatabase");

// create some test document
var arangoDocument = new ArangoDocument()
    .SetField("foo", "foo string value")
    .SetField("bar", 12345);
            
db.Document.Create(Database.TestDocumentCollectionName, arangoDocument);
```