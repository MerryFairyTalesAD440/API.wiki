**Task 1** (1 hour): Researched how to create REST calls in C# with Azure Functions. Spent some time looking at different examples and trying to understand how all the parts would work together for our project.

**Task 2** (2 hours): I updated the Swagger page to have a JSON book object as a parameter for the API calls, rather than form data. I also put Maria's updated model in yaml file. The updated yaml file has been committed to the swagger branch of the API repo. I also uploaded a swagger-ui-dist folder on that branch. If you download that folder to your computer and click on the index.html file, it will run our API documentation in the Swagger UI. It doesn't work in Chrome when running locally, but you can use Firefox or Edge. At some point, we'll want to incorporate this swagger documentation page into our project.
https://github.com/MerryFairyTalesAD440/API/tree/swagger

**Task 3** (1 hour): Downloaded all the software and tools needed for development, including VS Code and necessary extensions, and got development environment set up. Did some research on what tools were needed. Provisioned testing resources from DevOps team.

**Task 4** (3 hours): Created a basic Azure Function to add a new book to Cosmos DB. I spent at least an hour trying to test my function locally with Function Core Tools and the Cosmos DB Emulator. However, I could not get my local testing environment to work correctly. I finally just deployed it to my Azure testing environment that Clint set up, and it worked fine. I created a collection in my testing Cosmos DB resource to store the books. I ran my function in Azure and was able to post books to the database. A lot of the time in this task was spent learning how to create and edit Azure functions in VS Code, understanding the different pieces of the Functions project, and learning about how all the parts work together.

**Task 5** (1 hour): Talked to Brad and did some research about how to call an Azure Function from within another Function. We think maybe Azure Durable Functions might make sense for this. I also updated my function to set a GUID for the book id, which will also be used as the id when stored in Cosmos DB. This id will be used to retrieve the book when the books/{id} call gets implemented. I decided to have the Post Books call return the whole JSON book object, including the id (rather than just the id).

**Task 6** (3 hours): Last week, my testing Cosmos DB database was deleted and so my function no longer connected to a database. It turns out that the testing database was set up as Cosmos DB that used the SQL API, but the new common resources created for testing uses the Mongo API. This means that the code I had for added a book to the database doesn't work anymore. I spend some time researching the differences, but ultimately my task for Sprint 2 did not require connection to the database. Therefore, I decided to refactor my function to just return a generated GUID which represents the book id for the newly added book.

My code:
https://github.com/MerryFairyTalesAD440/API/tree/post-books-function

My Post Books API call can be tested here:
https://www.apirequest.io/5c7373852a90660001b0549f?at=eyJhcHAiOiI1YzczNzM4NTJhOTA2NjAwMDFiMDU0OWYiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTM2NDQ4MDAsImp0aSI6IjgxMDdiZTA3LTFkNTItNDQ4ZC1hZmUxLWYwYThlMjRlMDVjNiJ9.Fe_wVREZt-6qIneOs9-9wkQbIRMXE9OpqXjYIUlLpdQ

Url:
POST  https://melanieoneboxfunctionsprint2.azurewebsites.net/v1/books

In the body of the POST call, put a JSON book in this format:

{
  "title": "Harry Potter",
  "description": "An orphaned 11 year old boy discovers he's a wizard.",
  "author": "J.K. Rowling"
}

It will return a book id for the newly added book (just dummy data for now):

"4c1b1f99-c742-435b-a31e-fe1d2540568e"
