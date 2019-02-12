![banner](https://user-images.githubusercontent.com/29657498/52167675-07369d80-271f-11e9-86ff-362db527f854.png)

GlobalMarketChest is a spigot plugin that allow to create easily global shops to sell and buy auctions. You interact with the plugin through Chest interfaces.

## Dependencies

To work you will need the plugin **Vault** to handle the economy.

While there is no other storage system you will also need **MySQL**.

## Features

 - User friendly shop interfaces
 - A unique place to sell/buy items and improve interaction between players
 - Easy process to create / buy auction
 - Advanced feature to repeat your auction as many as possible
 - Advanced feature to put all similar items of your inventory  in your auction (you can go higher than 64 items)
 - Paginator to see auctions 27 by 27
 - Smart sorting system to see first cheapest auctions and than oldest
 - Easy price selector
 - Advanced categ
 - High configurability
   - All items composing interfaces can be changed (item used, title and lore)
   - Language can easily configured
   - Categories totally configurable (display item, title, position, items contains, GroupLevels)

**Technical features :**

- Highly configurable interfaces through config file
- Interface loader that auto adapt to available interfaces

## Installation

1. Download the file **GlobalMarketChest.jar**
2. Add the file in the folder **plugins** of your server.
3. Launch your server, it will generate all necessary configuration files in **plugins/GlobalMarketChest**. The plugin will disable from itself because your database is not configured.
4. In file **plugins/GlobalMarketChest/config.yml** change the database informations in variable **Database**. See [wiki](https://github.com/EpiCanard/GlobalMarketChest/wiki/resources-:-config.yml#database).
5. Reload the plugin or server
6. If your database informations are correct, the plugin should now work :) If it's not the case don't hesitate to come on Discord ([https://discord.gg/UuGAcCa](https://discord.gg/UuGAcCa)) to ask for help.

## Documentation

You can find all information that you need to use and configure this plugin in the [wiki](https://github.com/EpiCanard/GlobalMarketChest/wiki).

## Contributing

If you find a bug or want to make a suggestion to improve the plugin please open an [issue](https://github.com/EpiCanard/GlobalMarketChest/issues) on GitHub.

If you want to participate to development of this plugin, fork the GitHub, make your modifications and open a Pull Request.

## Links

GitHub: [https://github.com/EpiCanard/GlobalMarketChest](https://github.com/EpiCanard/GlobalMarketChest)

Discord: [https://discord.gg/UuGAcCa](https://discord.gg/UuGAcCa)

## Server using GlobalMarketChest

- Freebuild.fr - play.freebuild.fr [website](https://freebuild.fr)

If you are using GlobalMarketChest on your server and  your server is public you can add a comment with your server name and I.

## Thanks

I would like to thanks the server Freebuild.fr that helps me during development of this plugin.

I would like to thanks the player Icodak that make the logo of this plugin.
