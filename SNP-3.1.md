1. [Introduction](#introduction)
2. [Overview](#overview)
3. [Message Structure](#message-structure)  
   i. [Requests](#request-structure)  
   ii. [Responses](#response-structure)
4. [Callbacks](#callbacks)
5. [Forwarding and Subscribing](#forwarding-and-subscribing)  
   i. [Forwarding](#forwarding)  
   ii. [Subscribing](#subscribing)
6. [Security](#security)  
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

## Port
SNP 3.1 is not bound to any specific port.

## Encoding
All content should be encoded as UTF-8.

# Message Structure

## Request Structure
A SNP 3.1 request comprises of a _header_, one or more lines of _content_, and a _terminator_.  Like SNP 3.0, a SNP 3.1 request spans multiple lines and can be a variable number of lines (although, of course, the minimum is three).  Each line, including the terminator, must end with a **`CRLF`**.

### Header
The header describes the nature of the request:

**`SNP/{version} {action} [auth_type:key_hash.salt [encryption_type:iv]]`**

`version` is always `3.1`

`action` must be specified, and can be one of:

* `FORWARD`
* `NOTIFY`
* `REGISTER`
* `SUBSCRIBE`
* `UNSUBSCRIBE`.

`auth_type` and `encryption_type` are optional and define the authorisation and encryption types respectively.  See the [security](#security) section for more details.

### Content
Each line of content is formatted in a similar way to MIME and HTTP headers, as a key/value pair separated with a colon and a space character:

    title: Hello, world!
    text: Hello, world!

### Terminator
The terminator is always: `END`

### Example Request

    SNP/3.1 NOTIFY
    title: Testing...
    text: Hello, world!
    icon: !system-info
    END

## Response Structure
A SNP 3.1 response is received by a client from Snarl and consists of a _header_, zero or more lines of _content_, and a _terminator_.  Each line, including the terminator, ends with a **`CRLF`**.

### Header
The response header is as follows:

`{id/version} {response_type} [hash_type:key_hash.salt [encryption_type:iv_value]]`

|Item|Description|
|----|-----------|
|`id/version`|Returns the highest version of the protocol supported.  Always `SNP/3.1`.|
|`response_type`|Indicates the response type.  There are currently four types of response: `CALLBACK`, `FAILED`, `GOODBYE` and `SUCCESS`.|
|`hash_type`|The hashing algorithm used to generate the key hash if authentication was used.|
|`encryption_type`|The encryption algorithm used to secure the message content if encryption was used.|

### Callback Response
See [callbacks](Callbacks) for more details.

### Goodbye Response
Sent by a subscription server when it is closing.  This can be used to notify subscribers that they should no longer expect to received forwarded notifications.  The subscriber is free to attempt to reconnect (as the server may be restarting), but should wait a short period of time (at least 30 seconds) before doing so.

> TBC: Response should include the `UID` of the subscription.

    SNP/3.1 GOODBYE
    uid: some_uid
    END

### Success Response
An success response may contain additional information, however this will be relevant to the request the response pertains to.  Note that servers may include additional information in the form of `x-` header entries.  Servers should not return `data-` entries however.

Example returning some data:

    SNP/3.1 SUCCESS
    data-example: some data here
    data-value: 23
    END

Example returning no extra data:

    SNP/3.1 OK
    END

### Failed Response
A `FAILED` response indicates the request could not be processed by the server for some reason.  The response will contain the following parameters, and may contain additional information:

|Name|Requirement|Description|
|----|-----------|-----------|
|`error-number`|Mandatory|The Snarl status code of the error as a positive integer|
|`error-name`|Mandatory|The Snarl status code as a string|
|`reason`|Mandatory|Further context or supporting information explaining the error.  Must be included, but may be blank|

> Note that servers may include additional information in the form of `x-` header entries.  Servers _must not_ return `data-` entries however. 

    SNP/3.1 FAILED
    error-number: 202
    error-name: NotRegistered
    reason:
    END

### Terminator
The response terminator is always: `END`



# Callbacks
Snarl will send a callback message to a client when the user takes some action on a notification, or the notification disappears without any user interaction and a callback has been requested.  Callbacks take the form of a standard response message with additional information included that explains the nature of the callback, and to help the receiving application identify the notification to which the callback refers.

Callbacks are asynchronous in nature and therefore can arrive at any time.  Callbacks must _not_ be acknowledged by the receiving client.

## Notes

* Callbacks are only generated by notifications that are displayed on screen
* If a `UID` was supplied when the notification was created, the same `UID` will be returned in the callback
* Any `data-*` parameters supplied when the notification was created will also be returned in the callback

## Example
The following callback message indicates that a notification was closed by the end user.  The notification was created with a `UID` of `testing...` and included some additional `data-` parameters:

    SNP/3.0 CALLBACK
    event-code: 307
    event-name: WasClosed
    uid: testing...
    data-400: 400
    data-abc: abc
    sender: GANYMEDE
    timestamp: Sun, 31 Jul 2016 14:08:58 GMT
    time-local: Sun, 31 Jul 2016 15:08:58
    platform: Windows
    platform-version: 6.1.7601
    agent: Snarl 5.0
    agent-version: 47
    END

# Forwarding and Subscribing
## Forwarding
SNP 3.1 supports the concept of forwarded notifications.  A forwarded notification will have originated from somewhere other than the instance of Snarl that is displaying it, however to all intents and purposes, it will appear no different to the end user.

Forwards _must_ be acknowledged by the receiving client and the sender _should_ review the returned status code and act on it (for example, stop forwarding notifications if an error is returned).

### Message Format
A forwarded message is similar to a standard NOTIFY request, with the following differences:

* The header action must be `FORWARD`;
* It must include a `source:` parameter in the request content;
* It must not include `app-id:` or `event-id` parameters;

The server will use the client's IP address to help identify the source of the forwarded message.

### Example

    SNP/3.1 FORWARD
    source: My App
    title: Daily Notice
    text: The fire alarm will be tested at 11am today
    icon: !system-info
    END

### Limitations
Unlike standard notifications, forwarded notifications may be sent to a server without prior registration of the source application.  While this may seem to be a way to circumnavigate registering an application, developers should be aware of limitations around forwarded notifications:

* Forwarded notifications are handled by the Snarl built-in `ForwardedNotification` event class.  This may be disabled by the end user to prevent any client from forwarding notifications;

* The listener used by the client to transmit the forwarded notification to Snarl may be configured to reject forwarded notifications;

* The listener used by the client to transmit the forwarded notification to Snarl may be configured to require authorisation before accepting the message;

* Forwarded notifications displayed by Snarl receive a specific badge icon and application icon which cannot be changed by the client application (although the notification icon itself can).


## Subscribing

A subscription is a request from a client to a server where the client asks to receive notifications from the server.  The notifications will be sent as forwarded messages, rather than traditional notifications.  The client can request all notifications, or only certain notifications, however the server ultimately decides which notifications it will forward.

Subscriptions can take two forms: notifications can be forwarded to a URL as an HTTP `POST` request, or they can be sent as an SNP 3.1 `FORWARD` message to a port on the same computer as the client.

Subscriptions must include a unique identifier (uid) which is used when unsubscribing and should also be sent by the server when it needs to issue a `GOODBYE` response.  The uid should be a string of alphanumeric characters (a [GUID](https://msdn.microsoft.com/en-us/library/system.guid(v=vs.110).aspx) is a good example).  The uid is passed in the `uid:` parameter.

The server may require authentication - if so, the authentication details must be included in the request header in the normal way.  See the [Security](security) section for further information.

> Note: subscription servers _should_ handle both types of forwarding, however they are not obligated to do so.  When sending a `SUBSCRIBE` request, the client _must_ check the returned status to ensure the server accepted the request.

See [this guide](Subscribing-to-notifications) for more detail - and a worked example - on subscriptions.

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

## Unsubscribing

If the client no longer wants to receive notifications, it should unsubscribe.  It can do this by issuing an `UNSUBSCRIBE` request from the same IP address that was used for the initial subscription.  It must also include the `uid` that was used in the initial subscription.

Once a client is unsubscribed, it may resubscribe using either the same or a different password.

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


# Security

## Authentication
Authentication ensures that only trusted clients can communicate with a server as they both will share a common secret - specifically a password - that isn't communicated directly between the two.  Listeners may be password protected, meaning only clients that know the password can successfully issued requests.  Subscriptions can also be password protected so only trusted subscribers are allowed.

To authenticate a message, the password must be translated into a _key hash_ using a supported _hash algorithm_ and and _salt_.  This is included in the header, as follows:

**`SNP/3.1 {action} {hash algorithm}:{key_hash}.{salt}`**

### Algorithm
Defines the algorithm used to create the key hash. Supported algorithms are:

* `MD5`
* `SHA256`
* `SHA512`

### Key Hash
This is the hash of the result of hashing the password with a cryptographically secure salt.  The following steps describe how to translate a password into a key hash:

* The password should be converted into a UTF-8 byte array
* A cryptographically secure (between 8 and 32 bytes) salt should be generated
* The salt bytes are appended to the password bytes to form the _key basis_
* The _key_ is generated by computing the hash of the key basis using one of the supported hashing algorithms
* The _key hash_ is then produced by computing the hash of the key (using the same hashing algorithm) and hex-encoding as a string

### Salt
The cryptographically secure salt byte array used to generate the key hash.  Like the key hash, this should be encoded as a hexadecimal string.

### Example

    SNP/3.1 FORWARD MD5:123456789ABCDEF.CA53559F21004566\r\n
    source: SecureBot
    text:Hello, world!
    END

## Encryption


To encrypt a message, the header must contain a valid authentication algorithm and associated key hash and salt plus a valid encryption algorithm and initialisation value (iv).  The header therefore looks thus:

**`SNP/3.1 {action} {hash_algorithm}:{key_hash}.{salt} {encryption_algorithm}:{iv}`**

The encrypted message still has a header and terminating line, however the content is encrypted into a byte array which is then encoded as a hexadecimal string.

> _Hexadecimal-encoding the message content will double the size of the message packet compared to the same packet unencrypted.  As notifications are by nature intended to be brief, this should not be a significant issue, however if a client typically transfers a large amount of metadata along with the notification, consideration should be given to using a different mechanism to transfer the data - especially if network bandwidth is a concern._

