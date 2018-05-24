
## Introduction

Hydride is the name of the current version of the Snarl Core API.  It was introduced in Snarl V42 (R2.4), hence it is often known as the "V42 API".

Hydride is accessed through _transports_, small code modules loaded into Snarl that provide: (i) something tangible that applications can send requests to; and (ii) and a means for translating those requests into a Core API request.  You can read more about transports [here](Under-The-Hood#Transports).

> ![Info](https://fullphat.net/docs/icons/info.png) _Currently, all transports are hard-coded into Snarl itself; future releases of Snarl will allow for external transports to be loaded in the form of plugins._


## Requests

The following is an example Hydride request:

```json
notify?title=A notification&text=Hello, world!
```

It's no coincidence that this looks very similar to a [Win32IPC transport]() or a [SNP/HTTP]() request, as these transports simply provide an interface to send the request to (a Window handle in the case of the Win32IPC transport; a web server in the case of SNP/HTTP) and then send the request verbatim to the Core API.  The [HeySnarl]() tool takes this one stage further by providing a small command-line application which generates a Win32IPC request based on what is passed to HeySnarl as command-line arguments.

## Responses

Hydride responses are typically limited to a single integer that can represent either success or failure, however certain transports can augment this by pulling information from Snarl to complement this.  The [Win32IPC V5 transport]() does this by using the returned token from a successful `notify` request to send additional information back to the client application.



