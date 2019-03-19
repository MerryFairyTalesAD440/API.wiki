Designing the application gateway was challenging because of the lack of information on the documentation. There are multiple steps to configuring one and they all rely on the previous step.

For this application gateway, I will set it up starting with the backend pools, then HTTP Settings, Listeners, Rules for those listeners, and lastly probes.

The **_backend pool_** configuration is where the source is coming from. You can choose to use virtuals machines. qualified domains/IP address, or functions you have been granted access in App Services. The backend pool I targeted was the App Services and I chose "ad440-dev-functions" from the drop-down menu.

NOTE: There is an associated rule with this config and the HTTP Settings and Probes to be created with proper settings.

![backendPool](https://user-images.githubusercontent.com/25112069/54626235-fff8f400-4a2d-11e9-8ba4-4a727bf7cfd1.png)


***

So let us look into the **_HTTP Settings_** next.

The HTTP Settings are to set which ports you want the app gateway to access. Since I don't have the SSL certificate I decided to use port 80 using just HTTP, not HTTPS.  Here is where I can override the path from the backend.  So if I pull say, for example, google.com/images, I can change that path to google.com/videos. NOTE: I can only to an existing pathway that lives on the server. I also associated a Probe to ping the function. 

![HTTP Settings](https://user-images.githubusercontent.com/25112069/54626650-d4c2d480-4a2e-11e9-827a-aa8f76d4726a.png)

***

The **_listeners_** are there to listen for a port an IP. 

![listener](https://user-images.githubusercontent.com/25112069/54627414-a219db80-4a30-11e9-846b-dd9f6c581162.png)

***

The **_rule_** binds the listener, the back-end server pool and defines which back-end server pool the traffic should be directed to when it hits a particular listener. 

![Rule](https://user-images.githubusercontent.com/25112069/54627637-12c0f800-4a31-11e9-96dd-c21871cc4d79.png)

***

Now, we can look at the custom **_probe_** I created

This probe will ping the function at the path from the backend pool. If you want to path to be /v1/books to be called directly from the IP of the gateway, then in the path box, put it in there starting at the path. I kept it to be the default by using "/"

![probe](https://user-images.githubusercontent.com/25112069/54626877-587cc100-4a2f-11e9-8fb8-f12bc86f2792.png)




