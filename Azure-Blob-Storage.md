### Usage:
##### Uploaded Maria’s json file format in blob storage at -> [access books](https://storageaccount01fw.blob.core.windows.net/container01fw/test.json)

### Considerations:
##### Currently using a public container accessible to anyone, not sure how OAuth or security measures tie-in to this, however for production use we can create a "private" container.


### References:
##### https://github.com/Azure-Samples/storage-blobs-dotnet-quickstart
##### https://docs.microsoft.com/en-us/rest/api/storageservices/blob-service-rest-api
##### https://docs.microsoft.com/en-us/rest/api/storageservices/put-blob
##### https://alexandrebrisebois.wordpress.com/2012/06/24/uploading-an-object-as-json-to-windows-azure-blob-storage/

### Difficulties:
##### 1. Unsure if we will be using the above methods of implementing storage at all (do we need a storage account for sure ?)
##### 2. Unsure if we will be using REST API calls via front-end JavaScript or via C# back-end code hosted somewhere 