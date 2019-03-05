created a function to update the text_url field of the AD440 CosmosDB instance when the following url is Posted : v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/text

### usage:
MacOS
```
curl -X POST -d '{
    "id": "foobar",
    "description": "test",
    "author": "barbaz",
    "cover_image": "blank2",
    "title": "aBook",
    "pages": [
        {
            "number": "1",
            "image_url": "https://imageurl_page1_image1.png",
            "languages": [
                {
                    "language": "en_US",
                    "text_url": "https://myupdatedtexturl.txt",
                    "audio_url": null
                },
                {
                    "language": "fr_FR",
                    "text_url": "helloworld",
                    "audio_url": null
                }
            ]
        },
        {
            "number": "2",
            "image_url": "https://imageurl_page2_image2.png",
            "languages": [
                {
                    "language": "en_US",
                    "text_url": "mytesturl.txt",
                    "audio_url": null
                },
                {
                    "language": "fr_FR",
                    "text_url": "francescoTestUrl.txt",
                    "audio_url": null
                }
            ]
        }
    ]
}' -v -i 'https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/books/francesco/pages/1/languages/en_US/text'
```
Windows (returns 200)
```
curl -X POST -d "{
    'id': 'foobar',
    'description': 'test',
    'author': 'barbaz',
    'cover_image': 'blank2',
    'title': 'aBook',
    'pages': [
        {
            'number': '1',
            'image_url': 'https://imageurl_page1_image1.png',
            'languages': [
                {
                    'language': 'en_US',
                    'text_url': 'https://myupdatedtexturl.txt',
                    'audio_url': null
                },
                {
                    'language': 'fr_FR',
                    'text_url': 'helloworld',
                    'audio_url': null
                }
            ]
        },
        {
            'number': '2',
            'image_url': 'https://imageurl_page2_image2.png',
            'languages': [
                {
                    'language': 'en_US',
                    'text_url': 'mytesturl.txt',
                    'audio_url': null
                },
                {
                    'language': 'fr_FR',
                    'text_url': 'francescoTestUrl.txt',
                    'audio_url': null
                }
            ]
        }
    ]
}" -v -i 'https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/books/francesco/pages/1/languages/en_US/text'
```


Windows (returns 404: book not found since we are posting fewer pages than the existing book has in the db)
```
curl -X POST -d "{
    'id': 'foobar',
    'description': 'test',
    'author': 'barbaz',
    'cover_image': 'blank2',
    'title': 'aBook',
    'pages': [
        {
            'number': '1',
            'image_url': 'https://imageurl_page1_image1.png',
            'languages': [
                {
                    'language': 'en_US',
                    'text_url': 'https://myupdatedtexturl.txt',
                    'audio_url': null
                },
                {
                    'language': 'fr_FR',
                    'text_url': 'helloworld',
                    'audio_url': null
                }
            ]
        }
    ]
}" -v -i "https://ad4401boxfransprint263s2plkbwxejg.azurewebsites.net/v1/books/francesco/pages/1/languages/en_US/text"
```
