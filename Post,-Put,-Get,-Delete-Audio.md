In order to interact with the audio_url value on a specific page of a specific book the user can call the following url: v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/audio using POST, PUT, GET, or DELETE. The bookId, pageId, and languageCode values should be replaced with the values of the book, page, and language you intend to work with.

* Using POST will add a new audio_url if one doesn't already exist, it won't do anything if there's already a value.
* Using PUT will either add an audio_url if it doesn't exist, or it will replace the existing value if it does.
* Using GET will retrieve the audio_url if it exists.
* Using DELETE will remove the audio_url value if it exists.

Production url: https://ad440prodfunctiontemplate.azurewebsites.net/v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/audio

An example JSON that can be passed when using POST to set the French audio for page 1, PUT could also be used in place of POST here, if PUT is used the value will be replaced even if it exists:
```
"curl -X POST -d '{
    "id": "foobar",
    "description": "test",
    "author": "Adams",
    "cover_image": "blank",
    "title": "Test Book",
    "pages": [
        {
            "number": "1",
            "image_url": "https://imageurl_page1_image1.png",
            "languages": [
                {
                    "language": "en_US",
                    "text_url": null,
                    "audio_url": "https://audiourl1.mp3"
                },
                {
                    "language": "fr_FR",
                    "text_url": "helloworld.txt",
                    "audio_url": "https://audiourl2.mp3"
                }
            ]
        },
        {
            "number": "2",
            "image_url": "https://imageurl_page2_image2.png",
            "languages": [
                {
                    "language": "en_US",
                    "text_url": "text.txt",
                    "audio_url": "https://audiourl3.mp3"
                },
                {
                    "language": "fr_FR",
                    "text_url": "texturl.txt",
                    "audio_url": "https://audiourl4.mp3"
                }
            ]
        }
    ]
}' -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/foobar/pages/1/languages/fr_FR/audio'"
```

An example curl command that can be used to GET the audio_url for a book, same command could replace GET with DELETE to remove the audio_url instead of retrieving it:

```
curl -X GET -d '{
    "id": "bfd87bdd-4246-44a5-9dfa-bad8fa27fe3d",
    "description": "The acclaimed debut novel tells the outrageously funny, fantastic adventure story of Harry Potter",
    "author": "JK Rowling",
    "cover_image": null,
    "title": "Harry Potter And The Sorcerers Stone",
    "pages": {
        "number": "1",
        "image_url": null,
        "languages": {
            "language": "fr_FR",
            "text_url": null,
            "audio_url": "testurl.com"
        }
    },
    "_rid": "QO9LAPsfmOOFAQAAAAAAAA==",
    "_self": "dbs/QO9LAA==/colls/QO9LAPsfmOM=/docs/QO9LAPsfmOOFAQAAAAAAAA==/",
    "_etag": "\"6300dea6-0000-0000-0000-5c91ac340000\"",
    "_attachments": "attachments/",
    "_ts": 1553050676
}' -v -i 'https://ad440-dev-function.azurewebsites.net/v1/books/bfd87bdd-4246-44a5-9dfa-bad8fa27fe3d/pages/1/languages/fr_FR/audio'```