My focus during this sprint was on adding the GET books/{bookid} function and getting all the methods I was responsible for working correctly with Key Vault. I also did some refactoring to add additional validation and error handling. I ended up just adding the create container code into my add new book function (it had been a separate library). I also added code to delete the container from storage if a book is deleted (to the DELETE books/{bookid} function). I fixed several bugs during the sprint. The most significant one is that the update book function would sometimes create a new book with the same ID, rather than updating the original one. Fixing that bug helped me learn more about Cosmos DB and the SQL API. It turns out that Cosmos views the unique ID of an object as a combination of its ID and the partition key. So, it can have two objects in the collection with the same ID if the partition keys are different. I had been using the UpsertAsync() method, which replaces OR creates a new document depending on whether Cosmos thinks the object you are updating already exists or not. If the partition key is undefined (if you don't include a reference to it in the code), it sometimes thinks the updated document doesn't exist in the collection and so it creates a new one. To ensure that you are updating an existing object, you have to use the ReplaceDocumentAsync() method and include a SelfLink() reference. That is now what the update book function does, so it should always update correctly now.

THE FUNCTIONS:

Get all the books:
#### GET https://ad440-dev-function.azurewebsites.net/v1/books

Add a book (also creates a storage container for the book - the name of the containter is the book's title - all lowercase and spaces replaced with hyphens):
#### POST https://ad440-dev-function.azurewebsites.net/v1/books

Get a book by id:
#### GET https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}

Update a book (can only update the description, author, and cover image with this function - title shouldn't change because of container):
#### PUT https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}

Delete a book (also deletes the book's storage container):
#### DELETE https://ad440-dev-function.azurewebsites.net/v1/books/{bookid}