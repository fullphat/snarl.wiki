> This page covers SNP/HTTP v2, a completely revised version of SNP/HTTP that follows a RESTful approach and uses a more structured request and response format.  For earlier versions of SNP/HTTP see (here).

Compared to previous versions of SNP/HTTP, v2:

* Adopts a RESTful approach
* Requires (very simple) authorisation
* Defines a small number of endpoints
* Uses JSON as the mechanism of choice for passing data back and forth
* Requires that `POST` methods use `application/json` as the content type

> At this time, version 2 is only a proposed specification.  We welcome contributions and suggestions to the specification but we strongly advise against attempting to implement it in anything other than a test application.  SNP/HTTP v2 will feature in Snarl 5.0 Beta 2.

# Getting Started
Most applications will use an existing wrapper library in the language of your choice, but it's important to familiarise yourself with the underlying API HTTP methods first.

There's no easier way to get started than by using Curl, so let's dive straight in and get Snarl to display a notification:

`>curl http://localhost:8080/v2/authorise`

    {
      "success": {
        "access_token": "3fd94a8e-3add-48ec-ac29-649c9a2576a4"
      }
    }


`>curl http://localhost:8080/v2/notifications?access_token=3fd94a8e-3add-48ec-ac29-649c9a2576a4 -d "{ 'title': 'Hello, world!' }"`

    {
      "success": {
        "id": "d2c23535-c52b-419b-a31f-95dd57ba1fe1"
      }
    }

There's a lot going on here, so let's step through it...

First off, we're using Curl to talk to Snarl.  Curl comes installed on OS X and most mainstream Linux distributions.  If you're running Windows, you can [download it from here](https://curl.haxx.se/download.html).  You can download the non-https version as SNP/HTTP does not support SSL/TLS connections.

We're talking to Snarl running on `localhost` and on port 8080.  See (here) for how to configure SNP/HTTP to listen on a particular port.

Now the housekeeping is done, the first step is to authorise ourselves.  We do this with:

`>curl http://localhost:8080/v2/authorise`

And Snarl responds with:

    {
      "success": {
        "access_token": "3fd94a8e-3add-48ec-ac29-649c9a2576a4"
      }
    }

This returns our all-important access token, which we need to use to talk to the other SNP/HTTP endpoints.  We can now generate a notification:

`>curl http://localhost:8080/v2/notifications?access_token=3fd94a8e-3add-48ec-ac29-649c9a2576a4 -d "{ 'title': 'Hello, world!' }"`

You can see we've used the access token in the URL, and we've made a HTTP `POST` request (using the `-d` switch) with the following JSON:

    {
      'title': 'Hello, world!'
    }

Snarl responds with:

    {
      "success": {
        "id": "d2c23535-c52b-419b-a31f-95dd57ba1fe1"
      }
    }

And the following appears on screen:

![Motz Bazix](http://fullphat.net/docs/snphttp/hello_world_basic.png)

This generates probably one of the most simplest notifications you can create, but it shows just how easy it is to talk to Snarl.  Let's really crank things up a notch and change the icon:

`>curl http://localhost:8080/v2/notifications?access_token=3fd94a8e-3add-48ec-ac29-649c9a2576a4 -d "{ 'title': 'Hello, world!', 'icon': '!misc-hammer' }"`

Gives us this back from Snarl:

    {
      "success": {
        "id": "2d381ea2-7002-48f5-8d0f-d25543b97a2d"
      }
    }

And this on screen:

![L33t iconz](http://fullphat.net/docs/snphttp/hello_world_with_icon.png)

Again, note the access token is the same one we used previously, but note that Snarl returns a different `id` this time.  This is the notification's unique identifier and, as we just created a new notification, we've got a new identifier.





# Request Structure
`GET` requests are used to return information.  With the exception of an access token, they do not require specific headers or arguments to be supplied.

`POST` requests create new things like application registrations, events and notifications.  They must have the `Content-Type` header set to `application/json`, and provide JSON formatted content within the request body.  `POST` requests also require the access token to be included as an argument in the URL.

`DELETE` requests unregister applications, remove events and hide notifications.

# Response Structure
The response is always returned in JSON format and follows a similar pattern to that of (SNP/HTTP v1) responses.  Two objects can be returned: either `success` or `failed`, depending on whether the function you called, well - you get the idea...

## Success
A successful request returns a single `success` object containing one or more parameters relevant to the command that was issued:

### Example

    {
      "success": {
        "id": 528
      }
    }

## Failure
A failed request returns a single `failed` object containing the following parameters:

|Item|Description|
|---------|---------|
|`error_number`|the error code as an integer|
|`error_text`|the error as human-readable text|
|`hint`|further explanation of what went wrong|

### Example

    {
      "failed": {
        "error_number": 109,
        "error_text": "ArgMissing",
        "reason": "All calls to the v2 API (except /authorise) require an access token"
      }
    }

## Authorisation
All calls to SNP/HTTP v2 must use a valid access token.  You can obtain an access token by calling:

`GET` `/v2/authorise`

### Example

`curl http://host:4444/v2/authorise`

You do not need to supply any further information.  Assuming Snarl is running, you should receive the following response:

    {
      "success": {
        "access_token": "s0m3-4cce55-t0k3n-h3r3"
      }
    }

Once you have this, you should include it in all future calls to the API.  You include the access token as follows:

`/v2/endpoint?access_token=s0m3-4cce55-t0k3n-h3r3`

This applies whether the function you’re calling requires a `GET` or `POST` request.

So, why the need for an access token?  Well, in v2, admittedly it's an extra step for little immediate benefit.  Forthcoming iterations of the API may require further information to obtain an access token, or Snarl may be configured to only accept access token requests from certain sources.  For now, it's good to get used to the idea of using access tokens.

# Registering an application


# Creating an event


# Displaying a notification


# Tidying up




