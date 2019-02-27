### Research SAS Tokens
I spent a couple of hours researching SAS Tokens.

### Code up GetSASToken Solution
First attempt at SAS Token creation.
Set up configuration.  Found out Azure functions no longer support Configuration Manger as of .NET 2.  Find work around and came up with Configuration Builder.  Configuration builder is similar not not quite the same as Manager.
Time 1 hr

### Create Console Application To Test SAS Token Validity
Create console application to test uploading a text file and an image to a private azure storage container.
Uploads successful.  
Time 1.5 hrs

## Set Up Dev Environment in Azure
Set up dev environment in Azure using class account.
Time 1.0 hr

### Refactor GetSasToken project and deploy to Azure 
Refactor project and deploy to class account.  Test uploading images and text files using console application.  
Project successfully deployed and uploaded to github.
Time 1.0 hr

### Function url
https://merryfairytales.azurewebsites.net/v1/sastoken

post json "containername" : "name-of-container" in the body

function will check for if the container exists, if it does, it will respond with a token.  if the container doesn't exist it will return an error letting the client know there is no such container.

if the wrong parameters are passed, function returns an error message letting the client know the wrong info was passed and gives an example of what should be posted.

Function config keys -
    KEY_VAULT_URI      <Key Vault Uri>
    STORAGE_NAME       <Storage Account>

### Curl commands
Windows curl command - 
curl -X POST -d "{'container':'getsastoken'}" -v -i "https://merryfairytales.azurewebsites.net/v1/sastoken"

Linux curl command -
curl -X POST -d '{"container":"getsastoken"}' -v -i 'https://merryfairytales.azurewebsites.net/v1/sastoken'

### Set up Key Vault in Azure and Refactor project
Set up Key Vault and refactor project to use Key Vault.
Test locally, deploy, and test class account.
Tests successful.  Update github repo
Time 1.5 hr

### Total time spent on feature
8 hrs
