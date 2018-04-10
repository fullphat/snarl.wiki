> ![Info](http://fullphat.net/docs/icons/info.png) _This documentation applies to Snarl R5.0 Beta 6 and later; some parts applies to Snarl R5.0 Beta 8 and later._

## Introduction

> ![Info](http://fullphat.net/docs/icons/info.png) _This document is primarily aimed at system administrators in corporate or educational environments who wish to control access to a large number of instances of Snarl running on multiple computers within a single network._

Snarl provides system administrators with granular control over how local installations can be configured and secured against unauthorised change.  Individual installations of Snarl can be controlled via a small number of centrally-located configuration files stored on a web server or file share.  These servers will typically be within the same corporate environment, but - in the case of the web server - it need not be.


## Overview

* At startup, Snarl wll look for a local redirection file in its working directory
* If this file exists, the following sequence of events takes place:

  1. Snarl will try to load the SysAdmin file pointed to by the `url` entry in the `targets` section
  1. If this doesn't work, Snarl will try to load the SysAdmin file point to by the `path` entry of the `targets` section
  1. If this doesn't work, Snarl will look for a file called `sysadmin.json` in the working directory

Using remote configuration files is preferred as:

* They are easier to maintain
* They are, by nature, not modifiable by the end user
* They allow the option of providing different configurations to different groups of users



## The Configuration Files

### Local Redirection File

#### Metrics

|Metric|Description|
|---|---|
|Name|Must be called `redirect.rc`|
|Location|Must be in the same folder as `Snarl.exe`|
|Format|[Windows 'ini' style](https://en.wikipedia.org/wiki/INI_file)|
|Purpose|Used to redirect the local Snarl to use a remote SysAdmin file|

#### Settings

|Name|Type|Description|
|---|---|---|
|`url`|string|fully qualified URL to the SysAdmin file to use.|
|`path`|string|UNC or mapped drive path to the SysAdmin file to use.|


#### Examples

The following points Snarl to download and use `sysadmin.json` from `cs20.ecorp.us/personnell/`
```
[targets]
url=http://cs20.ecorp.us/personnell/sysadmin.json
```

The following directs Snarl to `test_users.json` on a local fileserver:

```
[targets]
path=k:\admin\groups\test_users.json
```

#### Notes

* Must be in a standard 'INI' format
* Must have a single section called `[targets]`
* To avoid user interference with `redirect.rc`, administrators should ensure that users only have read access to this file on their computer.


### SysAdmin file
This file includes the features of Snarl that are to be restricted, and can also direct Snarl to load a specific configuration file from an alternative location.

It can either be located on a remote webserver or it can be included in the same folder as Snarl itself.  If it's located in the same folder as Snarl it _must_ be called `sysadmin.json`.

#### Metrics

|Metric|Description|
|---|---|
|Name|Can be anything|
|Location|Can be on any accessible web server or file share|
|Format|[JSON](https://en.wikipedia.org/wiki/JSON)|
|Purpose|Used to restrict the features the user has access to|

#### Settings


|Name|Type|Description|
|---|---|---|
|`HideIcon`|`bool`|Controls whether the Snarl icon is displayed in the System Tray.|
|`InhibitPrefs`|`bool`|Controls whether the Snarl management server can be accessed from the menu|
|`InhibitMenu`|`bool`|Controls whether or not the menu appears when the user right-clicks on the Snarl System Tray icon|
|`InhibitQuit`|`bool`|Controls whether or not Snarl can be stopped by the user. Enabling this option will prevent the user from closing Snarl via the System Tray Menu and most other methods but it does not protect the Snarl.exe process from being terminated via, for example, Task Manager.|
|`InhibitConsole`|`bool`|Controls whether or not the Snarl console can be accessed.|

|`InhibitDeletingRegistrations `|`bool`|Controls whether or not application registrations can be deleted.|
|`InhibitAddingNetworkItems `|`bool`|Controls whether or not new network items can be added.|
|`InhibitDeletingNetworkItems `|`bool`|Controls whether or not network items can be deleted.|
|`InhibitAddingRules `|`bool`|Controls whether or not new rules can be added.|
|`InhibitDeletingRules `|`bool`|Controls whether or not rules can be deleted.|

|`HideNetworkPage`|`bool`|Controls whether or not the Network page is visible.|
|`HideServicesPage`|`bool`|Controls whether or not the Services page is visible.|
|`HideRulesPage`|`bool`|Controls whether or not the Rules page is visible.|
|`HideAppsPage`|`bool`|Controls whether or not the Apps page is visible.|
|`HideSecurityPage`|`bool`|Controls whether or not the Security page is visible.|

|`ConfigurationFileUrl`|`string`|Used to direct Snarl to load its configuration from a specific URL.|
|`ConfigurationFilePath`|`string`|Used to direct Snarl to load its configuration from a specific path.|

Some points to note:

* If a setting isn't provided, it's assumed to be `False` or `""`
* Setting an entry to `False` does not forcibly disable the restriction

## Example Configuration File

```json
{
  "HideIcon": false,
  "InhibitPrefs": true,
}
```

## Worked Example

To try this out, do the following:

* Ensure Snarl is not running
* Create a text file called `sysadmin.json` in the same folder as Snarl
* Paste the following into the file and save it:

```      
{
  "HideIcon": false,
  "InhibitPrefs": true,
}
```

* Launch Snarl
* Right-click Snarl's tray icon - you should see access to Snarl's preferences is blocked