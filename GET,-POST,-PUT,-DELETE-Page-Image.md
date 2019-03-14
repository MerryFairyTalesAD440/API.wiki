# Page Image URL

## Function name: GetPageImage
### GET /book/{bookid}/pages/{pageid}/imageurl
1. Add the settings needed on local.settings.json file (COSMOS_NAME and KEY_VAULT_URI)
2. Instantiate AzureServiceTokenProvider and KeyVaultClient
3. Call the KeyVaultClient.GetSecretAsync with key vault uri and cosmos name to get the secrets. Secrets returned as json object.
4. Parsed the secrets to get the cosmos uri, cosmos key, database and collection.
5. Connect to the cosmos endpoint with authorization key.
6. CreateDocumentQuery by calling the UriFactory.CreateDocumentCollectionUri with params of database and collection. (Note, pls make sure that FeedOptions is included when creating document query and it should have a property that sets EnableCrossPartitionQuery = true)
7. Add a validation to check the bookid, pageid if exists.
8. Return the page image url.
		
	

## Function name: PostPageImage
### POST /book/{bookid}/pages/{pageid}/imageurl
1. Same as Get page image steps 1-7
2. Check if the page image url is null then we can only create/upload new image, otherwise return error
3. Access the storage account
4. Create the cloud blob client
5. Get the container reference ("images")
6. Add the file into the container storage
7. Update the json blon with the image url
8. Return 200 for successful upload
	

## Function name: PutPageImage
### PUT /book/{bookid}/pages/{pageid}/imageurl
1. Same as Get page image steps 1-7
2. Check if page image is not null, then we can only update the existing image, otherwise return error.
3. Access the storage account
4. Create the cloud blob client
5. Get the container reference ("images")
6. Save/Add the file into the container storage
7. Delete the old image file
8. Update the json blob with the new image url
	

## Function name: DeletePageImage
### DELETE /book/{bookid}/pages/{pageid}/imageurl
1. Same as Get page image steps 1-7
2. Check if the page image is not null, then we can delete the image, otherwise return error code
3. Access the storage account, create blob client, get the container reference
4. Get the filename of the image to delete (this is a guid format)
5. Call the blockBlob.DeleteIfExistsAsync() to delete it in the container blob
6. Update the json blob to set the imageurl as null.
	
Once deployed to Azure, don't forget to add the following in the application settings of the function:

**STORAGE_NAME : ad440devstore**

### Working Implementation:
https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/imageurl
 * GET will return the image url that was stored in the Azure Storage container blob
 * POST is for uploading new image for the page
 * PUT is for updating the image for the page (this will replace the old image and delete from container)
 * DELETE is for the deletion of image from container blob and book json blob.

**For POST/PUT:**
Please use postman in order to upload file.
In Postman -> Body -> form-data -> Key -> Select dropdown -> File -> Select the file to upload for Value

 
### Pull Request:
https://github.com/MerryFairyTalesAD440/API/pull/110


Time Spent: 15 hours

Time Estimate: 13 hours
