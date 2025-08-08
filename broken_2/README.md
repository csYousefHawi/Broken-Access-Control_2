## Vulnerability Report: Broken Access Control 
(Authentication Bypass via Information Disclosure)


-Lab Information Vulnerability Name: Broken Access Control – Authentication Bypass via Information Disclosure 
-Platform: PortSwigger Web Security Academy 
-Objective: Gain access to the admin control panel without proper authorization.


## Vulnerability Description
 Broken Access Control occurs when a user can access protected pages or functionalities without having the required permissions. In this lab, the goal was to bypass authentication and access the admin panel while logged in as a regular user.

 ## Exploitation Steps 
 
 Tried accessing:
 ```bash
 /admin
 ```
-but received an access denied message due to insufficient privileges.
[result](SS/ss1.png)

## We will use the proxy tool with the Trace feature (to monitor sent requests and change the database more widely) : 

-Observed that by forwarding the request and modifying it,
 we could load a file associated with the admin user.
 [result](SS/ss2.png)

 -- It will download a file named admin. This will show me my request when the changes that occurred are added to it when it reaches the site or server.
 - There will be an addition that we did not make and it is different from what was introduced with us the first time, which is, X-Custom-IP-Authorization : 
 [result](SS/ss3.png)

 -So we expect the security team to use the host's local IP address (127.0.0.1). They can do that. So we'll copy it and add it to my request when trying to access the administration page with the first send.
 [result](SS/ss4.png)

 ## when we knew the admin's address or the address he uses, we were able to access the admin's page.

 