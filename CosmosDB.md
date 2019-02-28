Please see 1 possible currently working implementation for creating a document in our CosmosDB account "ad440cosmosdb" (which is using the MongoDB API back-end)  -> [https://github.com/MerryFairyTalesAD440/API/tree/francesco-mongodb](https://github.com/MerryFairyTalesAD440/API/tree/francesco-mongodb)

The function can be called from:

https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/writeDoc

And the following JSON can be passed in the body of the POST request:

`{
	"id":"0",
	"title" : "Cinderella",
	"description" : "children's book",
	"author":"random author"
}`

### usage:
MacOS :
```
curl -X POST -d '{ 
 "id":"0", 
 "title" : "Cinderella", 
 "description" : "children'\''s book", 
 "author":"random author" 
}' -v -i 'https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/writeDoc'
```
Windows :
```
curl -X POST -d "{ 
 'id':'0', 
 'title' : 'Cinderella', 
 'description' : 'childrens book', 
'author':'random author' 
}" -v -i "https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/writeDoc"
```