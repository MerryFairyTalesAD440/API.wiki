
**1. Log into the Azure Portal: https://portal.azure.com**

**2. Click on "+ Create a resource" from the left menu**

<img width="500" alt="step02" src="https://user-images.githubusercontent.com/25112069/51572362-146ba680-1e5a-11e9-8e74-b2d9294ab50d.png">

**3. In the search field, type "function app"**

<img width="500" alt="step03" src="https://user-images.githubusercontent.com/25112069/51572366-16356a00-1e5a-11e9-9eef-2f2589a176cd.png">

**4. Click "create"**

<img width="500" alt="step04" src="https://user-images.githubusercontent.com/25112069/51572368-17ff2d80-1e5a-11e9-8855-292717e25a52.png">

**5.**
*     for app name type something unique.
*     create new resource.
*     consumption plan
*     US WEST 2
*     .net
*     Create new (default)
*     Click create at the bottom
   
**6. Click function app.**

<img width="500" alt="step06" src="https://user-images.githubusercontent.com/25112069/51572370-19305a80-1e5a-11e9-8e12-96de69da8821.png">

# NOTE: If your resouce hasn't finished building yet, you'll need to wait.

**7. After the build, refresh, and see the resouce you created.**

<img width="500" alt="step07" src="https://user-images.githubusercontent.com/25112069/51572372-1c2b4b00-1e5a-11e9-80d9-c852e5bacce3.png">

**8. Expand the resource by clicking on the carrot to the left of the name**

**9. Click "Function"**

**10. Click "+ New Function"**

<img width="500" alt="step10" src="https://user-images.githubusercontent.com/25112069/51572360-1170b600-1e5a-11e9-899f-f1e2d056714d.png">

**11. Click "HTTP Trigger"**

**12. Name it something, or keep it the default.** 

**13. change the Authorization Level to "Anonymous".**

**14.  I changed my code to display some JSON:**

```sh
#r "Newtonsoft.Json"
using System.Net;
using Newtonsoft.Json;
using System.Text;

public static async Task<HttpResponseMessage> Run(HttpRequestMessage req, TraceWriter log)
{
    var myObj = new { type = "book", title = "Cinderella"};
    var jsonToReturn = JsonConvert.SerializeObject(myObj);

    return new HttpResponseMessage(HttpStatusCode.OK) {
        Content = new StringContent(jsonToReturn, Encoding.UTF8, "application/json")
    };
}
```

**15. Hit save.**

**16. Click  "</> get function URL", copy it, paste in browser to see the code.**

<img width="500" alt="step16" src="https://user-images.githubusercontent.com/25112069/51572380-20efff00-1e5a-11e9-9187-b7c83ab3b139.png">

# NOTE: You are finished making the functions, now for the Auth Settings**

**17. Click "Integrate"**

<img width="500" alt="step17" src="https://user-images.githubusercontent.com/25112069/51572383-23525900-1e5a-11e9-916b-b370d5d28a3c.png">


**18. under the "Allowed HTTP Methods" click, "selected methods"**

**19. route template, "/books/"**

**20. uncheck POST**

**21. Click save.**

**22. Click "+ New Input"**

<img width="500" alt="step22" src="https://user-images.githubusercontent.com/25112069/51572386-24838600-1e5a-11e9-8fbb-8ff62183f9ec.png">

**23. Click "Auth Token"**

**24. Install Auth Token Input, if not already installed.**

<img width="500" alt="step24" src="https://user-images.githubusercontent.com/25112069/51572390-28170d00-1e5a-11e9-886f-afa5e3f7be19.png">

**25. Input the link to our resource, "https://<YourFunctionNameGoesHere>.azurewebsites.net/api/<RouteTemplate>"**

**26. Click "Manage App Service / Authorization"**

<img width="500" alt="step26" src="https://user-images.githubusercontent.com/25112069/51572393-29e0d080-1e5a-11e9-9d48-2fbf8112d599.png">

**27. Turn it "On"**

**28. Action to take when request is not authenticated, switch to "Log in with Microsoft Account"**

**29. Then click on Microsoft to configure it.**

**30. Click on the banner to learn more.**

<img width="500" alt="step30" src="https://user-images.githubusercontent.com/25112069/51572397-2baa9400-1e5a-11e9-8144-2d3d546f128d.png">

**31.** 
* Skip step 1.
* Navigate to My Applications and sign in.
* Under Converged Applications, click "Add an App"

<img width="500" alt="step31_03" src="https://user-images.githubusercontent.com/25112069/51572400-2d745780-1e5a-11e9-95f9-2c50a309ee61.png">

* Type any name
* Click create.
* under platforms, click Add Platform

<img width="500" alt="step31_06" src="https://user-images.githubusercontent.com/25112069/51572402-2ea58480-1e5a-11e9-8024-176a23b24f4f.png">

* Click web.
* For Microsoft, use 'https://<YourFunctionNameGoesHere>.azurewebsites.net/.auth/login/microsoftaccount/callback'
* Hit "save" at the bottom
* Copy the Application ID

<img width="500" alt="step31_10" src="https://user-images.githubusercontent.com/25112069/51572408-2fd6b180-1e5a-11e9-9dd8-52017506052c.png">

* Then paste it in the client ID on Azure.

<img width="500" alt="step31_11" src="https://user-images.githubusercontent.com/25112069/51572409-3107de80-1e5a-11e9-8c7c-bced9460c461.png">

* Then Click "Generate new password", copy it, and paste it under the client ID on Azure.**

<img width="500" alt="step32_12" src="https://user-images.githubusercontent.com/25112069/51572413-349b6580-1e5a-11e9-870d-5ef7537dabfe.png">

**32. On Azure, click the box, "wl.signin" then "Ok"**

**33. Then click Save.**

<img width="500" alt="step33" src="https://user-images.githubusercontent.com/25112069/51572414-35cc9280-1e5a-11e9-97e8-72d2d0e5839f.png">

**34. Navigate back to step 16 and paste it in the browser window.**
**35. sign in to your Microsoft account, and it will redirect you back to see the URL.**



# EXAMPLE: https://testapi01-22-19.azurewebsites.net/api/books/
