There is two ways to edit one of your auction.

## First way
You can follow the same process than [HowTo : Buy an auction](./HowTo-:-Buy-an-auction), but in **Step 4**, if the auction is yours, you don't have a button for buy the auction but 2 buttons, one for [**Undo your auction**](./HowTo-:-Edit-an-auction#undo-auction) and the other to [**Renew your auction**](./HowTo-:-Edit-an-auction#renew-auction).

![edit_auction](https://user-images.githubusercontent.com/29657498/52537909-4478dc00-2d6c-11e9-9b7a-3a89b6142f14.gif)

***

## Second way

The second way is by using the **Overview** interface (enchanted book in bottom-left). In this interface you can see all your auctions (In progress, Expired, Canceled, Bought, Sold). When you click on In progress or Expired auction you can [**Undo your auction**](./HowTo-:-Edit-an-auction#undo-auction) or [**Renew your auction**](./HowTo-:-Edit-an-auction#renew-auction).

If you want to undo or renew a group of auction you have to buttons on top of interface.

![edit_auction_overview](https://user-images.githubusercontent.com/29657498/52537956-e993b480-2d6c-11e9-9c5c-1316c9908de7.gif)

***

## Buttons

NB: Undo or Renew with an auction group only applies to the displayed page.

### Undo Auction

When you click on button to undo an auction it remove the auction from sale and add in your inventory the auction item. If it can't add the item in your inventory the auction is not canceled.
In case of cancellation of an auction group, if it doesn't have enough place, it will remove as many auctions as possible.

### Renew Auction

When you click on button to renew an auction it reset the expiration date to value : **today date + [`Options.NumberDaysExpiration`](./Resources-:-config.yml#options)**