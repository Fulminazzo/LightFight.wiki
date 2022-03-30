Welcome to the Commands Wiki page. This is a dedicated section for all the plugin commands. In here you will find any information regarding their functioning and their required arguments. Keep in mind that there is also an in-game [help](#help) command. Under every command you will find its associated permission.

| Commands |
| -------- |
| [ctag](#ctag) |
| [cuntag](#cuntag) |
| [lightfight](#lightfight) |
| [help](#help) |
| [reload](#reload) |
| [set](#set) |
| [toggle](#toggle) |
 
## ctag
#### Permission: **lightfight.tag**
#### Aliases: **[ctag, ltag, lftag, ftag, ct]**
#### Syntax: **/ctag <player>**

The ```/ctag``` displays how much time is left before exiting combat mode. You can check another player time in by using ```/ctag <player-name>``` or get yours by typing no argument. However, keep in mind that you need to add the command in the [whitelisted-commands](https://github.com/Fulminazzo/LightFight/wiki/Configuration#whitelisted-commands) list in order to use it.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/ctag.png" alt="CTag Preview">
</p>

## cuntag
#### Permission: **lightfight.untag**
#### Aliases: **[cuntag, luntag, lfuntag, funtag, cu]**
#### Syntax: **/cuntag <player>**

Allows to manually remove a player from combat tag.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/cuntag.png" alt="CUntag Preview">
</p>

## lightfight
#### Permission: **lightfight.lightfight**
#### Aliases: **[lightfight, lf, lfight, lightf]**
#### Syntax: **/lightfight <subcommand> <arguments>**

The lightfight command is the main command of the plugin. It allows more subcommands that are described below. Remember that for everyone of them you need a permission in order to execute it.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/lightfight.png" alt="LightFight Preview">
</p>
 
### help
#### Permission: **lightfight.help**
#### Aliases: **[help, ?]**
#### Syntax: **/lightfight help <subcommand>**

Displays a list of all the available commands with their associated description. If you specify an argument, you will get help for that specified subcommand.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/help.png" alt="Help Preview">
</p>

### reload
#### Permission: **lightfight.reload**
#### Aliases: **[reload, rl]**
#### Syntax: **/lightfight reload**

Manually reload the plugin configuration files. Remember that the plugin reload is automatic by default and can be disabled using the config [auto-update](https://github.com/Fulminazzo/LightFight/wiki/Configuration#auto-update).

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/reload.png" alt="Reload Preview">
</p>

### set
#### Permission: **lightfight.set**
#### Aliases: **[set]**
#### Syntax: **/lightfight set <entry> <value>**

```set``` is a special command that allows you to automatically update and modify entries in the [config.yml](https://github.com/Fulminazzo/LightFight/wiki/Configuration) file. The plugin will help you by suggesting all the possible values for the specified key. If the entry is a list, for example [ignored-worlds](https://github.com/Fulminazzo/LightFight/wiki/Configuration#ignored-worlds), you can add or remove values by using the command ```/lightfight set ignored.worlds **<world-name>**```. It will automatically add or remove, if it is already removed or added.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/set.png" alt="Set Preview">
</p>


### toggle
#### Permission: **lightfight.toggle**
#### Aliases: **[toggle]**
#### Syntax: **/lightfight toggle <mode> <player>**

The ```toggle``` subcommand allows to enable or disable a mode for a specific target. The available modes are "pvp", "pve" and "timer" which respectively toggle PvP, PvE and the Timer Message. Check the [config.yml](https://github.com/Fulminazzo/LightFight/wiki/Configuration) to change preferences regarding the PvP and PvE modes.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/toggle.png" alt="Toggle Preview">
</p>