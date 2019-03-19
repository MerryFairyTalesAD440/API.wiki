# Page Image URL

## Function name: GetPageImage
### GET /book/{bookid}/pages/{pageid}/image
1. Add the settings needed on local.settings.json file (COSMOS_NAME and KEY_VAULT_URI)
2. Instantiate AzureServiceTokenProvider and KeyVaultClient
3. Call the KeyVaultClient.GetSecretAsync with key vault uri and cosmos name to get the secrets. Secrets returned as json object.
4. Parsed the secrets to get the cosmos uri, cosmos key, database and collection.
5. Connect to the cosmos endpoint with authorization key.
6. CreateDocumentQuery by calling the UriFactory.CreateDocumentCollectionUri with params of database and collection. (Note, pls make sure that FeedOptions is included when creating document query and it should have a property that sets EnableCrossPartitionQuery = true)
7. Add a validation to check the bookid, pageid if exists, if not return 404.
8. Return the page image url with 200 Status code.
		
	

## Function name: PostPageImage
### POST /book/{bookid}/pages/{pageid}/image
1. Same as Get page image steps 1-7
2. Check if the page image url is null then we can only create/upload new image url, otherwise return error
3. Update the json blon with the image url based on the request
4. Return 200 for the successful creation of image url.
	

## Function name: PutPageImage
### PUT /book/{bookid}/pages/{pageid}/image
1. Same as Get page image steps 1-7
2. Check if page image is not null, then we can only update the existing image, otherwise return error.
3. Update the json blob with the new image url based on the request.
4. Return 200 for the successful update of image url.

## Function name: DeletePageImage
### DELETE /book/{bookid}/pages/{pageid}/image
1. Same as Get page image steps 1-7
2. Check if the page image is not null, then we can delete the image, otherwise return error code
3. Update the json blob to set the image as null.
4. Return 200 for the successful deletion of image url.
	
### Working Implementation:
https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/image
 * GET will return the image url that was stored in the Azure Storage container blob
 * POST is for creating/uploading new image url for the page
 * PUT is for updating the image url for the page
 * DELETE is for the deletion of the page image url.

### cURL commands:

**GET** 

`curl -X GET -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/e5a527e2-fbf8-48ad-869f-dffcb2f6403a/pages/1/image'`

**DELETE** 

`curl -X DELETE -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/e5a527e2-fbf8-48ad-869f-dffcb2f6403a/pages/1/image'`


**POST** 

`curl -X POST -d '{"image_url":"https://sample_imageurl.jpg"}' -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/e5a527e2-fbf8-48ad-869f-dffcb2f6403a/pages/1/image'`


**PUT** 

`curl -X PUT -d '{"image_url":"https://sample_imageurl_updated.jpg"}' -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/e5a527e2-fbf8-48ad-869f-dffcb2f6403a/pages/1/image'`

 
### Pull Request:
https://github.com/MerryFairyTalesAD440/API/pull/110 (Initial Pull request that was connected to azure container storage, but later on changed to remove the container connection because the UI team will do the upload on their end)

New Pull Request to do the CRUD operations for image url:

https://github.com/MerryFairyTalesAD440/API/pull/111

Bug Fixed: 

https://github.com/MerryFairyTalesAD440/API/issues/117

PR to the bug fixed:

https://github.com/MerryFairyTalesAD440/API/pull/120



**Time Spent: 15 hours**

**Time Estimate: 13 hours**
