> This page covers SNP/HTTP v2, a completely revised version of SNP/HTTP that follows a RESTful approach and uses a more structured request and response format.  For earlier versions of SNP/HTTP see (here).

Compared to previous versions of SNP/HTTP, v2:

* Adopts a RESTful approach
* Requires (very simple) authorisation
* Defines a small number of endpoints
* Uses JSON as the mechanism of choice for passing data back and forth
* Requires that `POST` methods use `application/json` as the content type

> At this time, version 2 is only a proposed specification.  We welcome contributions and suggestions to the specification but we strongly advise against attempting to implement it in anything other than a test application.  SNP/HTTP v2 will feature in Snarl 5.0 Beta 2.

## Getting Started

Most applications will use an existing wrapper library in the language of your choice, but it's important to familiarise yourself with the underlying API HTTP methods first.

There's no easier way to get started than by using cURL, although make sure (you have Snarl listening for SNP/HTTP first).

(CURL demo of /v2/ here)

## Request Structure

`GET` requests are used to return information.  With the exception of an access token, they do not require specific headers or arguments to be supplied.

`POST` requests typically create new items (application registrations, notifications, etc.)  They must have the `Content-Type` header set to `application/json`, and provide JSON formatted content within the request body.  `POST` requests also require the access token to be included as an argument in the URL.

`DELETE` requests remove items.


## Response Structure

The response is always returned in JSON format and follows a similar pattern to SNP/HTTP v1.  Two objects can be returned: either success or failed, depending on what happened:

### Success

A successful request returns a single `success` object containing one or more parameters relevant to the command that was issued:

**Example**

    {
      "success": {
        "id": 528
      }
    }

### Failure

A failed request returns a single `failed` object containing the following parameters:

|Item|Description|
|---------|---------|
|`error_number`|the error code as an integer|
|`error_text`|the error as human-readable text|
|`hint`|further explanation of what went wrong|

**Example**

    {
      "failed": {
        "error_number": 109,
        "error_text": "ArgMissing",
        "reason": "All calls to the v2 API (except /authorise) require an access token"
      }
    }

## Authorisation

All calls to SNP/HTTP v2 must use a valid access token.  You can obtain an access token by calling:

`GET /v2/authorise`

You do not need to supply any further information.  Assuming everything is running ok, you should receive the following response:

    {
      "success": {
        "access_token": "s0m3-4cce55-t0k3n-h3r3"
      }
    }

Once you have this, you should include it in all future calls to the API.  You include the access token as follows:

`/v2/endpoint?access_token=s0m3-4cce55-t0k3n-h3r3`

This applies whether the function you’re calling requires a `GET` or `POST` request.


