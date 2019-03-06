### Working Implementation:

GET books:
`https://merry-fairy-tales.azurewebsites.net/v1/books`


DELETE book/{bookId}:
`https://merry-fairy-tales.azurewebsites.net/v1/books/{bookId}?code=LtctgqDYSTNYMv/0d0l7PM3Pxl6IDoX0QCieaLD5g79az3RmESejGQ==`

Replace the {bookId} with the id you want to delete.


### Pull Request:

https://github.com/MerryFairyTalesAD440/API/pull/77

https://github.com/MerryFairyTalesAD440/API/pull/84



**Time Spent:**
20 hrs

**Time Estimate:** 
8 hours

Spent a lot of time to integrate with vault, had issues getting Forbidden error and also about the partitionKey issue.

Getting the following issue even though I already set the EnableCrossPartitionQuery to true for FeedOptions:

`(Cross partition query is required but disabled. Please set x-ms-documentdb-query-enablecrosspartition to true, specify x-ms-documentdb-partitionkey, or revise your query to avoid this exception.`

**Resolution:** to add the option `EnableCrossPartitionQuery = true ` when creating document query (CreateDocumentQuery) and when deleting document (DeleteDocumentAsync), need to provide the partitionKey.

On DeleteDocumentAsync, need to provide `new RequestOptions { PartitionKey = new PartitionKey(book.Title) }`
The key can by found from database > collection > scale and settings partition key .

The partition key is: /title   


### helpful links:

https://azure.microsoft.com/en-us/blog/azure-documentdb-bids-fond-farewell-to-self-links/

https://dzone.com/articles/using-azure-documentdb-and-aspnet-core-for-extreme

