# Introduction

SNP 2 builds on SNP 1 by introducing a much easier request structure, dropping the need for awkward separator characters and introducing a more familiar URI-style approach.  Additionally, SNP 2 provides full access to the Snarl raw API (albeit with some limitations - see later in this document) making it - unlike SNP 1 - relatively future-proof.

> While superseded by later versions of SNP, SNP 2 is not considered deprecated.  No further development on the protocol is planned, however as the protocol allows access to the raw Snarl API, future additions to the Snarl API will usually automatically be available in SNP 2.


## Message Structure
Two types of message are defined: _Request_ and _Response_.

### Request
A valid SNP 2request must contain the _header_, a _command_, and the _terminating character_, as follows:

`snp://{command}[?key=value&key=value&key=value]\r`

#### Header
Always `snp://`

#### Command
Any valid [Snarl API](Snarl-API-Reference) command (see limitations below)

#### Terminating Character
Always `\r` (ASCII character 13)

If a command requires additional arguments, they must follow

Arguments may be included, but are dependant on the `command` issued.  Each argument must contain a _key_ and _value_; valueless keys are not permitted.  Case is also important.  Other than that, each SNP 2 request follows the standard [Snarl API format](Snarl-API-Reference).

#### Example

`snp://register?app-sig=foo&app-title=Bar\r`

### Response
A SNP 2 response is a single line of information separated by forward slashes:

`SNP/{version>}/{status code}/{status text}[/<data>]`

`Version` is the latest version of SNP 2 supported by the Snarl instance that communications are taking place with.  Communications with Snarl typically take place using an agreed protocol on an agreed port – there is currently no concept of a client being able to ‘version up’ - hence a client can determine what version of SNP is available on a certain port by issuing the `version` command, which will return a version-specific SNP error message.

#### Example Response

`SNP/2.0/0/OK/464`



Further Reading

Limitations

SNP2 does not support subscriptions or notification forwarding.  Attempting to issue a [subscribe] request will result in an error – typically BadCommand, although this may vary depending on individual implementation.

SNP/HTTP

SNP/HTTP is a variation of SNP 2 that can be used via a web browser.  The syntax is the same, however the snp:// prefix is replaced with the traditional http:// prefix, as follows:

http://localhost/notify?title=Hello, world!
Note that while SNP/HTTP defaults to port 80, the port can usually be changed – again, this depends on individual implementation.

Unlike SNP 2.0, SNP/HTTP is not deprecated and development on it continues.