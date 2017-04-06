> ![Warning](http://fullphat.net/docs/icons/warning.png) _This is provisional documentation.  Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  The documentation is provided for open access to encourage interest in forthcoming features and to solicit feedback and suggestions. It is therefore provided "as is" and is subject to ongoing change and revision._

1. [Overview](#overview)
1. [Objects](#objects)
1. [Endpoints](#endpoints)

# Overview

### Base URI
The base URI for SNP/HTTP V2 is `/v2`.  So, if Snarl is running on host `ninja`, and it's listening for SNP/HTTP on port 4444, an example call would be:

`http://ninja:4444/v2/authorise`

### Content
`POST` requests require a request body that is formatted as JSON.  All responses (except when calling the root endpoint) are formatted as JSON.

### Arguments
With the exception of `/authorise`, every request must include an `access_token` as an argument within the URL query.  For example:

`GET` `http://ninja:4444/v2/notifications?access_token=00000001`

### Headers
All `POST` requests must set `Content-Type` to `application/json`.  Other than that, no specific headers are required.

### Methods

* `GET` requests are used to return information

* `POST` requests create new things like application registrations, events and notifications

* `DELETE` requests unregister applications, remove events and hide notifications

### Responses
All responses follow a similar pattern to that of (SNP/HTTP v1) responses.  Two objects can be returned: either `success` or `failed`.

# Objects
Typically all responses will either contain a `success` object or a `failed` object. In the case of a `success` object being returned, this may contain other standard objects; in the case of a `failed` object being returned, this will contain details of exactly what went wrong.

|Object|Description|
|------|-----------|
|[`application`](#application)|Describes a particular application registration|
|[`applications`](#applications)|Contains an array of [`application`](#application) objects
|[`event`](#event)|Describes a single event class|
|[`events`](#events)|Contains an array of [`event`](#event) objects
|[`failed`](#failed)|General failure response|
|[`notification`](#notification)|Describes a particular notification|
|[`notifications`](#notifications)|Contains a list of [`notification`](#notification) objects
|[`success`](#success)|General success response|


## `application`
Used when calling `POST` `/apps` to register an application.

|Parameter|Type|Description|
|---------|----|-----------|
|`app-id`|String|The application identifier|
|`title`|String|The name of the application as displayed to the end user|
|`icon`|String|The icon to use, which can be any (standard icon type)|

## `applications`
An array of [`application`](#application) objects.  This is returned by `GET` `/apps`.

|Parameter|Type|Description|
|---------|----|-----------|
|`applications`|Array|Array of [`application`](#application) objects|

## `event`
An `event` object describes a single event class.  These are typically used when calling `POST` `/events` to add one or more events to an application registration.

|Parameter|Type|Description|
|---------|----|-----------|
|`action`|String|The "When..." action description to display when this event class is used in a rule|
|`app-id`|String|The application identifier this event class relates to|
|`defaults`|Object|A `defaults` object containing notification defaults to use when applicable|
|`event-id`|String|The internal identifier of the event class|
|`name`|String|The name of the event class as presented to the end user|

## `events`
An `events` object describes one or more event classes.  This object is passed to `POST` `/events` when adding events to an application registration.

|Parameter|Type|Description|
|---------|----|-----------|
|`events`|Array|Array of [`event`](#event) Objects|

## `failed`
A failed request returns a single `failed` object containing the following parameters:

|Item|Type|Description|
|----|----|-----------|
|`error_number`|Int|the error code as an integer|
|`error_text`|String|the error as human-readable text|
|`hint`|String|further explanation of what went wrong|

### Example

    {
      "failed": {
        "error_number": 109,
        "error_text": "ArgMissing",
        "reason": "All calls to the v2 API (except /authorise) require an access token"
      }
    }






## `notification`
A `notification` object describes an individual notification.

### Parameters

|Name|Type|Description|
|----|----|-----------|
|`app_id`|String|The unique identifier of the application that generated the notification|
|`created`|String|Date and time when the notification was created in RFC1123 format|
|`data-*`|String|Any `data-` values that were supplied when the notification was created|
|`duration`|Integer|Number of seconds the notification was displayed for (or will be displayed for)|
|`event_id`|String|The event class used to display the notification, can be `""` if no event class was specified|
|`icon`|String|The path to the icon used, if one was specified|
|`id`|String|The notification's unique identifier|
|`is_visible`|Boolean|True if the notification is still visible on screen, False otherwise|
|`last_seen`|String|Date and time the notification was last displayed in RFC1123 format - this can be `""` if the notification hasn't been displayed yet|
|`priority`|Integer|A number between -63 and +63 where -63 is the lowest priority and 63 the highest - currently only priorities between -2 to +2 inclusive should be used, other values are reserved for future use|
|`scheduled`|String|Date and time the notification is/was scheduled for display in RFC1123 format|
|`text`|String|The notification text|
|`title`|String|The notification title|

### Example

    "notification": {
      "id": "b31a5434-1ee5-4864-9e0c-749781f5c435",
      "is_visible": false,
      "created": "Thu, 30 Mar 2017 19:40:58 GMT",
      "scheduled": "Thu, 30 Mar 2017 19:40:58 GMT",
      "last_seen": "Thu, 30 Mar 2017 19:40:58 GMT",
      "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
      "event_id": "",
      "title": "Hello, world!",
      "text": "",
      "icon": "grampf.png",
      "duration": 10,
      "priority": 0
    }

## `Notifications`
A `Notifications` object contains an array of `Notification` objects.

### Example

    "notifications": [
      {
        "id": "b31a5434-1ee5-4864-9e0c-749781f5c435",
        "is_visible": false,
        "created": "Thu, 30 Mar 2017 19:40:58 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:40:58 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:40:58 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "grampf.png",
        "duration": 10,
        "priority": 0
      },
      {
        "id": "83f9d359-9f1a-4a78-b32d-73e3b0cf3e65",
        "is_visible": true,
        "created": "Thu, 30 Mar 2017 19:41:00 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:41:00 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:41:00 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "rampf.png",
        "duration": 10,
        "priority": 0
      },
      {
        "id": "017412cd-989d-4540-ba4b-29f0108db54c",
        "is_visible": true,
        "created": "Thu, 30 Mar 2017 19:41:01 GMT",
        "scheduled": "Thu, 30 Mar 2017 19:41:01 GMT",
        "last_seen": "Thu, 30 Mar 2017 19:41:01 GMT",
        "app_id": "c77cf0c7-3a18-4e11-81e7-969a957589d4",
        "event_id": "",
        "title": "Hello, world!",
        "text": "",
        "icon": "grampf.png",
        "duration": 10,
        "priority": 0
      }
    ]


## `Success`
A successful request returns a single `success` object.  This object will contain content relevant to the function that was called.  Note that the object will _always_ be present, but may be empty.

### Example

Success with `id` integer 528:

    {
      "success": {
        "id": 528
      }
    }

Success, but nothing to return:

    {
      "success": {}
    }


# Endpoints
The following endpoints are currently defined:

| Endpoint|Description|
| ------------- |-------------|
| [`/apps`](#apps)|Manages application registrations|
| [`/authorise`](#authorise)|Generates an `access_token` that allows access to the rest of the API|
| [`/events`](#events-1)| Manages application event creations and deletions|
| [`/notifications`](#notifications)|Manages notifications|
| [`/info`](#info)|Returns information about the running instance of Snarl|

## `/apps`
This endpoint manages application registrations.  Your application can register multiple applications with Snarl, however typically it would only ever register one.

|Method|Function|Description|
|------|--------|-----------|
|`POST`|[`/apps`](#post-apps)|Registers an application|
|`DELETE`|[`/apps/{app-id}`](#delete-apps)|Unregisters an application|
|`GET`|[`/apps`](#get-apps)|Returns an [`applications`](#applications) object that lists all apps registered with the supplied `access_token`|
|`GET`|[`/apps/{app-id}`](#notifications)|Returns an [`application`](#application) which contains information about the specified application|


### `POST` `/apps`
Registers an application with Snarl.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The (application identifier) to use.|
|`title`|The application’s name as displayed to the end user.|

#### Optional Arguments

|Name|Description|
|----|-----------|
|`hint`|Free-form hint text that describes the application to the end user.|
|`icon`|The icon to use, this can be any of the standard (Snarl API icon types).|

#### Response
If the application was registered successfully, you’ll get a [`success`](#success) response with the application’s identifier included.  If the application wasn’t registered successfully, you’ll get a [`failed`](#failed) response with suitable error information.

Possible reasons for failure include:
* An application with the same identifier is already registered with a different `access_token`
* Either of the `title` or `app-id` parameters were missing or invalid
* No access token was provided

#### Example

`curl http://ninja:4444/v2/apps?access_token=00000001 -d "{ 'app-id': 'myapp',  'title': 'My App' }"`

    {
      "success": {
        "app-id": "myapp"
      }
    }


### `DELETE` `/apps/{app-id}`
Unregisters an application.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier for the registration to delete.|

#### Optional Arguments
None.

#### Response
If the application was unregistered successfully, you’ll get a [`success`](#success) response with the application’s identifier included.  If the application wasn’t unregistered successfully, you’ll get a [`failed`](#failed) response with suitable error information.

Possible reasons for failure include:
* The application isn't registered
* The application was registered with a different `access_token`
* The `app-id` parameter was missing or invalid
* No access token was provided

#### Example

`curl -X DELETE http://ninja:4444/v2/apps/myapp?access_token=00000001`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `GET` `/apps`
Retrieves a list of all applications registered using the provided `access_token`.

#### Arguments
None.

#### Response
If successful, you'll get a `Success` object that contains an `Applications` object which lists all the registrations you've made.  If you've not made any registrations, you'll still get the `Applications` object, only it will be empty.

If the request fails, you’ll get a (`failed`) response with suitable error information.  Possible reasons for failure include:

* No access token was provided
* An invalid access token was provided





### `GET` `/apps/{app-id}`
Returns information about a previously registered application

#### Example
`curl http://ninja:4444/v2/apps/myapp?access_token=00000001`

#### Response
If the application is registered, you’ll get a [`success`](#success) response that contains an [`application`](#application) object which describes the application.  If the application wasn’t registered successfully, you’ll get a (`failed`) response with suitable error information.  Possible reasons for failure include:
* The application isn't registered
* No access token was provided
* The application was registered using a different access token, or a different transport



## `/authorise`
This endpoint manages authenticating clients.  At this time it only exposes a single function, the endpoint itself.

### `GET` `/authorise`
Generates an `access_token` so the calling application can access the rest of the API.

#### Response
If authentication was successful, you’ll get a [`success` object](#success) returned with the `access_token` included.

#### Example

    {
      "success": {
        "access_token": "3fd94a8e-3add-48ec-ac29-649c9a2576a4"
      }
    }



## `/events`
Manages notification event classes.  The following functions are defined:

|Method|Function|Description|
|------|--------|-----------|
|`POST`|[`/events`](#post-events)|Adds one or more events to an application|
|`DELETE`|[`/events/{app-id}/{event-id}`](#delete-events)|Removes a specific event class from an application|
|`DELETE`|[`/events/{app-id}`](#delete-events)|Removes all events from the specified application|
|`GET`|[`/events/{app-id}`](#get-events)|Returns an [`events`](#events) object which contains details of the event classes assigned to the specified application|


### `POST` `/events`
Adds one or more events.  If a particular event exists, it will be updated with any new information provided.

#### Required Arguments

|Name|Description|
|----|-----------|
|`events`|A completed [`events`](#events) object containing the event classes to add or update.|

#### Optional Arguments
None.

#### Response
An empty [`success`](#success) object if all the event classes were added successfully.  If an error occurs, a [`failed`](#failed) object will be returned.  Note that any classes that were added will remain, but processing of further events will stop.

Possible reasons for failure include:
* The application isn't registered
* The `access_token` provided isn't valid
* An `event` object is invalid

#### Example

`x`

    {
      "success": {}
    }


### `GET` `/events/{app-id}`
Returns the events associated with registration `{app-id}`.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier to retrieve information on.|

#### Optional Arguments
None.

#### Response
If the information was retrieved a [`success`](#success) object with an [`application`](#application) object included.  If an error occurs, a [`failed`](#failed) object will be returned.

Possible reasons for failure include:
* The specified application wasn't registered using the provided `access_token`.

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `DELETE` `/events/{app-id}/{event-id}`
Removes the event with `{event-id}` from registration `{app-id}`.

#### Required Arguments

|Name|Description|
|----|-----------|
|`app-id`|The application identifier to retrieve information on.|
|`event-id`|The event identifier to retrieve information on.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }



## `/notifications`
Manages notifications.

### `POST` `/notifications`
Creates a new notification.

#### Arguments

|Name|Required|Description|
|--------------|--------|-----------|
|`app-id`|Required|The application id of a previously registered application|
|`callback-dismissed`|Optional|A (managed callback) to process if the user dismisses the notification|
|`callback-expired`|Optional|A (managed callback) to process if the notification expires without any user interaction|
|`callback-invoked`|Optional|A (managed callback) to process if the user invokes the notification|
|`duration`|Optional|The number of seconds the notification should be displayed on-screen for|
|`event`|Optional|The event identifier to use or "" to use the default event.  Using the default event is not recommended - see the (developer guidelines) for more details|
|`icon`|Optional*|The notification icon - this can be any (standard Snarl icon)|
|`password`|Optional|Password used during application registration, if one was provided|
|`priority`|Optional|The notification priority - can be one of `urgent`, `high`, `normal`, `low` or `ad hoc`|
|`scheduled`|Optional|The date and time when this notification should be displayed|
|`sound`|Optional|The sound to play|
|`text`|Optional*|The notification body text|
|`title`|Optional*|The notification title|

#### Notes
* One of `title`, `text` or `icon` must be provided.
* If the application was registered using a password, the same password must be included.  Use of passwords is highly recommended, see the (security) section for more information.

#### Example
    {
        "title":"Hello, world!",
        "text":"Just a test...",
        "icon":"!misc-chair",
        "data-misc":"hello word",
        "data-number":"42",
        "callback-invoked":"http-post:http://localhost:8080/callback"
    }

### `GET` `/notifications/{guid}`
Returns information about a previously created notification

#### Required Arguments

|Name|Description|
|----|-----------|
|`a`|A.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


### `DELETE` `/notifications/{guid}`
Removes a notification from the screen

#### Required Arguments

|Name|Description|
|----|-----------|
|`a`|A.|

#### Optional Arguments
None.

#### Response
N.

Possible reasons for failure include:
* N

#### Example

`x`

    {
      "success": {
        "app-id": "my app"
      }
    }


## `/info`
This endpoint provides information about Snarl itself.

### `GET` `/info/version`
Returns Snarl version information.

#### Required Arguments
None.

#### Optional Arguments
None.

#### Response
So long as Snarl is running, the following will be returned:

|Name|Type|Description|
|----|----|-----------|
|`api_version`|Integer|The (API version) of Snarl|
|`beta_release`|String|Details of the beta release of Snarl, or `""` if a general release version is running|
|`release_number`|String|The release of Snarl as a string|
|`snp_http_version`|String|The maximum version of SNP/HTTP supported by the running instance of Snarl|

#### Example
`curl http://host:4444/v2/info/version?access_token=00000001`

    {
      "success": {
        "release_number": "5.0",
        "beta_release": "Beta 2",
        "api_version": 47,
        "snp_http_version": "2.1"
      }
    }