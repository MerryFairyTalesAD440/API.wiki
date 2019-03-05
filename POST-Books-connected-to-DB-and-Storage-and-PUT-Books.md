# Tasks completed this sprint:
1. The Swagger page has been updated to include all the new API calls. It's on the swagger branch.
2. I connected the POST /books function to the dev instance of Cosmos DB so that books are being saved in the database. The method returns the book id. 
3. I also created the PUT /books/{bookid} function. It updates an existing book in the database. It will probably be most useful for adding the cover image or updating the basic info for the book like description. It currently returns the added book. I will probably change it to just returning a success message later.
4. I converted Brad's create container function into a Util class that I call from within my POST /books function. It now creates a new container for a newly added book in the dev storage resource. It won't create a container if one with that name already exists. 

# POST /books function:

### POST https://melanieoneboxfunctionsprint3.azurewebsites.net/v1/books
#### request body:
{ "title": "Harry Potter", "description": "An orphaned 11 year old boy discovers he's a wizard.", "author": "J.K. Rowling" }


#### response:
4c1b1f99-c742-435b-a31e-fe1d2540568e

# PUT /books/{bookid} function:

### PUT https://melanieoneboxfunctionsprint3.azurewebsites.net/v1/books/{bookid}
(depending on which REST client you use to call the endpoint, you may need to add a $ before {bookid} - like this:
https://melanieoneboxfunctionsprint3.azurewebsites.net/v1/books/${bookid} )
#### path variable: 
**bookid** f7603c88-278c-4211-bfc8-549644172954
#### request body:
	{
	  "id": "f7603c88-278c-4211-bfc8-549644172954",
          "description": "This lovely French children's book teaches lessons about life and human nature.",
          "author": " Antoine de Saint-Exupery",
	  "title": "The Little Prince"
	}

#### response:
{"id":"f7603c88-278c-4211-bfc8-549644172954","description":"This lovely French children's book teaches lessons about life and human nature.","author":" Antoine de Saint-Exupery","cover_image":null,"title":"The Little Prince","pages":null}

Will return 404 if bookid not found
