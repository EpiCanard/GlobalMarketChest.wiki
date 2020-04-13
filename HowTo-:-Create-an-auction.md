**Needed**\
To create an auction the player must have the permission [`globalmarketchest.globalshop.createauction`](./Permissions#global-shop-permissions)\
And your number of active auctions must be lower than the configuration variable [`Options.MaxAuctionByPlayer`](./Resources-:-config.yml#options).

## Step 1
First you need to open the shop by clicking on sign or linked block or by using the command [`/globalmarketchest open \<shop>`](./Commands#command-open)

After opening the shop, if you have the correct permission(above), you have a nether star on the bottom right with title **Create auction**, just click on it to open the next interface.

***

## Step 2
In this next interface you need to drop the item that you want to sell with **SHIFT + Left Click** or drag and drop the item into the empty space of the interface.

After item is set you will have 4 buttons on which you can (or not) clicked on it.

### Max in one

This feature can be disable with config variable [`Options.EnbableMaxInOne`](./Resources-:-config.yml#options)

This button allow to set all items of same kind of dropped item inside your inventory in this auction. With this feature you can sell more than 64 items.

> _Example: You dropped 31 Stone in the shop and you have 98 Stone in your inventory. When you will click on this button the 98 Stone will be put inside the auction._


### Max repeat

This feature can be disable with config variable [`Options.EnbableMaxRepeat`](./Resources-:-config.yml#options)

This button allow to repeat the current auction as many as possible.

>_Example: You dropped 33 Stone and you have 98 Stone in your inventory. When you will click on this button, it will create 2 auctions of 33 items._\
In this last example, if you have already 49 active auctions you will can create only one auction to not exceed limit of 50 auctions.


### Repeat one by one

This feature can be disable with config variable [`Options.EnableRepeatOneByOne`](./Resources-:-config.yml#options)

You will have two buttons one above the other (button + and -), it allow to repeat the current auction the number of time you want.

>_Example: You dropped 33 Stone and you have 168 Stone in your inventory. When you will click two times on button +, it will create 3 auctions of 33 items._\
In this last example, if you have already 49 active auctions you will can create only one auction to not exceed limit of 50 auctions.

Here again you have a nether star on the bottom right of the interface to validate your choice and go to the next interface.

***

## Step 3

In this next interface, you can choose the price you want to set for your auction.\
The price is defined for one item.\
In the interface you have two lines of price range that can be configured in variable [`Price.Ranges`](./Resources-:-config.yml#price-config).

You have also a button to reset the price to zero.

The default price is set in configuration variable [`Options.DefaultPrice`](./Resources-:-config.yml#options).

On the interface, a recommended price is displayed, it is calculated from the auctions created / sold in the last 30 days.
You can change this number of days with configuration variable [`Options.AdvicePriceDays`](./Resources-:-config.yml#options).

When you set you price you can click on the bottom right nether star to finally create your auction this time for good. You will be redirected to home interface and a message will notify you if the auction is well created or not.

### Example
![create_auction](https://user-images.githubusercontent.com/29657498/52538701-fcf74d80-2d75-11e9-972b-de74812f337b.gif)
