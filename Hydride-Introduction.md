
## Introduction

Hydride is the name of the current version of the Snarl Core API.  It was introduced in Snarl V42 (R2.4), hence it is often known as the "V42 API".  The Core API is accessed through [Transports](transports), which are small code modules loaded into Snarl.

> ![Info](https://fullphat.net/docs/icons/info.png) _Currently, all transports are contained within the Snarl codebase, future releases of Snarl will allow for external transports to be loaded in the form of plugins.





## Requests

Applications talk to Snarl by sending it a _request_.  A request is typically an action and a series of supporting parameters and values.  How the request is formatted depends on the transport itself.

The following is an example Win32 transport request:

`notify?app-sig=test.my_app&title=Hello, world!&text=This is a notification`



