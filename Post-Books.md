**Task 1** (1 hour): Researched how to create REST calls in C# with Azure Functions. Spent some time looking at different examples and trying to understand how all the parts would work together for our project.

**Task 2** (2 hours): I updated the Swagger page to have a JSON book object as a parameter for the API calls, rather than form data. I also put Maria's updated model in yaml file. The updated yaml file has been committed to the swagger branch of the API repo. I also uploaded a swagger-ui-dist folder on that branch. If you download that folder to your computer and click on the index.html file, it will run our API documentation in the Swagger UI. It doesn't work in Chrome when running locally, but you can use Firefox or Edge. At some point, we'll want to incorporate this swagger documentation page into our project.
https://github.com/MerryFairyTalesAD440/API/tree/swagger

**Task 3** (1 hour): Downloaded all the software and tools needed for development, including VS Code and necessary extensions, and got development environment set up. Did some research on what tools were needed. Provisioned testing resources from DevOps team.

**Task 4** (3 hours): Created a basic Azure Function to add a new book to Cosmos DB. I spent at least an hour trying to test my function locally with Function Core Tools and the Cosmos DB Emulator. However, I could not get my local testing environment to work correctly. I finally just deployed it to my Azure testing environment that Clint set up, and it worked fine. I created a collection in my testing Cosmos DB resource to store the books. I ran my function in Azure and was able to post books to the database. A lot of the time in this task was spent learning how to create and edit Azure functions in VS Code, understanding the different pieces of the Functions project, and learning about how all the parts work together.

**Task 5** (1 hour): Talked to Brad and did some research about how to call an Azure Function from within another Function. We think maybe Azure Durable Functions might make sense for this. I also updated my function to set a GUID for the book id, which will also be used as the id when stored in Cosmos DB. This id will be used to retrieve the book when the books/{id} call gets implemented. I decided to have the Post Books call return the whole JSON book object, including the id (rather than just the id).

I haven't deployed my Function to our class project yet, because it still needs to be integrated with Brad's container creation function and Francesco's write to Cosmos DB function. Also, I haven't implemented the Google auth part yet, but I did some research on how to implement it. These will be my next steps, but they probably won't happen till Sprint 3. 
(Estimate for this sprint: 5 hours, Actual total: 8 hours)

Code:
https://github.com/MerryFairyTalesAD440/API/tree/post-books-function

My Post Books API call can be tested here:
http://www.apirequest.io/5c5af70d9dfa290001266f91?at=eyJhcHAiOiI1YzVhZjcwZDlkZmEyOTAwMDEyNjZmOTEiLCJhdWQiOiI2dVowbk9qZnJyOE5JajRyOEk2Tk51clN2RjdWWTJtTCIsInZlciI6IjEiLCJvcmciOiIwOjAiLCJwZXJtaXNzaW9ucyI6eyIwOjAiOnsic2NwIjoiY3JlYXRlOndvcmtzcGFjZXMgcmVhZDp3b3Jrc3BhY2VzIHVwZGF0ZTp3b3Jrc3BhY2VzIGRlbGV0ZTp3b3Jrc3BhY2VzIn19LCJleHAiOjE1NTIwMDMyMDAsImp0aSI6IjA2ZGNiYTZiLWM2YjEtNGM2Zi05NzVhLTNlMDg4MTQ1MDdkMCJ9.4-QW-56Bn9-uIwuc2KaO3PIDGhIxoukB1klxz5a6lRA

Url:
POST  https://melanieoneboxfunctionsprint2.azurewebsites.net/api/books

In the body of the POST call, put a JSON book in this format:

{
  "title": "Harry Potter",
  "description": "An orphaned 11 year old boy discovers he's a wizard.",
  "author": "J.K. Rowling"
}

It will return a JSON book in this format:

{
  "id": "4c1b1f99-c742-435b-a31e-fe1d2540568e",
  "title": "Harry Potter",
  "description": "An orphaned 11 year old boy discovers he's a wizard.",
  "author": "J.K. Rowling"
}
