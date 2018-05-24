
## Overview
All requests will return a _status code_, with a status code of zero indicating success, and any other value indicating either an error or informational response.

How the status code is returned to the client very much depends on the transport used.  For example, the [Win32 IPC transport]() is by its own nature limited to returning a `uint32` value, so it will simply return the raw status code*.  Other transports are not as constrained and will therefore be able to return not only return the status code, but other meta data, and even additional human-readable content to make debugging problems easier.

> ![Info](https://fullphat.net/docs/icons/info.png) _* Version 6 of the Win32 IPC transport will use a different mechanism to handle responses, which will allow for more detailed information to be returned.  Version 6 of the IPC is currently in development._

## Status Code Convention

Although errors are returned as negative values, convention is to convert these into positive numbers before presenting them to the user.  The transport must therefore provide a mechanism for distinguishing between success (a positive status code) and failure (a negative status code).

## Status Codes

Status codes are grouped into a series of blocks:

|Range|Block|
|-----|-----|
|0|Success|
|100 to 199|Client errors|
|200 to 249|Server errors|
|250 to 299|Informational codes|
|300 to 349|Event identifiers|

In the same way that it is down to the transport to communicate the response back to the client, not all transports provide all status codes.  For example, SNP 3.1 defines a `GOODBYE` response, but this response does not use the `SNARL_NOTIFY_GOODBYE` event identifier.  See the individual transport documentation for details of which codes are supported.

### Client Errors

These codes indicate the failure was at the client end.  For this reason, the server cannot return many of these codes directly (for example `SNARL_ERROR_HOST_UNKNOWN` could never be returned by the server), however they are provided so that intermediary libraries can return a consistent set of status codes to client applications:

CHANGE THESE TO USE THE SNARLLIB ENUM:

|Name|Code|Description|
|--------|---------|--------|
|`SNARL_ERROR_NOT_INITIALISED`|`100`|TBA|
|`SNARL_ERROR_FAILED`|`101`|General failure of some sort|
|`SNARL_ERROR_UNKNOWN_COMMAND`|`102`|The command was not recognised|
|`SNARL_ERROR_TIMED_OUT`|`103`|Snarl took too long to respond|
|`SNARL_ERROR_BAD_SOCKET`|`106`|The communication socket was closed unexpectedly|
|`SNARL_ERROR_BAD_PACKET`|`107`|Badly formed SNP request|
|`SNARL_ERROR_INVALID_ARG`|`108`|An invalid parameter was provided|
|`SNARL_ERROR_ARG_MISSING`|`109`|A required argument was missing|
|`SNARL_ERROR_SYSTEM`|`110`|Internal system error|
|`SNARL_ERROR_ACCESS_DENIED`|`121`|The command was not allowed|
|`SNARL_ERROR_HOST_UNKNOWN`|`TBA`|The specified host could not be resolved|
|`SNARL_ERROR_CONNECTION_FAILED`|`TBA`|A connection to the host and port could not be made|

### Server Errors
The following indicate that a successful connection to the server was made, but the server was not able to complete the request:

CHANGE THESE TO USE THE SNARLLIB ENUM:

|Name|Code|Description|
|--------|---------|--------|
|`SNARL_ERROR_NOT_RUNNING`|`201`|Snarl isn't running on the local (or, in the case of a network request, remote) computer|
|`SNARL_ERROR_NOT_REGISTERED`|`202`|An attempt was made to create a notification before the application was registered|
|`SNARL_ERROR_ALREADY_REGISTERED`|`203`|The application is already registered|
|`SNARL_ERROR_CLASS_ALREADY_EXISTS`|`204`|The class specified is already registered|
|`SNARL_ERROR_CLASS_BLOCKED`|`205`|The user has disabled notifications from this class|
|`SNARL_ERROR_CLASS_NOT_FOUND`|`206`|The specified class was not found|
|`SNARL_ERROR_NOTIFICATION_NOT_FOUND`|`207`|The specified notification was not found|
|`SNARL_ERROR_FLOODING`|`208`|The notification was not displayed as it would cause flooding of the display|
|`SNARL_ERROR_DO_NOT_DISTURB`|`209`|The user has enabled Do Not Disturb mode|
|`SNARL_ERROR_COULD_NOT_DISPLAY`|`210`|No enough screen space exists to display the notification|
|`SNARL_ERROR_AUTH_FAILURE`|`211`|Password mismatch|
|`SNARL_ERROR_DISCARDED`|`212`|The notification was discarded, usually because the sending application was in the foreground|
|`SNARL_ERROR_NOT_SUBSCRIBED`|`213`|Subscriber does not exist

### Event Identifiers
Event identifiers are used when Snarl notifies the sending that something has happened.  Typically this will be due to some element of user interaction, or lack thereof.  Each transport defines its own methods for communicating an event, and not all transports support events - hence the documentation for the particular transport in use should be consulted for further information.

EXTRA NOTES:

* Win32 sends event response to reply-to window, GOODBYE is sent to subscribers.

CHANGE THESE TO USE THE SNARLLIB ENUM:

|Name|Code|Description|
|----|----|-----------|
|`SNARL_NOTIFY_GOODBYE`|301|Sent to subscribers when the server they're subscribed to is closing|
|`SNARL_NOTIFY_CLICK`|302|Deprecated: notification was right-clicked|
|`SNARL_NOTIFY_EXPIRED`|303|Notification timed out|
|`SNARL_NOTIFY_INVOKED`|304|Notification was clicked by the user|
|`SNARL_NOTIFY_MENU`|305|Deprecated: item was selected from the notification's menu|
|`SNARL_NOTIFY_EX_CLICK`|306|Deprecated: user clicked the middle mouse button on the notification|
|`SNARL_NOTIFY_CLOSED`|307|User clicked the notification's close gadget|
|`SNARL_NOTIFY_ACTION`|308|User selected an action from the notification's actions menu|


