# Introduction

This document provides guidance on how to subscribe to notifications using either of the SNP 3.1 or SNP/HTTP (v2) Snarl transports.  Both of these transports are included in Snarl 5.0 Beta 2 (or later).

Earlier versions of these transports can support subscriptions, however there are some limitations and complexities to be aware of.  It is recommended that you use only SNP 3.1 or SNP/HTTP v2 for subscriptions.

## Subscription re-cap

A subscription is a request from a client to receive notifications from a server.  The client subscribes by issuing a `subscribe` request, which the server either accepts or rejects.  If the request is accepted, the client should expect to start receiving notifications immediately.

Notifications will be sent to the destination supplied by the client as `FORWARD` messages.  The nature and format of these messages will be specific to the transport used.  The client should not attempt to acknowledge receipt of the forwarded notification, other than what is required by the underlying protocol.

# Using SNP 3.1

SNP 3.1 allows for notifications to be either forwarded to a specific URL as HTTP `POST` requests, or to a particular port on the machine that issued the subscription request.

## Forwarding to a URL

This can be particularly useful if the client wants to act only as the initiator of the subscription as it can pass a URL to Snarl and then end its activity.  An example request would look as follows:

    SNP/3.1 SUBSCRIBE
    forward-to: http://myserver:4444/some/custom/path
    password: password
    END

This could be issued by [SNP31send](https://sourceforge.net/projects/snarlwin/files/Extras/snp31send/) or (pySNP31send) as follows:

**`SNP31send.exe snarlserver 8521 -S -f "http://myserver:4444/some/custom/path" -w password`**

From this point on, Snarl will forward any notifications it displays to `http://myserver:4444/some/custom/path` as an HTTP `POST` request.  The URL could equally be an external address, or one that uses TLS (SSL).

An example forwarded request would appear as follows:

    {
      "id": "bc1fec47-3b84-4903-895f-e7bc664b90b2",
      "source": "Hourly Chime",
      "host": "ganymede",
      "title": "It's now 1pm",
      "text": "Thu, 13 Apr 2017",
      "icon": "Q:\\My Documents\\coding\\cSharp\\Snarl50\\Snarl50\\bin\\Debug\\ext\\clock.png",
      "duration": 10,
      "priority": 0,
      "sound": "",
      "uid": "",
      "created_on": "Thu, 13 Apr 2017 12:00:00 GMT",
      "scheduled_for": "Thu, 13 Apr 2017 12:00:00 GMT"
    }

## Forwarding to another port

This can be useful for simple application which do not (or cannot) implement a web server.  Note that the port must be on the same computer as the client application.  An example request would look like this:

    SNP/3.1 SUBSCRIBE
    reply-port: 5000
    password: password
    END

Which could be issued by [SNP31send](https://sourceforge.net/projects/snarlwin/files/Extras/snp31send/) or pySNP31send as follows:

**`SNP31send.exe snarlserver 8521 -S -r 5000 -w password`**

> Note that, although the receiver of the notifications must be on the same computer as the client issuing the request, Snarl can be on a different computer (in this case `snarlserver` on port 8521).

If successful, Snarl will forward any notifications it displays to port 5000 on the machine that originated the request.  An example forwarded request would appear as follows:

    SNP/3.1 FORWARD
    source:
    title: It's now 1pm
    text: Thu, 13 Apr 2017
    icon: clock.png
    END

## Worked example

To test this out, try the following:

* Make sure Snarl is running and listening for SNP 3.1 on port 8521

* On the same computer, open a Command Prompt window and run [netcat](https://eternallybored.org/misc/netcat/) to listen on port 5000:

**`nc -L -p 5000`**

* On the same computer, open another Command Prompt window and run [SNP31send](https://sourceforge.net/projects/snarlwin/files/Extras/snp31send/) to subscribe to notifications:

**`SNP31send.exe . 8521 -S -r 5000 -w password`**

* Generate a notification using SNP31send:

**`SNP31send.exe . 8521 -N -t "Hello, world!"`**

    [
    SNP/3.1 OK
    guid: e30e0d1f-18e1-4d21-b5a5-e11186f83370
    END
    ]

* You should see the following appear in the netcat Command Prompt window:
  

    SNP/3.1 FORWARD
    source:
    title: Hello, world!
    text:
    icon: unknown-app.png
    END

END

