
##  How to use it? 
***

The **GETs** are easy, call the endpoints from the swagger file ([swagger branch](https://github.com/MerryFairyTalesAD440/API/tree/swagger)
).
get returned this for example: https://createcontainer.azurewebsites.net/v1/books/91/pages/1
```javascript
{
"number": "1",
"image_url": "https://imageurl_page1_image1.png",
"languages": [
{
"language": "en_US",
"text_url": "null",
"audio_url": "null"
},
{
"language": "fr_FR",
"text_url": "null",
"audio_url": "null"
}
]
}
```
In order to use the **DELETE** functionality you have to make a DELETE call using the same endpoints as the GET above. However you will recieve no value from calling it because the resource is being removed. A HTTP status code of 200 will be given if a resource deletion is successful. a HTTP status code of 404 will be given if either the bookid, pageid, or languagecode is not found. 

## Design
***
The design is following exactly to the specifics of the swagger file (see above). In the swagger, you can see sample output in json format you'll recieve when calling each endpoint.


### Pull Request
https://github.com/MerryFairyTalesAD440/API/pull/72

### Testing
GET language: [ApiRequest.io](https://www.apirequest.io/5c7da2592247e9000172ae76?at=eyJhcHAiOiI1YzdkYTI1OTIyNDdlOTAwMDE3MmFlNzYiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTQyNDk2MDAsImp0aSI6IjlkNWFlOWZiLTcyMGMtNGI4Yy05OTUxLTZlMzkxZTg5MjhiMCJ9.vJbP00GpolE9mrxHNT07HpssKhFACHtIW7cGqK_DMdA) 
curl -X GET -v -i 'https://createcontainer.azurewebsites.net/v1/books/91/pages/1/language/en_us'

DELETE language: [ApiRequest.io](https://www.apirequest.io/5c7da2592247e9000172ae76?at=eyJhcHAiOiI1YzdkYTI1OTIyNDdlOTAwMDE3MmFlNzYiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTQyNDk2MDAsImp0aSI6IjlkNWFlOWZiLTcyMGMtNGI4Yy05OTUxLTZlMzkxZTg5MjhiMCJ9.vJbP00GpolE9mrxHNT07HpssKhFACHtIW7cGqK_DMdA)
curl -X DELETE -v -i 'https://createcontainer.azurewebsites.net/v1/books/91/pages/1/language/en_us'

GET Page: [ApiRequest.io](https://www.apirequest.io/5c7da2592247e9000172ae76?at=eyJhcHAiOiI1YzdkYTI1OTIyNDdlOTAwMDE3MmFlNzYiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTQyNDk2MDAsImp0aSI6IjlkNWFlOWZiLTcyMGMtNGI4Yy05OTUxLTZlMzkxZTg5MjhiMCJ9.vJbP00GpolE9mrxHNT07HpssKhFACHtIW7cGqK_DMdA)
curl -X GET -v -i 'https://createcontainer.azurewebsites.net/v1/books/91/pages/1/'

DELETE Page: [ApiRequest.io](https://www.apirequest.io/5c7da2592247e9000172ae76?at=eyJhcHAiOiI1YzdkYTI1OTIyNDdlOTAwMDE3MmFlNzYiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTQyNDk2MDAsImp0aSI6IjlkNWFlOWZiLTcyMGMtNGI4Yy05OTUxLTZlMzkxZTg5MjhiMCJ9.vJbP00GpolE9mrxHNT07HpssKhFACHtIW7cGqK_DMdA)
curl -X DELETE -v -i 'https://createcontainer.azurewebsites.net/v1/books/91/pages/1/'

### Wiki

[Link to my Wiki for this sprint](https://github.com/MerryFairyTalesAD440/API/wiki/GET-DELETE-Pages-and-Languages)

### Working Implementation
https://createcontainer.azurewebsites.net/v1/books/91/pages/1/language/en_US
https://createcontainer.azurewebsites.net/v1/books/91/pages/1/


### Time spent
25 hours. I spent a lot of time reasearching Cosmos, APIs, swagger, Azure, building my functions, and making them easily readable. Most of my time was was spent trouble shootings, fixing bugs, and itegrating our code. (estimate time was about 10 hours... way off).