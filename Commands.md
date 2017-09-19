# PerWorldResourcePack Command Reference

## Index
1. [Introduction](#introduction)
1. [Help Command](#help-command)
1. [Clear Command](#clear-command)
1. [Debug Command](#debug-command)
1. [Set Command](#set-command)

[↑ Back to Top ↑](#wiki-top)

## Introduction

#### OPs

Server OPs are granted all permissions (`perworldresourcepack.*`)

#### Optional vs. Required Parameters
Items inside angle brackets (`<>`) are __OPTIONAL__

[Back to Top](#wiki-top)

## Help Command
#### Description:
Displays usage tips.
#### Usage:
`/pwrp help`
#### Aliases:
`/perworldresourcepack help`   
#### Permission:
`perworldresourcepack.help` (granted by default)

[Back to Top](#wiki-top)

## Clear Command
#### Description:
Clears resource pack for \<world\> reverting it to default
#### Usage:
`/pwrp clear`
#### Example:
`/pwrp clear world`
#### Aliases:
`/perworldresourcepack clear`   
#### Permission:
`perworldresourcepack.clear`

[Back to Top](#wiki-top)

## Debug Command
#### Description:
Toggle debug mode on and off
#### Usage:
`/pwrp debug <true|false>`
#### Example:
`/pwrp debug true`
#### Aliases:
`/perworldresourcepack debug <true|false>`   
#### Permission:
`perworldresourcepack.debug`
#### Details:
When debug mode is enabled you will see verbose entries in the server console. These include actions taken and status reports. For example the command `/pwrp set world https://example.com/texturepack.zip` prints:

```
SavageCore issued server command: /pwrp set world https://example.com/texturepack.zip
[16:20:00 INFO]: [PerWorldResourcePack] Set world (world) to https://example.com/texturepack.zip
[16:20:00 INFO]: [PerWorldResourcePack] ACCEPTED
[16:20:00 INFO]: [PerWorldResourcePack] SUCCESSFULLY_LOADED
```

Possible values for second line are `ACCEPTED` `DECLINED` and the third line `FAILED_DOWNLOAD` `SUCCESSFULLY_LOADED`

[Back to Top](#wiki-top)

## Set Command
#### Description:
The set command is a multi command and it takes two options as the second parameter. They are `default` and `world`.
You must set the default resource pack before the plugin will function. Looking for a way to generate the default games textures? Try my [program](https://github.com/SavageCore/extract-resource-pack).
#### Usage:
`/pwrp set default url`

`/pwrp set world url <world_name>`
#### Example:
`/pwrp set world https://example.com/ocd.zip redstone`
#### Aliases:
`/perworldresourcepack set default url`

`/perworldresourcepack set world url <world_name>`
#### Permissions:
`perworldresourcepack.set.default`

`perworldresourcepack.set.world.*`

`perworldresourcepack.set.world.world_name`

You can either set access to all worlds `perworldresourcepack.set.world.*` or set access on a per world basis `perworldresourcepack.set.world.world_name`. If your permission plugin provides it you can also negate access per world.
#### Details:
When setting (and if the user is in the same world) the resource pack will update. Any other users in the affected world(s) need to re-log or switch worlds to update.

[Back to Top](#wiki-top)