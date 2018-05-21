> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  Not only will it burn your eyebrows off if it goes wrong, the stain will be difficult - if not impossible - to remove, and you might lose your fingerprints (or, indeed, your fingers)..._

## Background

This document provides a brief explanation of the key components of Snarl, gives a summary of the history of the Snarl API, and introduces the concept behind the next iteration of the API.

### Overview

Interaction with Snarl comprises of three key components:

* Client applications
* Transports
* The Snarl API

[gfx here]

### Transports

Client applications generate notifications by sending requests to Snarl.  While it looks like these requests are handled directly by Snarl, they are actually handled by individual _transports_, little modules of code that run within Snarl itself.

Transports provide the glue between external applications and the Snarl API.  At the moment transports are built directly into the Snarl core but, in time, developers will be able to create their own transports which will be loaded into Snarl when it starts up.  A transport provides two key elements:

* Something tangible that external applications can send requests to: this could be a listening network port, a window handle, receiving pipe, or something else);
* A mechanism for translating incoming requests into the Snarl API.

### The API

Transports take incoming requests and send them to the Snarl API which takes care of the actual work, whether it is displaying a notification, handling an application's registration, or any of the other features Snarl supports.

Currently Snarl uses what is known as the "Hydride" or "V42" API (the latter is because Hydride was introduced in Snarl V42, or R2.4 as it is better known).  The Hydride API accepts requests in a format very similar to a traditional HTTP `GET` request:

```
notify?title=A Notification&text=Hello, world!
```

The Hydride API has served Snarl well since it was introduced, and continues to do so.  However, some limitations have arisen over time which are proving difficult to overcome:

* **Character escaping:** also the bane of the URL world, certain characters are used to separate individual components from each other within the request (specifically `&` and `=`).  If applications want to include these characters in the request content, they must be somehow encoded or escaped;

* **Limited type handling:** Hydride requests have no way of identifying the type of a particular variable, assuming everything is effectively a `string` type;

* **No object handling:** Similar to the above, Hydride requests cannot include nested objects, hence including elements which require several components (for example, events and actions) make the request overly complicated;

* **Indeterminate `null` handling:** Hydride requests can omit certain elements to indicate these should be ignored, however the interpretation of this by Snarl can be indeterminate at times;

* **Poor adherence to standards:** Hydride implements a format similar to a URI query, however it stretches this terminology by requiring both content and metadata to be included in the query.  Modern RESTful applications would include content in the request body with the URI query left for modifiers or filters.

The above does not mean that Hydride is obsolete; however it does mean that a shift-change is required in order to counter these challenges.

## The Approach

The proposed approach is to deliver a new iteration of the Snarl API.  The new API will address the above issues, and it will adhere more closely to industry standards, making it easier for new developers to access.  The new API will be code-named **Oxide**, and will adhere to the following key principles:

* Seamless compatibility with earlier versions of the Snarl API
* Provide the ability to retrieve information from Snarl not currently accessible by the existing API
* Adopt a RESTful approach
* Support authorisation
* Support secure transmission through the use of industry-standard encryption
* Define standard request and response objects
* Include helper text in error messages wherever possible
* Use an industry-standard format within request and response body content

## Key Components

### Requests

An Oxide request request will comprise of two key components:

* Request-specific content, for example the title and body text of a notification
* Metadata associated with the request, for example the PID of the sending process, or the IP address of the sending client

In all cases the data will be encoded as UTF-8 JSON.

#### Example Request

```json
{
  "meta": {
    "Transport": "Win32",
    "TransportVersion": 6
  },
  "content": {
    "title": "A Notification",
    "text": "Hello, world!"
  }
}
```

### Responses

Every request generates a response, and this will be the same basic response, irrespective of whether the request succeeded or failed.  The response will contain two objects:

* `meta`: indicates whether the request was successful or not, and may contain additional metadata such as the responding server name and response timestamp.  If the request was not successful, the meta object may also contain a human-readable explanation of why it failed;

