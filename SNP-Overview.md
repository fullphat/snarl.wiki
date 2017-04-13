# Introduction

The Snarl Network Protocol (SNP) provides simple access to both local and remote instances of Snarl via TCP.  As it is a network protocol, neither the sending or receiving computers need to be running Snarl, or even Windows for that matter; so long as a connection can be made, applications will be able to send notifications.

## Communication Overview

Prior to Snarl R4.0, communication took place using TCP on specific ports, depending on the variation of the protocol used.  Starting with Snarl R4.0, communication can take place over any valid TCP port using any variation of SNP.  It should be noted however, that applications – especially older ones – may still expect communication to occur across a specific port.

Typically it is down to the client to manage the connection and terminate it when no further communication is required, however in some cases the server may terminate the connection.

The communication process is as follows:

* Client creates a socket
* Client connects to a server running on a remote computer
* Client sends a request to the server
* Client receives a reply from the server
* Steps 3 and 4 repeat until either the client or server ends the connection
* Callback events and notifications forwarded as the result of a subscription will also be received by the client on the port specified, or at the URL specified

The client may choose to create a new socket for each request, or re-use an existing socket (preferred, as it saves on resources).  If the client is expecting to handle callbacks then it must ensure the socket remains open at least until the callback is received, or is no longer required.  If a client has subscribed for notifications from a remote computer, it must leave the socket open in order to receive notifications sent by the remote computer.

## Protocol Versions

|Version|Details|
|-------|-------|
|[SNP 1](SNP-1)|The original version of the protocol. It is no longer in development and should be considered deprecated.  Any applications using SNP 1.x should be migrated to [SNP 2](SNP-2).|
|[SNP 2](SNP-2)|SNP 2 enhances SNP 1 by using a more traditional URL format for each request.  SNP 2 also allows for full access (with some limitations) to the raw Snarl API, making it largely future-proof.|
|SNP 3.0|This variant is considered deprecated (see here for commentary on why we've made this decision).  Applications should target SNP 3.1 once it is released, and SNP 2.0 in the meantime.|
|[SNP 3.1](SNP-3.1)|This will be introduced in Snarl 5.0 and features a much more structured request/response cycle.  You are strongly advised to target this variant over 3.0.|
|[SNP/HTTP](SNP-HTTP-Developer-Guide)|This is a spin-off protocol designed for use with web-based applications.  There are three iterations of SNP/HTTP: v0, v1 and v2.|

# Message Structure

A SNP message consists of:

* A header;
* Some content;
* A terminator.

The header, content and terminator vary depending on the version of the protocol used.

## Message Types

Four types of message are currently defined:

* Request
* Response
* Callback
* Forward

### Request Message

A SNP request is sent from a client (which may be Snarl, but will more likely be an application) to a server.  A request requires the server to take some of action, however the server may choose to accept or reject it.  Either way, the server sends a response message indicating success or failure.

### Response Message

A SNP response is received by a client from a server in response to a previous request.  The response will typically indicate the result (success or failure) of a previous request and may provide further information (for example, extended error information in the case of a failure) depending on the nature of the request.

### Callback

A callback is sent either when the user takes action on a notification, or when another event occurs, for example a notification expires without any user interaction.  Because notifications may be interacted with in any order, callbacks may arrive at the client in any order and at any time.  This requires special consideration in terms of the client behaviour and is usually handled by the transport and wrapper libraries.

### Forward

A forward message is sent once a client has successfully subscribed to notifications from a server.  The message will contain information about the notification, where it came from, and the notification's content.  Like callbacks, forwarded messages can arrive at any time and need special consideration.




