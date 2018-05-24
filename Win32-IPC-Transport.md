## Overview

The Win32 transport is the oldest of all the transports included with Snarl.  Indeed, it was effectively a single transport/API hybrid until the introduction of modular transports.

The transport uses the [Windows messaging subsystem](https://msdn.microsoft.com/en-us/library/windows/desktop/ms644950(v=vs.85).aspx) rather than the network stack - specifically, the transport creates an invisible window with a pre-defined window class name which applications can then send requests to by using the special [`WM_COPYDATA`](https://msdn.microsoft.com/en-us/library/windows/desktop/ms649011(v=vs.85).aspx) system message.

There are some benefits to this transport, especially around the lack of needing to use the network stack so firewall and snooping of network traffic do not apply; however, there are also some limitations - not least that only applications running on the same machine as Snarl can generate notifications.

There are currently five iterations of the transport, as follows:

|Version|Identifier|System Versions|Description
|:---:|:---:|---|---|
|-|`0x00000000`||Alpha builds, no longer supported|
|-|`0x00000001`|V36|Beta builds, no longer supported|
|1|`0x00000002`|V37-V39|Supported but considered obsolete|
|-|`0x00000003`|V40|Trial, no longer supported|
|2|`0x534E4C02`|V41|Supported but considered obsolete|
|3|`0x534E4C03`|V42-V45|Hydride API; `wParam` contains sending process identifier|
|4|`0x534E4C04`|V46|Hydride API; `wParam` contains sending process identifier|
|5|`0x534E4C05`|V47|Hydride API; `wParam` contains sending process identifier, uses `WM_COPYDATA` for signals - in development|
|6|`xBus>Snarl`|TBA|Oxide API; in planning stage, will use XBus as communication medium|

> ![Info](https://fullphat.net/docs/icons/info.png) _Version 5 of the transport is currently in development as part of the forthcoming Snarl R5.0 release._

### Communication Cycle

Communication between an application and Snarl comprises the following:

* Application locates the transport's window
* Application packages the request into a `COPYDATASTRUCT` type
* Application sends the request using `SendMessage()`
* Snarl processes the request
* Snarl returns the result of the request in the `SendMessage()` return value

The following pseudo-code describes the above:

```C#
ptr snarl_window = FindWindow(SNARL_WINDOW_CLASS);
if (snarl_window != null)
{
    COPYDATASTRUCT cds = null;
    cds->dwData = 0x534E4C04;
    cds->lpData = (ptr)request;
    cds->cbData = request.Size;
    int response = SendMessage(snarl_window, WM_COPYDATA, Process.Pid, cds);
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
action[ authentication]?[key=value]&[key=value]&...
```

Points to note:

* `action` _must_ be specified, and must be one of the [standard API commands](Hydride-Command-Reference)

* `authentication` comprises the hashed key of a password computed using a supported algorithm

* `key` must not include ampersands, spaces or equals signs

* `value` must not include ampersands or equals signs (see below for how to avoid this limitation)

> ![Info](https://fullphat.net/docs/icons/info.png) _Authentication is only supported by version 5 of the transport._

#### Example Request

```
notify?title=A notification&text=Hello, world!
```

Attempting to use ampersands and equals signs within `value` will be misinterpreted as marker characters and result in, at best, a malformed notification appearing.  To avoid this, applications can use `&&` and `==` respectively, or they can URL-encode any ampersands and equals signs.

Note also that all content within a request must be encoded as UTF-8 before being sent to Snarl.


### Responses

Responses are limited to a single `int32`, which significantly constrains the amount of information that can be provided back by the transport.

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