* `data`: if the request was successful, information provided in response to the request will be in here.  If the request was not successful, this will be `null`.

#### Example Success Response

```json
{
  "meta": {
    "code": 201,
    "text": "Created"
  },
  "data": {
    "guid": "a7fdb4de-e462-4866-89ce-7b4d28929255"
  }
}
```

#### Example Failure Response

```json
{
 "meta": {
   "code": 404,
   "text": "NotFound",
   "reason": "Application 'foo.bar' isn't registered."
  },
  "data": null
}
```

## Metrics

### Identifying Resources

* When retrieving information, the resource's **Guid** must be used.  This is publicly available (for example, by retrieving the existing suite of registered applications);
* When creating, updating or deleting, the resource's **identifier** must be used.  This is not publicly available and is usually only known by the application itself.

### Authentication

* Retrieving information does not require authentication
* Modifying or deleting resources requires authentication


## Definitions


### Managing Resources

#### Creating New Resources

There are two different approaches here:

##### Option 1: Hierarchical
This option is the most structured, and the first that springs to mind when defining how resources might be managed, as it follows a traditional root/tree/branch approach with resources structured such that the root contains all application registrations, each application registration contains event classes, and each event class contains notifications.

While this initially appears to be a sensible approach, it quickly results in a complex request structure, with requests fanning out from a single point, as follows:

To register an application:

`POST` `/v2/registrations/` `{ ... }`

To add an event class to application 'foo':

`POST` `/v2/registrations/foo` `{ ... }`

To create a notification for application 'foo' and event 'bar':

`POST` `/v2/registrations/foo/events/bar` `{ ... }`

As can be seen, although registering an application is very simple, creating a notification (undoubtedly the more common action) requires a long URI which also loses the context of the request as each request appears to be creating something against `registrations` whereas it's actually creating a notification.

##### Option 2: Service-oriented (Preferred)

While less intuitive, a service-oriented approach lends itself better.  This approach defines a number of 'services' which form the root of the URI after the version identifier.  Currently proposed services are:

* Registrations
* Events
* Notifications

From here, a logical approach can still be taken, as follows:

|Service|`POST`|`GET`|`DELETE`|
|---|:---:|:---:|:---:|
|`Registrations`|Creates or updates an existing app registration|Retreives all registered applications, or information about a single application|Unregisters an application|
|`Events`|Creates or updates an existing event class|Gets information about all events, or just a single event, for a specific application|Removes an event class|
|`Notifications`|Creates a new notification|Retrieves information about a notification|Removes a notification from the screen|

#### Accessing Resources

There are several approaches here:

* In the URI path, for example: `POST` `/v2/registrations/foo`
* In the URI query, for example: `POST` `/v2/registrations?AppId=foo`
* In the request body, for example: `POST` `/v2/registrations` `{ "AppId": "foo" }`

The preferred approach is to use the URI path.  There are several benefits to this:

* Aligns to most RESTful API approaches
* Aligns to HTTP principles that the URI path defines the resource being accessed
* Intuitive, as the same URI can be used with different methods (e.g. `POST` `/v2/registrations/foo`, `GET` `/v2/registrations/foo`, and `DELETE` `/v2/registrations/foo`

Additionally, even though sensitive information (e.g. the application identifier) is passed in the URI, this is still encrypted if HTTPS is used.

#### Identifying Resources

Resources within Snarl can be accessed in two ways: using identifiers specified by the application itself, or by using the guids that Snarl assigns.

It is important to note that, while identifiers are stored in clear text by Snarl, they are not normally visible to the end user thereby providing a slight level of obfuscation.  The approach therefore is for requests that retrieve information (typically those using `GET`) to use the resource's guid as the identifier, and requests that create, update or delete resources to use the resource's identifier.  Additionally, requests which create, update or delete resources must include the registration password if one was used originally.

