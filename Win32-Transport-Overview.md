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
The Win32 transport is the original transport shipped with the earliest releases of Snarl.  This transport has several advantages, however it does also have certain limitations.

Key points to note are:

* The transport uses the [Windows messaging subsystem](https://msdn.microsoft.com/en-us/library/windows/desktop/ms644950(v=vs.85).aspx) rather than the network stack.  This avoids issues with local firewall rules, snooping of network traffic, and implementation of complex protocols.

* The Win32 Messaging subsystem can only return a single `int32` value, which significantly limits the amount of useful information Snarl can return.  The Win32 transport uses the return value to hold either the Snarl status code or a token value.

# Overview

## Communication Cycle


A Win32 transport conversation is held between a _client_ and a _server_ with the client initiating the request, and the server responding to the request appropriately.  The process is as follows:

```C#
intptr hWnd = FindWindow(SNARL_WINDOW, SNARL_WINDOW);
if (hWnd != 0)
{
  int result = SendMessage(hWnd, WM_COPYDATA, x, y);
}
```

The client and server must be on the same physical machine.

## Encoding
All content should be encoded as UTF-8.

Additionally, attempting to use ampersands and equals signs within arguments will be misinterpreted by Snarl as marker characters and result in, at best, a malformed notification appearing.  To avoid this, use `&&` and `==` respectively (question marks do not need to be treated in the same way as Snarl is only concerned about the first question mark it finds within the request).  Snarl also supports the use of URL escaped characters, so `%20` would be translated by Snarl into a space character.


# Message Structure

## Request Structure
A Win32 request closely resembles the query and parameters of a URI in that it comprises of an _action_ and, optionally,  one or more _key/value_ pairs, as follows:

**`action?[key=value]&[key=value]&...`**

`action` must be specified, and can be one of the [standard API actions].

### Example Request

`register?app-sig=net.fullphat.hello_world&title=Hello, world!`

## Response Structure
A Win32 response is limited to a single `int32`, which significantly constrains the amount of information that can be provided back by Snarl.


Paste table of 30x codes in

Support GOODBYE but without uid.


### Success Response
A result of zero or greater indicates success.  If zero is returned, this is considered as success alone; if a number greater than zero is returned, this indicates some useful information - typically a token - that can be interpreted by the calling client.

### Failed Response
A negative value indicates an error message.  This should be translated into a positive value which can then be compared to the list of status codes Snarl provides.

### Callback Response
Snarl will send a callback response to a client when the user takes some action on a notification, or the notification disappears without any user interaction.  The Win32 transport will send an event status code using the `reply-with` message number to the `reply-to` window handle, if both have been provided by the application.

### Goodbye Response
V47 of the Win32 transport supports subscriptions.  If the server needs to close for some reason, it can issue a goodbye response to notify subscribers of this.  The Win32 transport specifies that `SNARL_NOTIFY_GOODBYE` is sent.

# Forwarding and Subscribing

New for win32 V47

## Forwarding
Forwards _must_ be acknowledged by the receiving client and the sender _should_ review the returned status code and act on it (for example, stop forwarding notifications if an error is returned).

### Message Format
The server will use the client's `reply-to` window.

### Example

`forward?source=My App&title=My forward&text=Just a forward...`

## Subscribing

* Only http?
* Use `reply-to` rather than reply port.
* Receive forwards at the window
* Use `uid`
* Return value?

### Examples

## Unsubscribing

Unsubscribe using the provided `uid`

### Example


## Handling Subscribers

A server may need to stop serving notifications (for example, it may need to restart after updating).  In this instance it _must_ notify any existing subscribers that it is stopping by issuing a `GOODBYE` response to each connected subscriber.  The `GOODBYE` response must be sent to the `reply-port` or `forward-to` URL and must include the `uid` included in the individual subscription.

### Example

    SNP/3.1 GOODBYE
    uid: my_lame_uid
    END

On receiving a `GOODBYE` response, a client should assume it will no longer receive any further forwarded notifications from the server.  The client may choose to resubscribe, however it should wait a small amount of time (no less than 30 seconds) before doing so.


# Security

## Authentication

### Example


## Encryption


To encrypt a message, the header must contain a valid authentication algorithm and associated key hash and salt plus a valid encryption algorithm and initialisation value (iv).  The header therefore looks thus:

**`SNP/3.1 {action} {hash_algorithm}:{key_hash}.{salt} {encryption_algorithm}:{iv}`**

The encrypted message still has a header and terminating line, however the content is encrypted into a byte array which is then encoded as a hexadecimal string.

> _Hexadecimal-encoding the message content will double the size of the message packet compared to the same packet unencrypted.  As notifications are by nature intended to be brief, this should not be a significant issue, however if a client typically transfers a large amount of metadata along with the notification, consideration should be given to using a different mechanism to transfer the data - especially if network bandwidth is a concern._

