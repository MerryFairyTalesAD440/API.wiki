### Latest JSON Blob as discussed 1/22/2019 in class.
The image url is now under each pages and not language specific.

```
{
  "book": [
    {
      "id": 1,
      "title": "Cinderella",
      "description": "Cinderella is a folk tale embodying a myth-element of unjust oppression and triumphant reward.",
      "author": "Marcia Brown",
      "pages": [
        {
          "number": 1,
          "image_url": "https://imageurl_page1_image1.png",
          "languages": [
            {
              "language": "en_US",
              "text": "https://contenturl_en_US_UNIQUE_ID.txt",
              "audio": "https://audiourl.en_US_UNIQUE_ID.mp3"
            },
            {
              "language": "fr_FR",
              "text": "https://contenturl_fr_FR_UNIQUE_ID.txt",
              "audio": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
            }
          ]
        },
        {
          "number": 2,
          "image_url": "https://imageurl_page2_image2.png",
          "languages": [
            {
              "language": "en_US",
              "text": "https://contenturl_en_US_UNIQUE_ID.txt",
              "audio": "https://audiourl.en_US_UNIQUE_ID.mp3"
            },
            {
              "language": "fr_FR",
              "text": "https://contenturl_fr_FR_UNIQUE_ID.txt",
              "audio": "https://audiourl._fr_FR_UNIQUE_ID.mp3"
            }
          ]
        }
      ]
    }
  ]
}
```