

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

`void Open()`

### Close()

Called when service is disabled.

`void Close()`

### Tidyup()





