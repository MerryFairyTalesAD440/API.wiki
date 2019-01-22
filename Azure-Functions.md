## Set Up -

* Used Microsoft Imagine to download Visual Studio 2017 Enterprise.
* Configured VS environment.
* Tied VS to my Azure student account

## Investigate Azure Functions -
Spend a few hours toying around with Azure functions through the portal and through VS.

## Build Simple Sample API -
* Build simple api that takes a name query string and responds with a message based on which name is posted. API responds with json
* Deploy API to Azure
* Push Simple Sample API to Github repo

## Challenges -
* I originally did not return json from the API.  Made revisions and deployed.
* I forgot how people would be accessing the API and didn't take CORS into account.  Revised API to handle CORS and deployed. (Thank you Nathan!)
