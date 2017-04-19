
# Introduction


# The Basics

## Registering and unregistering

## Displaying Notifications

## Icons

Snarl can display icons from image files, stock icons included with the Snarl distributable (and available on the web), URLs, and from resource files.  Snarl 5.0 introduces a new way to indicate which icon should be used, as follows:

**`icon={type}:{value}`**

`type` defines the type of icon to use, and `value` provides accompanying data (usually a path of some sort to the icon itself).  Most image formats are supported, however PNG or JPEG are preferred as these include support for transparency.  Animated GIFs are not supported.

`type` can be any one of the following:

|Type|Value|
|-----|-----------|
|`app`|Path to resource file to use and (optionally) the index of the icon within the resource file to use.  Examples: `shell32.dll`, `shell32.dll,34`, `c:\myapp\mylib.dll,56`. `value` can also be `"."`, in which case the icon used to register the application is used.|
|`file`|Absolute path to the file to be used.  Can be local (e.g. `c:\temp\myicon.png`) or remote (e.g. `\\myserver\myshare\myicon.png`)|
|`phat64`|A Phat64-encoded string containing the image data itself.  Phat64 encoding is simply Base64 encoding, but with any trailing `=` converted to `%` characters and all `CRLF`s stripped out.|
|`stock`|The name of a stock icon to use|
|`url`|A valid URL to the image to use|

# Advanced Topics

## Application Identifiers
Each application that registers with Snarl must have a unique identifier.  The recommended way to create a suitable application identifier is to use [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) and include your company (or personal) name to ensure the identifier is suitably unique.  You may also use the [MIME media type](https://en.wikipedia.org/wiki/Media_type) format.

There are certain limitations on what can be used to create application identifiers:

* Use only alphanumeric characters, underscores, hyphens, full stops (periods) and forward slashes
* Avoid using characters outside of the 7 bit ASCII range
* Don't use spaces

For example: if your company's web domain is `acmeproducts.net` and your application is called "Hello, World!", then the application identifier could be any of the following:

`net.acmeproducts.hello_world`  
`net.acmeproducts.hello-world`  
`net.acmeproducts.helloworld`  
`application/x.vnd-acmeproducts.hello_world`  

The identifier is not usually displayed to the end user but is used behind-the-scenes by Snarl to manage rules the user creates that target the application.  It should therefore remain the same unless there is a particular need for it to change.  You might, for example, want to include a version number within it if there's a chance the user could be running different versions of your application concurrently and there's a need to distinguish between notifications from each version.

## Callbacks



## Subscribing
Applications can send notifications to Snarl by using a subscription and forwarding mechanism.  The general steps are:

* Client connects to notification server
* Client issues a `subscribe` request
* Server accepts or rejects the request
* Server then issues notifications as `forward` packets to a remote web server, or a listening TCP port on the same machine that issued the subscription request

Points to note:

* The server may run on any valid TCP port
* The client and server can be on the same or different hosts (however the port forwards are directed to must be on the same computer as the client)
* The transport/protocol used must support subscriptions
* The server may reject the `subscribe` request, in which case the client should fail gracefully
* Subscriptions are considered to be between computers, not applications
* There is no need for the server to register with Snarl; a successful `subscribe` is sufficient
* Both client and server must deal with the other ending the connection unexpectedly
* Notifications may be received by the client at any time
* The client does not need to acknowledge receipt of forwarded notifications



