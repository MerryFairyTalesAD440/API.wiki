Please see 1 possible currently working implementation for creating a document in our CosmosDB account "ad440cosmosdb" (which is using the MongoDB API back-end)  -> [https://github.com/MerryFairyTalesAD440/API/tree/francesco-mongodb](https://github.com/MerryFairyTalesAD440/API/tree/francesco-mongodb)

The function can be called from:

[https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/api/writeDoc?code=7JOUz0FWc/qM8RQ8Ka7Ksvm8mYFaiiCyxx1Io15nIViqN2R14CPMyQ==](https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/api/writeDoc?code=7JOUz0FWc/qM8RQ8Ka7Ksvm8mYFaiiCyxx1Io15nIViqN2R14CPMyQ==)

And the following JSON can be passed in the body of the POST request:

`{
	"id":"0",
	"title" : "Cinderella",
	"description" : "children's book",
	"author":"random author"
}`

### usage:
```
curl -X POST -d '{ 
  "id":"0", 
  "title" : "Cinderella",
  "description" : "children'\''s book",
  "author":"random author" 
}' -v -i 'https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/api/writeDoc?code=7JOUz0FWc/qM8RQ8Ka7Ksvm8mYFaiiCyxx1Io15nIViqN2R14CPMyQ=='
```