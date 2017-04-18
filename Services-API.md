

> Note: This is a draft specification for review and comment.


## Proposed Approach

Services provide a class that implements libSnarlServices.Service

## Defined Functions

### Init()

Called when service is loaded by Snarl.

```C#
bool Init(serviceInfo info)
```

### Open()

Called when service is enabled.

```C#
void Open()
```

### Close()

Called when service is disabled.

```C#
void Close()
```

### Tidyup()

Called when Snarl closes.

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



## Notes

* If service returns `False` to Init(), Snarl won't make it available.  

* Can return "status" as English text

* `Open()` and `Close()` aren't nested - come as a pair

* `Send()` is called on a different thread so service doesn't need to worry about blocking, etc.

* Service can populate ServiceInfo if Send() fails



END











