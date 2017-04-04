
# Introduction


# The Basics

## Registering and unregistering

## Displaying Notifications



# Advanced Topics

## Application Identifiers

Each application that registers with Snarl must have a unique identifier.  The recommended way to create a suitable application identifier is to use reverse domain notation and include your company (or personal) name to ensure the identifier is suitably unique.

There are certain limitations on what can be used to create application identifiers:

* Use only alphanumeric characters, underscores and hyphens
* Avoid using characters outside of the 7 bit ASCII range
* Don't use spaces

For example: if your company's web domain is `acmeproducts.net` and your application is called "Hello, World!", then the application identifier could be any of the following:

`net.acmeproducts.hello_world`  
`net.acmeproducts.hello-world`  
`net.acmeproducts.helloworld`  

The identifier is not usually displayed to the end user but it should remain the same unless there's a particular need for it to change.  You might, for example, want to include a version number within it if there's a chance the user could be running different versions of your application concurrently and there's a need to distinguish between notifications from each version.


## Callbacks



## Subscribing

Applications can send notifications to Snarl by using a subscription and forwarding mechanism.  The general steps are:

* Client connects to notification server
* Client issues a `subscribe` request
* Server accepts or rejects the request
* Server then issues notifications as `forward` packets

Points to note:

* The server may run on any valid TCP port
* The client and server can be on the same or different hosts
* The transport/protocol used must support subscriptions
* The server may reject the `subscribe` request, in which case the client should fail gracefully
* Subscriptions are considered to be between computers, not applications
* There is no need for the server to register with Snarl; a successful `subscribe` is sufficient
* Both client and server must deal with the other ending the connection unexpectedly
* Notifications may be received by the client at any time
* The client does not need to acknowledge receipt of forwarded notifications



