## Overview

This transport uses HTTP to send raw Hydride requests to Snarl, providing the optimum balance between flexibility and simplicity:

* The Snarl API can be accessed from a web browser;
* Freely available tools such as Curl can be used to send requests;
* The client application and Snarl can be on separate machines;
* The server running Snarl can be hosted on a publicly-accessible IP address;
* The full Hydride API is available.

There are two iterations of the transport, with a third in development:

|Version|System Versions|Description
|:---:|---|---|
|0|V42|Initial release|
|1|V47|Responses formatted in JSON and contain additional information; support for signals added|
|2|TBA|In development - will use the Oxide API and implement a RESTful approach|

> ![Info](https://fullphat.net/docs/icons/info.png) _Version 1 of the transport is currently in development as part of the forthcoming Snarl R5.0 release._

### Communication Cycle

Communication between an application and Snarl comprises the following:

* Application opens a HTTP connection to the host running Snarl
* Application packages the Hydride API request into a HTTP `GET` request
* Application sends the request using a standard HTTP `GET`
* Snarl processes the request
* Snarl returns the result of the request in the HTTP response

The following pseudo-code describes the above:

```C#
using (System.Net.WebClient wc = new System.Net.WebClient())
{
    wc.Encoding = Encoding.UTF8;
    string url = "http://" + host_name + ":" + port_number + "/" + version + "/" + hydride_request;
    string reply = wc.DownloadString(url);
    print(reply);
}
```

## Messages

There are three types of message defined by the transport:

* Request
* Response
* Signal

Each _request_ generates a _response_, which will indicate success or failure.  In the case of success, the actual value returned may have a more significant meaning - for example, a successful `register` or `notify` request will return the application or notification token respectively.  This token can then be used in other API calls.

Signals can occur at any time and, as such, are sent to a different window which is provided by the application.

### Requests

Requests follow the Hydride API format very closely.  A Win32 IPC request therefore comprises of an _action_ and usually one or more _key/value_ pairs.  It may also include authentication details, as follows:

```
GET /version/action[ authentication]?[key=value]&[key=value]&...
```

Points to note:

* Requests must be sent encoded as UTF-8;

* `version` can be `v0` or `v1`.  This can be omitted for backwards-compatibility purposes, in which case the version is assumed to be `v0`;

* `action` _must_ be specified, and must be one of the [standard API commands](Hydride-Command-Reference);

* `authentication` comprises the hashed key of a password computed using a supported algorithm;

* `key` must not include ampersands, spaces or equals signs;

* `value` must not include ampersands or equals signs (see below for how to avoid this limitation);

> ![Info](https://fullphat.net/docs/icons/info.png) _Authentication is not currently supported by this transport._

#### Example Request

```
GET /v1/notify?title=A notification&text=Hello, world!
```

Attempting to use ampersands and equals signs within `value` will be misinterpreted as marker characters and result in, at best, a malformed notification appearing.  To avoid this, applications should URL-encode any literal ampersands and equals signs.

### Responses

The response format varies depending on the version of SNP/HTTP specified in the request.

#### V0 Response

The V0 response is formatted as a single line consisting of four or five segments each separated by a single forward slash:

```
SNP/version/code/text[/data]
```

`version` indicates the highest version of SNP/HTTP supported by the server running Snarl; `code` is a standard [Hydride status code](Hydride-Status-Codes); `text` is the human-readable version of `code`, and `data` - if provided - contains command-specific information.

> ![Info](https://fullphat.net/docs/icons/info.png) _Note that SNP/HTTP v0 always returns a HTTP `200` `OK` response irrespective of whether the actual request succeeded or not.  If you receive something other than a `200` back, this likely indicates a connection error to the server running Snarl._


##### Example

```
SNP/1/0/OK/1428
```

The above response indicates that the server supports SNP/HTTP v1, the result of the request was zero, which translates to `OK`.  There was additional data returned (`1428`).

#### V1 Response

```
{
  "Meta": {
    "Code": 252,
    "Text": "Created",
    "Message": "Notification created",
    "Host": "cs30"
  },
  "Data": {
    "Value": 428
  }
}
```

Responses can be:

* Zero, which indicates success
* Negative, which indicates an error (see [Hydride Status Codes](Hydride-Status-Codes) for a list)
* Greater than zero, which will represent a token that can be used in other API requests

> ![Info](https://fullphat.net/docs/icons/info.png) _Version 6 of this transport is currently in discussion and part of the specification is to improve the amount of information that can be returned in the response._


### Signals

While requests and responses form a tight send/receive loop, receiving a response when a user dismisses or invokes a notification can happen at any time.  These responses are known as _signals_ and are sent by Snarl asynchronously.

Version 5 of this transport will send a signal message to the window handle specified in the `reply-to` parameter of the `notification` request.  If no `reply-to` parameter was provided, Snarl will use the equivalent application registration parameter, if one exists.

Older versions of this transport will send the message specified in the `reply-with` to the window specified in the `reply-to` parameter of the `notification` request.  As above, if either of these values is missing, Snarl will try to use the equivalent application value.

> ![Info](https://fullphat.net/docs/icons/info.png) _Your application will only receive signals if a valid `reply-to` and (in the case of versions of this transport earlier than V5), a valid `reply-with` parameter._

Unlike a request, signals do not need to be responded to or acknowledged in any way.

#### Signal Message Format

This follows a similar format to that of a request, as follows:

```
signal_type?name=value&name=value...
```

`signal_type` can be one of the following:

|Value|Meaning|
|---|---|
|`ActionSelected`|The user selected an item from the action menu|
|`Goodbye`|Sent to subscribers when Snarl (or the server they are subscribed to) is closing - see "Forwarding and Subscribing" below|
|`NotificationDismissed`|The notification was dismissed|
|`NotificationExpired`|The notification disappeared without user interaction|
|`NotificationInvoked`|The user clicked the invocation button and a signal was requested|
|`NotificationSnoozed`|The notification was temporarily dismissed by the user|

The following is also returned:

* The `uid` of the notification, if one was defined when it was created
* Any `data` parameters included in the notification when it was created


#### Pre-V5 Signal Message Format

The signal is a single `uint32` that appears in `wParam` parameter of your window's message handling loop.  The value will identify the signal type and additional information, if any is available; `lParam` will contain the notification's token.

The signal is decoded as follows:

```C#
IntPtr MyWndProc(IntPtr hWnd, uint msg, IntPtr wParam, IntPtr lParam)
{
    short signal_type = 0;
    short data = 0;

    switch (msg)
    {
        // MY_SIGNAL_MESSAGE is what was sent in the 'reply-to' parameter of the notify request...
        case MY_SIGNAL_MESSSAGE:
            signal_type = LOWORD(wParam);
            data = HIWORD(wParam);
            notification_token = lParam;
            break;
    }
}
```

## Forwarding and Subscribing

> ![Info](https://fullphat.net/docs/icons/info.png) _Forwarding and subscribing are only supported by version 5 of this transport._


### Forwarding
Forwards _must_ be acknowledged by the receiving client and the sender _should_ review the returned status code and act on it (for example, stop forwarding notifications if an error is returned).

#### Message Format
The server will use the client's `reply-to` window.

#### Example

`forward?source=My App&title=My forward&text=Just a forward...`

### Subscribing

* Only http?
* `reply-port` is window handle
* Receive forwards at the window
* Use `uid`
* Return value?

### Goodbye Signal
V47 of the Win32 transport supports subscriptions.  If the server needs to close for some reason, it can issue a goodbye response to notify subscribers of this.  The Win32 transport specifies that `SNARL_NOTIFY_GOODBYE` is sent.

#### Examples

### Unsubscribing

Unsubscribe using the provided `uid`

#### Example


### Handling Subscribers

A server may need to stop serving notifications (for example, it may need to restart after updating).  In this instance it _must_ notify any existing subscribers that it is stopping by issuing a `GOODBYE` response to each connected subscriber.  The `GOODBYE` response must be sent to the `reply-port` or `forward-to` URL and must include the `uid` included in the individual subscription.

### Example

    SNP/3.1 GOODBYE
    uid: my_lame_uid
    END

On receiving a `GOODBYE` response, a client should assume it will no longer receive any further forwarded notifications from the server.  The client may choose to resubscribe, however it should wait a small amount of time (no less than 30 seconds) before doing so.


# Security

## Authentication

From Snarl 5.0, the Win32 transport natively supports authentication, as follows:

`notify MD5:A1B2C3D4E5F6.99887766554433221100?app-sig=test.my_app&title=Hello, world!&text=This is a notification`

## Encryption

TBA
