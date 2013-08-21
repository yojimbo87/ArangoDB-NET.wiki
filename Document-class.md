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

### Usage examples

Set and get fields:
```
// setup document with some fields
var document = new Document()
    .SetField("foo", "string value 1")
    .SetField("bar", 12345)
    .SetField("baz.foo", new List<string> { "one", "two", "three" });

string foo = document.GetField<string>("foo");
int bar = document.GetField<int>("bar");
List<string> bazFoo = document.GetField<List<string>>("baz.foo");
```

Compare two documents:
```
var document1 = new Document()
    .SetField("foo", new List<string> { "one", "two", "three" })
    .SetField("baz.bar", 123)
    .SetField<object>("baz.null", null);
            
var document2 = new Document()
    .SetField("foo", new List<string> { "one", "two", "four" })
    .SetField("baz.bar", 123)
    .SetField<object>("baz.null", null);
            
var areEqual = document1.Compare(document2);
```

Convert to generic object:
```
var document = new Document()
    .SetField("FirstName", "Johny")
    .SetField("LastName", "Bravo")
    .SetField("ShouldBeOnlyDeserialized", "Dummy text")
    .SetField("ShouldNotBeSerializedOrDeserialized", "Dummy text");
            
var person = document.To<Person>();
```