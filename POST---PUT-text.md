created a function to update the text_url field of the AD440 CosmosDB instance when the following url is Posted : v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/text

### usage:
MacOS
```
curl -X POST -d '{
	"text_url" : "https://myupdatedtexturl.txt"
}' -v -i 'https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/books/francesco/pages/1/languages/en_US/text'
```

Windows
```
curl -X POST -d "{
	'text_url' : 'https://myupdatedtexturl.txt'
}" -v -i "https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/books/francesco/pages/1/languages/en_US/text"
```
