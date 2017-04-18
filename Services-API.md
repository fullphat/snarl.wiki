
> ![Warning](http://fullphat.net/docs/icons/warning.png) _Note: This is a draft specification for review and comment._

## Overview

Previous releases of Snarl introduced the concept of _redirects_ - small modules that can process the notifications Snarl generates.  Redirects can do anything they like with the notification content, for example:

* Forward it via a push notification service
* Write it to a log file
* Speak it
* Display it using an attached device

Snarl 5.0 renames redirects to _services_, however everything else remains the same.

## Proposed Approach

Previous versions of Snarl used the Windows ActiveX/COM subsystem to handle the modules.  Snarl 5.0 will use .net DLLs instead.  The following provides a prospective view of how this may be implemented:

* Services provide a class that implements `fullphat.snarl.Service`
* Snarl loads each service and calls `Service.Init()` passing a `ServiceInfo` object
* Service populates the `ServiceInfo` object with its details and the schemes it provides
* Returns `True` to `Init()` if all ok, `False` otherwise
* If service is enabled and `ServiceInfo` object completed ok, Snarl calls `Open()`
* Snarl then calls `Send()` each time it needs the service to handle a notification
* `Send()` is called on a separate thread
* Service can return status/error information via `ServiceInfo` object

## Defined Functions

### Init()
Called when the service is loaded by Snarl.  If the service returns `False` here, Snarl doesn't make the service available to the end user, although debug info will be available via the console.

```C#
bool Init(ServiceInfo info)
```

### Open()
Called when the service is enabled by the user.

```C#
void Open()
```

### Close()
Called when service is disabled by the user.

```C#
void Close()
```

### Tidyup()
Called when Snarl closes.  The service can release resources at this point.

```C#
void TidyUp()
```

### Send()
Called when the service should handle a notification.

```C#
void Send(NotificationInfo info)
```

## Objects

### ServiceInfo

* Service populates this during `Init()` and can populate it afterwards.
* Contains details about the service.
* Contains schemes the service provides.

### NotificationInfo

Contains:

|Parameter|Type|Description|
|---------|----|-----------|
|`data-*`|Dictionary<string,string>|Dictionary of any `data-` values passed with the notification.|
|`guid`|String|Globally unique identifier.|
|`icon`|String|Icon.  URL if possible, or name of stock icon.  Service can request Url of icon.|
|`priority`|Int|Range -2 to +2.|
|`source`|String|If notification was forwarded, the source of the forward.|
|`text`|String|Notification body text.|
|`title`|String|Notification title.|
|`uid`|String|Unique identifier as provided by the app.|
|`x-*`|Dictionary<string,string>|Dictionary of any `x-` headers passed with the notification. Snarl will add some as well.|


## Notes

* If service returns `False` to Init(), Snarl won't make it available.  

* Can return "status" as English text

* `Open()` and `Close()` aren't nested - come as a pair

* `Send()` is called on a different thread so service doesn't need to worry about blocking, etc.

* Service can populate ServiceInfo if Send() fails



END











