Here is describe all permissions used inside GlobalMarketChest plugin.


**Global permission :**
```YAML
# Can use all plugin features
globalmarketchest.*
```

## Global Shop permissions

In this section you will find all permissions for globalshop actions (create/open shop, buy/sell auctions).

### Generic permissions

These permissions will apply to every shop.

```YAML
# Can create or use a globalshop
globalmarketchest.globalshop.*

# Can create a globalshop
globalmarketchest.globalshop.createshop

# Can open shop
globalmarketchest.globalshop.openshop

# Can create an auction
globalmarketchest.globalshop.createauction

# Can create buy an auction
globalmarketchest.globalshop.buyauction
```

### Per shop permissions

These permissions will apply only to one shop. Keep in mind that generic permissions will always have an higher rank.

```YAML
# Can open shop
globalmarketchest.globalshop.<shop_GroupName>.openshop

# Can create an auction
globalmarketchest.globalshop.<shop_GroupName>.createauction

# Can create buy an auction
globalmarketchest.globalshop.<shop_GroupName>.buyauction
```
For example: `globalmarketchest.globalshop.Shop_JqeMw.createauction`

## Permissions for commands

In this section you will find all permissions for commands (open/list shops, tp to them).

```YAML
# Can use all commands and shops
globalmarketchest.commands.*

# Can reload the plugin
globalmarketchest.commands.reload

# Can open a shop with command
globalmarketchest.commands.open

# Can list all shops with command
globalmarketchest.commands.list.*

# Can be teleport to a specific shop
globalmarketchest.commands.list.tp

# Can see all shop position for a group of shop
globalmarketchest.commands.list.detail

```

## Admin permissions

In this section you will find all permissions for admin features.

```YAML
# Can use all admin features
globalmarketchest.admin.*

# Can use admin features for shops
globalmarketchest.admin.shops.*

# Can delete any shop
globalmarketchest.admin.shops.deleteshop

# Can remove player auction
globalmarketchest.admin.shops.removeauction

# Can see auctions of a player
globalmarketchest.admin.shops.seeauctions

# Can use all admin commands
globalmarketchest.admin.commands.*

# Can open a shop for another player
globalmarketchest.admin.commands.open

# Can close the interface of another player
globalmarketchest.admin.commands.close

# Can use fix command
globalmarketchest.admin.commands.fix

# Display a message on login if there is a new version of GMC available
globalmarketchest.admin.newversion
```
