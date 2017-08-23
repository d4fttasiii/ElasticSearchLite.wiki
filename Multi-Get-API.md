Multi GET API allows to get multiple documents based on an index, and ids.

## Code Example

```csharp
var client = new ElasticLiteClient("http://myserver:9200");

var documents = MGet.FromIndex("indexname")
                .Returns<Poco>()
                .ByIds("myFirstDocumentId", "mySecondDocumentId", "...etc")
                .ExecuteWith(client);
```

* **FromIndex** requires the index's name as parameter where your documents are located
* **Returns** sets the return type (has to be a class which implements the IElasticPoco interface)
* **ByIds** method requires the ids of the documents requested (parameter array)
* **ExecuteWith** sends the request to Elasticsearch using your client object and returns a list of your requested documents