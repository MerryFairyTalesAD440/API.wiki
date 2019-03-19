In order to interact with the audio_url value on a specific page of a specific book the user can call the following url: v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/audio using Post, Put, Get, or Delete. The bookId, pageId, and languageCode values should be replaced with the values of the book, page, and language you intend to work with.

* Using Post will add a new audio_url if one doesn't already exist, it won't do anything if there's already a value.
* Using Put will either add an audio_url if it doesn't exist, or it will replace the existing value if it does.
* Using Get will retrieve the audio_url if it exists.
* Using Delete will remove the audio_url value if it exists.

Production url: https://ad440prodfunctiontemplate.azurewebsites.net/v1/books/{bookId}/pages/{pageId}/languages/{languageCode}/audio

An example JSON that can be passed to Post, Put or Delete:
```
"{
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
}"
```