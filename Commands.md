**NB:** if `PlayerOnly` is set to false the console can execute this command else only player can execute it.

## Auto Completion
All commands support chat auto completion.
It is supported for command name but also for parameters like shop group name of physical shop position.

![autocomplete](https://user-images.githubusercontent.com/29657498/52164557-95952a00-26f3-11e9-91fb-c9225fcf7df6.png)

***

## Command: Help

Command: `/globalmarketchest help`\
Permissions: `globalmarketchest.commands`\
PlayerOnly: false

> This command shows the help of all commands. Its content adapts to player's permissions, it will display only commands available to the player.

![help](https://user-images.githubusercontent.com/29657498/52164628-98444f00-26f4-11e9-8da6-b421ad1af8b8.png)

***

## Command: Version

Command: `/globalmarketchest version`\
Permissions: `globalmarketchest.commands`\
PlayerOnly: false

> This command shows the plugin version.

***

## Command: Open

Command: `/globalmarketchest open <shop>`\
Permission: `globalmarketchest.commands.open`\
PlayerOnly: true

> This command opens a shop with its shop group name specified in parameters. It executes the same actions as if you had clicked on the sign.

***

## Command: Open (For admin)

Command: `/globalmarketchest open <shop> [player]`\
Permission: `globalmarketchest.admin.commands.open`\
PlayerOnly: false

> This command opens a shop with its shop group name specified in parameters and the name of the player on which the shop must be opened. It executes the same actions as if the selected player had clicked on the sign.

***

## Command: Close (For admin)

Command: `/globalmarketchest close <player>`\
Permission: `globalmarketchest.admin.commands.close`\
PlayerOnly: false

> If the selected player in parameter has a shop opened, this command will close the GUI.

***

## Command: List

Command: `/globalmarketchest list`\
Permission: `globalmarketchest.commands.list`\
PlayerOnly: false

> This command list all globalshop that exist. It will list only shop group name. If you want to list physical shops attached to a shop group name use commande `/globalmarketchest list detail <shop>`

If you have the permission to use command `/globalmarketchest open <shop>`, you will have a clickable text **[ Open ]** that will execute the command to open the shop. If you don't have the permission the text will not be present. 
![list_see_open](https://user-images.githubusercontent.com/29657498/52166632-16fab580-2710-11e9-852e-dfbe5fbdd13b.png)

If you have the permission to use command `/globalmarketchest list detail <shop>`, you will have a clickable text **[ Detail ]** that will execute the command to see shop details. If you don't have the permission the text will not be present. 
![list_see_detail](https://user-images.githubusercontent.com/29657498/52166630-13672e80-2710-11e9-81e1-c2ffe16602c7.png)

***

## Command: List Detail

Command: `/globalmarketchest list detail <shop>`\
Permission: `globalmarketchest.commands.list.detail`\
PlayerOnly: false

> This command list all physical shop attached to a shop group name. In command `<shop>` is the shop group name.

As for command `/globalmarketchest list`, this command provide clickable text.
If you have the permission to use command `/globalmarketchest open <shop>`, you will have a clickable text with the shop group name (here in blue) that will execute the command to open the shop. If you don't have the permission the text will not be present.
![list_open](https://user-images.githubusercontent.com/29657498/52166629-1104d480-2710-11e9-82ca-40d92db14d79.png)

If you have the permission to use command `/globalmarketchest list tp <shop> <position>`, you will have a clickable text **[ Teleport ]** that will execute the command to teleport to physical shop. If you don't have the permission the text will not be present.
![list_detail_tp](https://user-images.githubusercontent.com/29657498/52166628-0e09e400-2710-11e9-87ef-7e35bfc8e3ca.png)

***

## Command: List TP

Command: `/globalmarketchest list tp <shop> <position>`\
Permission: `globalmarketchest.commands.list.tp`\
PlayerOnly: true

> This command teleports the player to the physical shop selected with shop group name and position provide in parameters.

**Parameters :**
* <shop> - This parameter is the shop group name, you can obtain it with command `/globalmarketchest list`
* <position> - This parameter is the physical shop position, you can obtain it with command `globalmarketchest list detail <shop>`. This parameter must be formatted like that : `<world_name>,<x>,<y>,<z>`

_Exemple :_ `/globalmarketchest list tp Shop_hcUJy monde,219,71,-54`

***

## Command: Fix Auctions (For admin)

Command: `/globalmarketchest fix auctions [active | all]`\
Permission: `globalmarketchest.admin.commands.fix`\
PlayerOnly: false

> When you change version of minecraft (ex: from 1.13 to 1.14) itemMeta of items can change and cause to display same items inside two groups on interface.\
> This command fix this issue by converting all auctions to current minecraft version


**Parameter :**
* active : Only auction in progress or expired are updated
* all : All auctions are updated even auctions inside history