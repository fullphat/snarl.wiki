1. [Introduction](#introduction)
1. [Overview](#overview)
1. [Message Structure](#message-structure)  
   i. [Requests](#request-structure)  
   ii. [Responses](#response-structure)
1. [Requests](#requests)  
   i. [`FORWARD`](#forward)  
   ii. [`NOTIFY`](#notify)  
   iii. [`REGISTER`](#register)  
   iv. [`SUBSCRIBE`](#subscribe)  
   v. [`UNSUBSCRIBE`](#unsubscribe)
1. [Responses](#responses)  
   i. [`CALLBACK`](#callback)  
   ii. [`GOODBYE`](#goodbye)  
   iii. [`FAILED`](#failed)  
   iv. [`SUCCESS`](#success)
1. [Security](#security)  
   i. [Authentication](#authentication)  
   ii. [Encryption](#encryption)

# Introduction

SNP 3.1 adds a number of improvements to SNP 3.0 while maintaining several of the features the earlier version of the protocol introduced.  Among the changes introduced in SNP 3.1 are:

* **Standardised processing:** every SNP 3.1 request _must_ be accompanied by a resulting SNP 3.1 response.  Furthermore, spurious responses (e.g. forwarded notifications and callbacks) should be sent to a different port that has been created specifically to receive these out-of-cycle messages;

* **Structured messages:** SNP 3.1 defines a number of standard request messages which may be sent by a client;

* **Clearer message format:** SNP 3.1 requests and responses now follow the same template approach;

* **Granular security controls:** servers listening for incoming SNP 3.1 messages should provide the user with the ability to block forwarded notifications, and to require authorisation for such notifications;

* **Flexibility:** callbacks may be directed to a separate port created specifically for receiving out-of-cycle messages, or POSTed to a URL;

* **More descriptive errors:** in addition to returning the code and name of the error that occurred, SNP 3.1 also defines a further parameter that allows the server to return more context around why the error occurred.

# Overview
## Communication Cycle
A SNP 3.1 conversation is held between a _client_ and a _server_ with the client initiating the request, and the server responding to the request appropriately.  The process is as follows:

1. Client opens a connection to the server
1. Client issues a request
1. Server takes action and issues an appropriate response
1. Client either closes the connection or repeats step 2

The client and server may be on the same physical machine, or they may be on different machines.  If a client wishes to send a request and then close, it _must_ wait until it has received the response from the server, even if it does not plan to do anything with it.

> Callbacks _may_ be received on the port used by the client to issue the requests, however this is not recommended as it requires more complex logic within the client to distinguish between an expected response and an out-of-cycle callback message.  The recommendation is for the client application to create a separate listening socket and pass the port number of that socket when creating notifications.  This then allows the client to run a tight send/receive message loop.

## Other Metrics

|Metric|Description|
|---------------------------|-----------|
|Port|SNP 3.1 does not define a standard port.  The end user (or system administrator) is free create listeners on any port.|
|Text encoding|Content values should be encoded as UTF-8.|

# Message Structure
A SNP 3.1 request comprises of a _header_, zero or more lines of _content_, and a _terminator_.  Like SNP 3.0, a SNP 3.1 message spans multiple lines and can be a variable number of lines.  The terminator is always `END`.  Each line, including the terminator, must end with a **`CRLF`**.

SNP 3.1 defines two types of message: _Request_ and _Response_.  Both are very similar in format, however requests must include at least one line of content; responses may not include content.  Also, requests must be responded to; responses are not responded to.

## Request Structure

### Header
The header describes the nature of the request:

**`{id/version} {action} [{authentication} [{encryption}]]`**

|Item|Description|
|----|-----------|
|`id/version`|Indicates the version of the protocol to be used.  Always `SNP/3.1`.|
|`action`|Indicates the request type.  There are currently five types of request: `FORWARD`, `NOTIFY`, `REGISTER`, `SUBSCRIBE`, `UNSUBSCRIBE`.|
|`authentication`|The algorithm, key hash and salt used if authentication is required.|
|`encryption`|The encryption algorithm and initialisation value used to secure the message content if it's encrypted.|

### Content
Each line of content is formatted in a similar way to MIME and HTTP headers, as a key/value pair separated with a colon and a space character:

    title: Hello, world!
    text: This is some text...

### Example Request

    SNP/3.1 NOTIFY
    title: Testing...
    text: Hello, world!
    icon: stock:system-info
    END

## Response Structure

### Header
The response header is as follows:

**`{id/version} {response_type} [{authentication} [{encryption}]]`**

|Item|Description|
|----|-----------|
|`id/version`|Returns the highest version of the protocol supported.  Always `SNP/3.1`.|
|`response_type`|Indicates the response type.  There are currently four types of response: `CALLBACK`, `FAILED`, `GOODBYE` and `SUCCESS`.|
|`authentication`|The algorithm, key hash and salt used if authentication is required.|
|`encryption`|The encryption algorithm and initialisation value used to secure the message content if it's encrypted.|


# Requests

## `FORWARD`

### Required Entries

|Name|Description|
|----|-----------|
|`source`|The name of the application sending the forwarded notification|

### Optional Entries


### Notes

* Must not include `app-id:` or `event-id` parameters;
* The server will use the client's IP address to help identify the source of the forwarded message.

### Example

    SNP/3.1 FORWARD
    source: My App
    title: Daily Notice
    text: The fire alarm will be tested at 11am today
    icon: stock:system-info
    END


## `SUBSCRIBE`

### Required Entries

|Name|Description|
|----|-----------|
|`forward-to`|The URL to send subsequent forwarded notifications to.|
|`reply-port`|The port to send subsequent forwarded notifications to.|
|`uid`|A unique identifier for the subscription.|

### Optional Entries

|Name|Description|
|----|-----------|
|`filter`|One or more application identifiers separated by semicolons.|
|`filter-type`|Either `inclusive` or `exclusive`.|

### Notes

* The client can request all notifications, or only certain notifications, however the server ultimately decides which notifications it will forward;
* The server may require authentication - if so, the authentication details must be included in the request header in the normal way.  See the [Security](security) section for further information;
* Subscription servers _should_ handle both types of forwarding, however they are not obligated to do so.  When sending a `SUBSCRIBE` request, the client _must_ check the returned status to ensure the server accepted the request;
* The uid should be a string of alphanumeric characters (a [GUID](https://msdn.microsoft.com/en-us/library/system.guid(v=vs.110).aspx) is a good example);
* Supplying both `reply-port` and `forward-to` is invalid and will return an error;
* See [this guide](Subscribing-to-notifications) for more detail - and a worked example - on subscriptions.


A subscription is a request from a client to a server where the client asks to receive notifications from the server.  The notifications will be sent as forwarded messages, rather than traditional notifications.  

Subscriptions can take two forms: notifications can be forwarded to a URL as an HTTP `POST` request, or they can be sent as an SNP 3.1 `FORWARD` message to a port on the same computer as the client.

Subscriptions must include a unique identifier (uid) which is used when unsubscribing and should also be sent by the server when it needs to issue a `GOODBYE` response.  


### Examples

Straightforward request which asks for notifications to be sent to port 5000:

    SNP/3.1 SUBSCRIBE
    uid: my_lame_uid
    reply-port: 5000
    END

Same, but using authentication:

    SNP/3.1 SUBSCRIBE MD5:ABCDEF1234.9876543210
    uid: my_lame_uid
    reply-port: 5000
    END

Request which asks for notifications to be sent to `http://mysever:4444/bucket/`:

    SNP/3.1 SUBSCRIBE
    uid: my_lame_uid
    forward-to: http://mysever:4444/bucket/
    END

## `UNSUBSCRIBE`

### Required Entries

|Name|Description|
|----|-----------|
|uid|The unique identifier used in the initial subscription.|

### Optional Entries
None.

### Notes

* The request must be issued from the same IP address that was used for the initial subscription.  
* Once a client is unsubscribed, it may resubscribe using either the same or a different password.

### Example

    SNP/3.1 UNSUBSCRIBE
    uid: my_lame_uid
    END

## Handling Subscribers

A server may need to stop serving notifications (for example, it may need to restart after updating).  In this instance it _must_ notify any existing subscribers that it is stopping by issuing a `GOODBYE` response to each connected subscriber.  The `GOODBYE` response must be sent to the `reply-port` or `forward-to` URL and must include the `uid` included in the individual subscription.

### Example

    SNP/3.1 GOODBYE
    uid: my_lame_uid
    END

On receiving a `GOODBYE` response, a client should assume it will no longer receive any further forwarded notifications from the server.  The client may choose to resubscribe, however it should wait a small amount of time (no less than 30 seconds) before doing so.




# Responses

## `CALLBACK`
### Standard Content
If a `reply-port` or `forward-to` URL is specified in a `NOTIFY` request, resulting callbacks will be sent to the port or URL provided as a `callback` response.  The following will be included in the response:

### Optional Content
### Notes

* If a `uid` was supplied when the notification was created, the same `uid` will be returned in the callback
* Any `data-*` parameters supplied when the notification was created will also be returned in the callback
* The server may also include additional information in terms of `x-` headers

### Example
The following callback message indicates that a notification was closed by the end user.  The notification was created with a `uid` of `my_lame_uid` and included some additional `data-` parameters:

    SNP/3.1 CALLBACK
    uid: my_lame_uid
    data-guardian: Len
    data-wossname: cheese
    data-place: On The Bus
    END

## `FAILED`
A `FAILED` response indicates the request could not be processed by the server for some reason.

### Standard Content

|Name|Requirement|Description|
|----|-----------|-----------|
|`error-number`|Mandatory|The Snarl status code of the error as a positive integer|
|`error-name`|Mandatory|The Snarl status code as a string|
|`reason`|Mandatory|Further context or supporting information explaining the error.  Must be included, but may be blank|

### Optional Content
Servers may include additional information in the form of `x-` header entries.  Servers _must not_ return `data-` entries however. 

### Notes
None.

### Example

    SNP/3.1 FAILED
    error-number: 202
    error-name: NotRegistered
    reason:
    END



## `GOODBYE`

Sent by a subscription server when it is closing.  This can be used to notify subscribers that they should no longer expect to received forwarded notifications.  The subscriber is free to attempt to reconnect (as the server may be restarting), but should wait a short period of time (at least 30 seconds) before doing so.

### Standard Content


### Optional Content

### Notes

> TBC: Response should include the `UID` of the subscription.

### Example

    SNP/3.1 GOODBYE
    uid: some_uid
    END


## `SUCCESS`

### Standard Content
None.

### Optional Content
A success response may contain additional information, however this will be relevant to the request the response pertains to.

Servers may include additional information in the form of `x-` header entries.  Servers should not return `data-` entries however.

### Notes

### Examples

Example returning some data:

    SNP/3.1 SUCCESS
    data-example: some data here
    data-value: 23
    END

Example returning no extra data:

    SNP/3.1 SUCCESS
    END


# Security

## Authentication
To authenticate a message, the password must be translated into a _key hash_ using a supported _hash algorithm_ and and _salt_.  This is included in the header, as follows:

**`SNP/3.1 {action} {hash_algorithm}:{key_hash}.{salt}`**

See the [Developer Guide](Snarl-Developer-Guide#authentication) for details on supported `hash_algorithm` types and how to generate the `key_hash` and `salt`.

### Example

    SNP/3.1 FORWARD MD5:123456789ABCDEF.CA53559F21004566
    source: SecureBot
    text:Hello, world!
    END

## Encryption
Encrypting a message requires both authentication and a valid encryption algorithm and initialisation value.  The header therefore looks thus:

**`SNP/3.1 {action} {hash_algorithm}:{key_hash}.{salt} {encryption_algorithm}:{iv}`**

The encrypted message still has a header and terminating line, however the content is encrypted into a byte array which is then encoded as a hexadecimal string.

> _Hexadecimal-encoding the message content will double the size of the message packet compared to the same packet unencrypted.  As notifications are by nature intended to be brief, this should not be a significant issue, however if a client typically transfers a large amount of metadata along with the notification, consideration should be given to using a different mechanism to transfer the data - especially if network bandwidth is a concern._

