# Base URI

The base URI for SNP/HTTP V2 is `/v2` so, for Snarl running on port 4444 on 'myhost', an example URL would be:

`http://mysever:4444/v2/authorise`

# Endpoints

| Endpoint|Description|
| ------------- |-------------|
| `/apps`      | Manages application registrations | 
| `/events`      | Manages application event creations and deletions      |
| `/notifications`  | Manages notifications      |
| `/info`  | Returns information about the running instance of Snarl      |

## `/apps`

This endpoint manages application registrations.  Your application can register multiple applications with Snarl, however typically it would only ever register one.

Register an Application

POST /apps
Registers an application.  The request should include the following:

 

Arguments

“icon”: [Optional] The icon to use.

“password”: [Optional] The password to use if the registration should be password-protected.

“signature”: [Required] The application’s signature to use.

“title”: [Required] The application’s name as displayed to the end user.

 

Response

If the application was registered successfully, you’ll get a “success” response with the application’s identifier included.  If the application wasn’t registered successfully, you’ll get a “failed” response with suitable error information.

 

Return Information about an Application

GET /apps/guid
Returns information about a previously registered application

 

Unregister an Application

DELETE /apps/guid
Unregisters an application

 

## `/events`

`POST /events`
Adds an event

`DELETE /events/guid`
Removes an event

## `/notifications`

`POST /notifications`
Creates a new notification.

Arguments

“app-id”:

“event”:

“password”:

“title”:

“text”:

“icon”:

“callback-invoked”:

“callback-expired”:

“duration”:

“priority”:

“callback”:

“sound”:

 

 

**Example**

    {
        "title":"Hello, world!",
        "text":"Just a test...",
        "icon":"!misc-chair",
        "data-misc":"hello word",
        "data-number":"42",
        "callback":"http-post:http://localhost:8080/callback"
    }

`GET /notifications/guid`

Returns information about a previously created notification

`DELETE /notifications/guid`

Removes a notification from the screen

## `/info`

`GET /info/version`

Returns Snarl version information:

```{
  "version": {
    "release_number": "5.0",
    "beta_release": "Beta 2",
    "api_version": 47,
    "snp_http_version": "2.1"
  }
}```