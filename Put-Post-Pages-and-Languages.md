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

### One Box URL - 
https://merryfairytales.azurewebsites.net/v1/

### Post/Put One Box Pages URL-
* https://merryfairytales.azurewebsites.net/v1/books/{bookid}/pages/{pageid}
* https://merryfairytales.azurewebsites.net/v1/books/{bookid}/pages/

### Post/Put Languages One Box URL- 
https://merryfairytales.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}


### Sample Paths for objects that exist in DB
* https://merryfairytales.azurewebsites.net/v1/books/91/pages/2/language/fr_FR
* https://merryfairytales.azurewebsites.net/v1/books/91/pages/2/
* https://merryfairytales.azurewebsites.net/v1/v1/books/91/pages

## Working Development Endpoints
Other endpoints in the works for this week.

### Sas token generation-

* https://ad440-dev-function.azurewebsites.net/v1/sastoken
* post { "container" : "merryfairytalesassets"  }
*  200 - "uri":  &  "token":  &  "message":

----------------------------------------------------------------------------------------------------------------------

# Page routing


### Post Page in Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/
* 200 - "message"  &   "page" :

----------------------------------------------------------------------------------------------------------------------

### Put Page in Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}
* Pass book object in body
* 200 -Page language successfully updated.

---------------------------------------------------------------------------------------------------------------------

### Get Pages from Book
*  https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages
*  200 - List of Pages

-------------------------------------------------------------------------------------------------------------------

### Delete Page from Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}
* 200 - "message" : "Page successfully deleted."

------------------------------------------------------------------------------------------------------------------

### Get Page of Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}
* 200 - Page Object

------------------------------------------------------------------------------------------------------------------

# Language routing 


### Get All Languages For Page
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language
*  200 - List of Languages

-----------------------------------------------------------------------------------------------------------------

### Get Language on Page
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}
* 200 - Language Object

----------------------------------------------------------------------------------------------------------------

### Delete Language from Page
*  https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}
*  200 - "message" : "Language successfully removed."

---------------------------------------------------------------------------------------------------------------

### Post Language in Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}
* Post book object in body
* 200 - "message":  &  "language":

---------------------------------------------------------------------------------------------------------------------
### Put Language in Book
* https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}/pages/{pageid}/language/{languagecode}
* Put book object in body
* 200 - Page language successfully updated.

--------------------------------------------------------------------------------------------------------------------

### JSON Objetct to test with

{
	"id": "91",
	"description": "The novel represents Twain's first attempt at historical fiction.",
	"author": "Mark Twain",
	"cover_image": "test",
	"title": "The Prince and the Paupers",
	"pages": [{
			"number": "1",
			"image_url": "https://imageurl_page1_image1.png",
			"languages": {
				"language": "fr_FR",
				"text_url": "https://contenturl_fr_FR_UNIQUE_ID.txt",
				"audio_url": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
			}
		},
		{
			"number": "2",
			"image_url": "https://imageurl_page1_image1.png",
			"languages": {
				"language": "fr_FR",
				"text_url": "https://contenturl_fr_FR_UNIQUE_ID.txt",
				"audio_url": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
			}
		},
		{
			"number": "3",
			"image_url": "https://imageurl_page1_image1.png",
			"languages": {
				"language": "fr_FR",
				"text_url": "https://contenturl_fr_FR_UNIQUE_ID.txt",
				"audio_url": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
			}
		}
	]
}