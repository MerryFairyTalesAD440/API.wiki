## Function Configuration -

### APPLICATION KEYS
* "COSMOS_NAME":""
* "KEY_VAULT_URI":""
* "STORAGE_NAME":""


### KEY VAULT KEYS STORED IN JSON FORMAT
* {
	* "COSMOS_URI":"",
	* "COSMOS_KEY":"",
	* "COSMOS_DB":"",
	* "COSMOS_COLLECTION":""
* }


 
### To Test
Functions verify route variables are in json object.  Rejects request if they are not.

### Recommend using Postman
* https://www.getpostman.com/downloads
* https://app.getpostman.com/join-team?invite_code=e7c84b51d729a17ccf727338a13d5ff2

### Development URL - 
https://ad440-dev-function.azurewebsites.net/v1/

### Post/Put Pages URL-
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/

### Post/Put Languages URL- 
https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}


### Sample Paths for objects that exist in DB
* https://ad440-dev-function.azurewebsites.net/v1/books/72a1/pages/2/language/fr_FR
* https://ad440-dev-function.azurewebsites.net/v1/books/72a1/pages/2/
* https://ad440-dev-function.azurewebsites.net/v1/books/72a1/pages


### JSON Objetct to test with

{
	"id": "72a1",
	"title": "The Prince and the Paupers",
	"description": "The novel represents Twain's first attempt at historical fiction.",
	"author": "Mark Twain",
	"cover_image":"https://contenturl_en_US_UNIQUE_ID.jpg",
	"pages": [{
			"number": "1",
			"image_url": "https://imageurl_page1_image1.png",
			"languages": [{
					"language": "en_US",
					"text_url": "https://contenturl_en_US_UNIQUE_ID.txt",
					"audio_url": "https://audiourl.en_US_UNIQUE_ID.mp3"
				},
				{
					"language": "fr_FR",
					"text_url": "https://contenturl_fr_FR_UNIQUE_ID.txt",
					"audio_url": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
				}
			]
		},
		{
			"number": "2",
			"image_url": "https://imageurl_page2_image2.png",
			"languages": [{
					"language": "en_US",
					"text_url": "https://contenturl_en_US_UNIQUE_ID.txt",
					"audio_url": "https://audiourl.en_US_UNIQUE_ID.mp3"
				},
				{
					"language": "fr_FR",
					"text_url": "https://contenturl_fr_FR_UNIQUE_ID.txt",
					"audio_url": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
				}
			]
		}
	]
}