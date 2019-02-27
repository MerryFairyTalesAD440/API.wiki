1. Install Visual Studio Code.

2. Install version 2.x of the Azure Functions Core Tools, which is still in preview.

3. Install the specific requirements for C# (C# for Visual Studio Code and .NET Core CLI tools*).

4. Install the Azure Function extension.

5. Create an Azure Functions project.

6. Create an HTTP triggered function.
A function is created in C# language using the template for an HTTP-triggered function.
For this time, I created a dummy data to list all books.
- Created a Book, Page, and Language objects with getter/setter.
- Created a method getJsonBooks() that will return a list of dummy books.
- On main async task run method calls the JsonConvert.SerializeObject to convert the list of books and returns OkObjectResult with the jsonFormatted string.

7. Test the function locally.
[GET] http://localhost:7071/api/books

_Note: Versioning in Azure Functions_
The simplest pattern to implement versioning in Azure Functions is using URLs. The HttpTriggerAttribute allows the definition of a custom route where the expected version is set.

```
[FunctionName("books")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = "v1/books")] HttpRequest req,
            ILogger log)
```

Or the other way is to set the Route = null in the function and add the following in host.json file: 
```
"extensions": {
    "http": {
      "routePrefix": "v1"
    }
}
```

8. Publish the project to Azure.

9. Test the function in Azure.


Followed all the above steps through Azure documentation here:
https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code


Working implementation:
https://merry-fairy-tales.azurewebsites.net/api/v1/books


New pull request to merge to develop branch: https://github.com/MerryFairyTalesAD440/API/pull/35

Time Spent: 7 hrs

Time Estimated: 5 hrs


