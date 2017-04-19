
# Overview

SNP31send is a command-line tool that uses SNP 3.1 to talk to Snarl.

SNP31send is a .net application so can only be used on Windows.  For non-Windows systems, use pySNP31send instead.


# Usage

`SNP31send <host> <port> [options...]`

## Options

"Applies to" can be the following:

* (F) Forward
* (N) Notify
* (R) Register
* (S) Subscribe
* (U) Unsubscribe

|Option|Description|Applies To|
|------|-----------|----------|
|`-F`|Generate a `FORWARD` message|n/a|
|`-N`|Generate a `NOTIFY` message|n/a|
|`-R`|Generate a `REGISTER` message|n/a|
|`-S`|Generate a `SUBSCRIBE` message|n/a|
|`-a`|application id|(R,N)|
|`-b`|notification body|(F,N)|
|`-d`|data-* entry|(F,N)|
|`-f`|forward-to URL|(F,N,S)|
|`-i`|icon|(F,N,R)|
|`-p`|priority|(F,N)|
|`-r`|reply port|(F,N,S)|
|`-s`|source|(F)|
|`-t`|title|(F,N,R)|
|`-u`|uid|(F,N,S,U)|
|`-v`|Enable verbose mode|n/a|
|`-w`|password|(F,N,R)|
|`-x`|x-* header|(F,N)|

<host> can be IP address, host name, or '.' (localhost)
