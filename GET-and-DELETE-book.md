### GET /book: Implementation
1. Add the settings needed on local.settings.json file (COSMOS_NAME and KEY_VAULT_URI)
2. Instantiate AzureServiceTokenProvider and KeyVaultClient
3. Call the KeyVaultClient.GetSecretAsync with key vault uri and cosmos name to get the secrets. Secrets returned as json object.
4. Parsed the secrets to get the cosmos uri, cosmos key, database and collection.
5. Connect to the cosmos endpoint with authorization key.
6. CreateDocumentQuery by calling the UriFactory.CreateDocumentCollectionUri with params of database and collection. (Note, pls make sure that FeedOptions is included when creating document query and it should have a property that sets EnableCrossPartitionQuery = true)
7. Get all the returned list books and convert to Json object.

### DELETE /book/{bookid}: Implementation
1. Same as the Get book steps 1-5.
2. When creating the document query, include the sql query that will select the specific book id on the collection of Books. (Note, pls make sure that FeedOptions with EnableCrossPartitionQuery = true is set)
3. Checks first if the book count is 0, meaning book is not found. Returning 404.
4. If book exists, call CreateDocumentUri with database, collection and bookid
5. Call the DeleteDocumentAsync with docUri and request options.
Note: RequestOptions is required with partition key setup because the cosmosdb was setup to have partition key.
The key can be found from database > collection > scale and settings partition key. The partition key is: title
6. Return 200 for successfully deleted book.

Example:

` await client.DeleteDocumentAsync(docUri, new RequestOptions { PartitionKey = new PartitionKey(book.Title) });`


***

### Working Implementation:

**GET books:**

`https://merry-fairy-tales.azurewebsites.net/v1/books`

CURL command for GET books:

`curl -X GET -v -i 'https://merry-fairy-tales.azurewebsites.net/v1/books'`


**DELETE book/{bookId}:**

`https://merry-fairy-tales.azurewebsites.net/v1/books/{bookId}`

CURL command for DELETE /books/{bookid}:

`curl -X DELETE -v -i 'https://merry-fairy-tales.azurewebsites.net/v1/books/5c18e205-4c83-40e1-8a6b-057cac03d9e8'`

_Replace the {bookId} with the id you need to delete._


***

### Pull Request:

https://github.com/MerryFairyTalesAD440/API/pull/77

https://github.com/MerryFairyTalesAD440/API/pull/84



***

**Time Spent:**
20 hrs

**Time Estimate:** 
8 hours

***

### Issues Encountered:
1. Spent a lot of time to integrate with vault, had issues getting Forbidden error 

**Resolution:** In ad440keyvault-dev > Access policies > Add new > Select principal > select your app -> Allow to get key, secret and certificate permissions.
 
2. Cross partition query is required but disabled.

`(Cross partition query is required but disabled. Please set x-ms-documentdb-query-enablecrosspartition to true, specify x-ms-documentdb-partitionkey, or revise your query to avoid this exception.`

**Resolution:** to add the option `EnableCrossPartitionQuery = true ` when creating document query (CreateDocumentQuery) and when deleting document (DeleteDocumentAsync), need to provide the partitionKey.

On DeleteDocumentAsync, need to provide `new RequestOptions { PartitionKey = new PartitionKey(book.Title) }`
The key can by found from database > collection > scale and settings partition key .

The partition key is: title   


### Helpful links:

https://azure.microsoft.com/en-us/blog/azure-documentdb-bids-fond-farewell-to-self-links/

https://dzone.com/articles/using-azure-documentdb-and-aspnet-core-for-extreme

