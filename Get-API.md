The Get API allows to get a typed document from the index based on its id.

```csharp
var client = new ElasticLiteClient("http://myserver:9200");

var document = Get.FromIndex("indexname")
         .Return<ComplexPoco>("documenttype")
         .ById("documentId")
         .ExecuteWith(client);
```

* **FromIndex** requires the index's name as parameter where your documents are located
* **Return** sets the return type (has to be a class which implements the IElasticPoco interface)
* **ById** method requires the id of the requested document
* **ExecuteWith** sends the request to Elasticsearch using your client object and returns your document