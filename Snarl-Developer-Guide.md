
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



# Rationale

Frequently applications will need to alert the user about certain events. These events can be blocking (modal) whereby normal application execution cannot continue until the user has either acknowledged the event or selected an option to proceed with. An obvious example of such an event is an application querying if the current document should be saved or discarded. Some events, however, do not need the user to explicitly acknowledge them, or to select an option – these events are non-blocking and could include notifying the user that they have a new email, the battery on their device is getting low, a new contact has signed in, and so on.

For the latter category of notification, modal dialog boxes are both unintuitive and unsuitable in a multi-tasking environment and, as such, different options must be considered, including:

* Displaying a non-blocking floating window;
* Displaying a notification balloon in the Windows notification area;
* Displaying a bespoke pop-up or otherwise animated window.

All of the above have individual flaws and also require additional code to be added to the application. Furthermore – and probably worst of all – none of these methods allow for user customisation of how (or, indeed, if) the notification is displayed.

_Where_ a user receives a notification is becoming more important as well. It is perfectly conceivable that a user may wish to be emailed, be sent an SMS, or receive a push notification that notifies them that a particular event has occurred. An example would be a developer who sets his project compiling and then leaves for a coffee break – he or she would want to be notified that the compilation succeeded or if any errors were detected, and they would want to receive when away from their workstation.

A single service which takes care of all this is a necessity. Having a single service:

* Reduces the requirement for application developers to craft their own notification handling code;
* Provides a consistent interface to the end user;
* Allows for extensibility (i.e. the ability to have new ways of notifying a user) through the use of plugins or add-ons;
* Empowers the user by letting them determine how – and which – event notifications are displayed.

# Example Use Case

In addition to the problem of how a user should be notified of a particular event, it’s also a question of allowing the user to decide when they’re notified of a particular event. Take the following scenario:

* Bob is preparing for a presentation to the senior management team
* He’s checking a few last minute issues with Sarah via his IM application
* Bob begins his presentation
* Five minutes in, Sarah sends him a “Good luck!” message via IM
* Twenty minutes in, Bob’s laptop battery drops to 10% charge left.

In this scenario, Bob would not want to be disturbed by Sarah’s IM message but he would most definitely want to know that he’d forgotten to plug his laptop in and that the battery was getting low. This highlights the need to for contextualisation of alerts – in this case, Bob would enable Do Not Disturb mode ensuring that priority notifications (the one about his battery getting low) would still be displayed while others (Sarah’s friendly but unwanted) IM wouldn’t.

In order to maintain a consistent appearance, your application should follow these guidelines. They’re not meant to be restrictive; instead they are recommendations.