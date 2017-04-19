
# Overview

SNP31send is a command-line tool that uses SNP 3.1 to talk to Snarl.

SNP31send is a .net application so can only be used on Windows.  For non-Windows systems, use pySNP31send instead - the options and features are the same.

# Usage

`SNP31send <host> <port> [options...]`

`<host>` and `<port>` must be supplied.  `<host>` can be an IP address, host name, or `'.'` which translates to `localhost`.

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
|`-a`|Application Id|(R,N)|
|`-b`|Notification body|(F,N)|
|`-d`|`data-*` entry|(F,N)|
|`-f`|`forward-to` URL|(F,N,S)|
|`-i`|Icon|(F,N,R)|
|`-p`|Priority|(F,N)|
|`-r`|Reply port|(F,N,S)|
|`-s`|Source|(F)|
|`-t`|Title|(F,N,R)|
|`-u`|Uid|(F,N,S,U)|
|`-v`|Enable verbose mode|n/a|
|`-w`|Password|(F,N,R)|
|`-x`|`x-*` header|(F,N)|

# Examples

## Registering


## Notifying


## Forwarding


## Subscribing and unsubscribing






