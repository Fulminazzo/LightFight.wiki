This is the Configuration Page of LightFight. In here you will any information regarding the plugin config.yml entries and its features. It is advised to read this guide carefully in order to better understand how to properly set the values for the plugin. Alternatively, every key is commented to remind you of what it does and how to eventually change it.
You can change every option in this page with the ingame command [/lightfight set](https://github.com/Fulminazzo/LightFight/wiki/Commands#set)

| Options |
| ------- |
| [auto-update](#auto-update) |
| [player-ct](#player-ct) |
| [entity-ct](#entity-ct) |
| [entity-whitelist](#entity-whitelist) |
| [pvp-backwards](#pvp-backwards) |
| [pve-backwards](#pve-backwards) |
| [untag-player-on-death](#untag-player-on-death) |
| [auto-respawn](#auto-respawn) |
| [timer](#timer) |
| [kill-on-quit](#kill-on-quit) |
| [kill-on-kick](#kill-on-kick) |
| [grace](#grace) |
| [grace-period](#grace-period) |
| [grace-pvp](#grace-pvp) |
| [grace-pve](#grace-pve) |
| [grace-prevent-pvp](#grace-prevent-pvp) |
| [grace-prevent-pve](#grace-prevent-pve) |
| [grace-deny-on-pvp](#grace-deny-on-pvp) |
| [grace-deny-on-pve](#grace-deny-on-pve) |
| [ignored-worlds](#ignored-worlds) |
| [ignore-fishing-rod](#ignore-fishing-rod) |
| [ignore-creative](#ignore-creative) |
| [block-fly](#block-fly) |
| [enable](#enable) |
| [enable-chat](#chat) |
| [enable-gamemode](#gamemode) |
| [enable-inventory](#inventory) |
| [enable-drop](#drop) |
| [enable-teleport](#teleport) |
| [enable-enderpearls](#enderpearls) |
| [barriers](#barriers) |
| [barrier-type](#barrier-type) |
| [barrier-block](#barrier-block) |
| [barrier-radius](#barrier-radius) |
| [timer-message](#timer-message) |
| [bossbar-color](#bossbar-color) |
| [broadcast-message](#broadcast-message) |
| [glow-enabled](#glow-enabled) |
| [glow-color](#glow-color) |
| [whitelisted-commands](#whitelisted-commands) |
| [potions](#potions) |
| [ignored-projectiles](#ignored-projectiles) |
 
## auto-update
The plugin will automatically update all of its configuration files periodically. If you do not like this behaviour, you can disable it by setting this value to  ```false```. The reload can be done manually using the command [/lightfight reload](https://github.com/Fulminazzo/LightFight/wiki/Commands#lightfight-reload).

## player-ct
This value enables or disables the combat tag for the players. If it is set to  ```false```, hitting a player will **NOT** put the hitters and the hitted in combat.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/player-ct.png" alt="Player CT Preview">
</p>

## entity-ct
Just like [player-ct](#player-ct), setting this value to false will disable the combat tag for entities (that are not players).

## entity-whitelist
The [entity-whitelist](#entity-whitelist) is a list of Minecraft entities that will be ignored by the plugin if [entity-ct](#entity-ct) is enabled. You can check out a list of all the entities [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).
For example, if the word "Skeleton" is added, a player hit by a Skeleton will not be put in command.

## pvp-backwards
The plugin offers the ability to enable or disable a player's PvP mode. By setting this option to 
 ```true```, the user who disabled her/his PvP will not be able to hit other players, unless they turn it on again.

## pve-backwards
This option has the same functionality of [pvp-backwards](#pvp-backwards), but only extended to general entities (not players).

## untag-player-on-death
Setting the value of this key to  ```true``` means that when everybody that were hitting a player run away or get killed, the player wil be put out of combat and will be safe to logout.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/untag-player-on-death.png" alt="Untag Player on Death Preview">
</p>

## auto-respawn
Self-explanatory: when the player dies, she/he will be automatically respawned.

## timer
The time (in seconds) that the combat tag should last before the player is safe again. Hitting again another player will reset the timer.

## kill-on-quit
If a player in combat tries to log off while this option is set to true, she/he will be killed and her/his death will count as a kill by one of the hitters.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/kill-on-quit.png" alt="Kill on Quit Preview">
</p>

## kill-on-kick
Just like [kill-on-quit](#kill-on-quit), but handles the "kick" part. You can enable the quit and disable the kick so that a user will be killed only when she/he logs off autonomously.

## grace
The following are all grace section. "Grace" is a status where the player that logged on for the first time in the server will be safe from any kind of PvP and PvE activities (See below for more).

### period
The time (in minutes) that the grace should last. This will be calculated according to the player's first login in the server and not the first activation of the plugin.

### pvp
Setting this value to  ```true```  will keep the player safe from other users trying to attack her/him.

### pve
Similar to [pvp](#pvp), but for all the other Minecraft entities.

### prevent-pvp
If [prevent-pvp](#prevent-pvp) is turned on, the user will **NOT** be able to hit any user until she/his out of the grace status.
**Conficts with [deny-on-pvp](#deny-on-pvp)**

### prevent-pve
Similarly to [prevent-pvp](#prevent-pvp), enabling this option will prevent the user from attacking any kind of mob.
**Conficts with [deny-on-pve](#deny-on-pve)**

### deny-on-pvp
If the user tries to attack a player while [deny-on-pvp](#deny-on-pvp) is enabled, she/he will lose her/his grace status prematurely.
**Only works if [prevent-pvp](#prevent-pvp) is disabled!**

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/grace-deny-on-pvp.png" alt="Grace Deny on PvP Preview">
</p>

### deny-on-pve
Similar to [deny-on-pvp](#deny-on-pvp), but extended to all the Minecraft entities.
**Only works if [prevent-pve](#prevent-pve) is disabled!**

## ignored-worlds
In here you can specify a list of all the ignored worlds. If the player is hit or hits and she/he is in one of these worlds, they will not be put in combat mode.

## ignore-fishing-rod
If set to  ```false```, when the user tries to pull towards herself/himself another entity (or player), they will be both tagged.

## ignore-creative
If this option is disabled, even players in Creative Gamemode will be put in combat when hitting someone.

## block-fly
By setting this setting to  ```true```, if the player attacks or gets attacked while they are flying, they will lose their ability to fly, and they will only get it back out of combat. Of course, if the player did not have permissions to fly before, they will not get it after.

## enable
The [enable](#enable) section contains a list of many options that enable or disable some part of the gameplay during the combat tag status.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/enable.png" alt="Enable Preview">
</p>

### chat
If it is disabled, a player in combat will not be able to chat.

### gamemode
If it is disabled, a player in combat will not be able to change Gamemode.

### inventory
If it is disabled, a player in combat will not be able to open their inventory.

### drop
If it is disabled, a player in combat will not be able to drop items.

### teleport
If it is disabled, a player in combat will not be able to teleport (or be teleported). Commands such as /spawn, /tp... will **NOT** work.

### enderpearls
If it is disabled, a player in combat will not be able to teleport using Enderpearls.

## barriers
LightFight is compatible with WorldGuard and more specifically with the flag "pvp". If a player is in combat and this option is active, she/he will not be able to enter a pvp deny zone.

## barrier-type
In here you can specify how you want to push back the player that tries to enter a "pvp deny" zone. There are three available options:
- ```BLOCK```: places blocks in the zone walls;
- ```KNOCKBACK```: knocks back the player that tries to enter;
- ```NONE```: prevents the player to access that area.

## barrier-block
If [barrier-type](#barrier-type) is set to  ```BLOCK```, here you can specify which block. Keep in mind that some blocks (like RED_STAINED_GLASS) will not be available in some versions.


## barrier-radius
If [barrier-type](#barrier-type) is set to  ```BLOCK```, here you can specify the radius of the wall.

## timer-message
Specify how to display the timer message in game. There are four available options:
- ```ACTIONBAR```: displays an ActionBar right above the player's hotbar;
- ```PROGRESS```: displays a progress right above the player's hotbar (check [messages.yml](https://github.com/Fulminazzo/LightFight/wiki/Messages) to edit the Progress characters);
- ```BOSSBAR```: displays a BossBar in the upper side of the screen;
- ```NONE```: do not display anything.

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/timer-message.png" alt="Timer Message Preview">
</p>

## bossbar-color
Choose the BossBar [timer-message](#timer-message) color. You can check a full list of BossBar Colors [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html).
**This option will only work if you are in 1.9 or above and the option [timer-message](#timer-message) is set to  ```BOSSBAR```.**

## broadcast-message
Similarly to [timer-message](#timer-message), in here you can specify how you want to tell the server when a player entered combat mode. There are four entries:
- ```ACTIONBAR```: displays an ActionBar right above the player's hotbar;
- ```BOSSBAR```: displays a BossBar in the upper side of the screen;
- ```MESSAGE```: displays a message in chat;
- ```NONE```: do not display anything.

## glow-enabled
If this option is enabled, when a player gets hit by another user, they will both receive a glow effect. _This is only supported on 1.9 and above._

## glow-color
Specify the color of the glow effect. You can check a full list of available colors [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html).
**[glow-color](#glow-color) will only work if [glow-enabled](#glow-enabled) is set to  ```true```.**

<p align="center">
    <img src="https://github.com/Fulminazzo/LightFight/blob/main/images/glow-color.png" alt="Glow Color Preview">
</p>

## whitelisted-commands
By default the plugin blocks every command issued while the user is in combat mode. However, in here you can specify the commands that should be allowed. Keep in mind that specifying a command alias will also work, since the plugin tries to get every command from the server with every alias.

## potions
In here you can specify a list of all the potions that should be **disabled** when the player enters the combat mode. You can see a full list of potions [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html).

## ignored-projectiles
Adding a projectile type to this list will prevent it from putting a player in combat mode. You can check a list of all the available projectiles (and entities) [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).