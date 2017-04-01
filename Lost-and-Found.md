
### `DELETE` `/apps/{app-id}`
Unregisters a previously registered application.


#### Response
If the application was unregistered successfully, you’ll get a [`success`](SNP-HTTP-Developer-Guide#success) response with ??? included.  If the application wasn’t unregistered successfully, you’ll get a (`failed`) response with suitable error information.

Possible reasons for failure include:
* The application isn't registered
* The application was registered with a different password
* No access token was provided
* The application was registered using a different access token, or a different transport
