## Step 1
First, to create a shop you need a sign.

You have to place this sign on any block and write on the first line `globalshop`.

> NB : You can define yourself the first line to use to create globalshop in config.yml with variable [`Sign.Appearance.GlobalShop.FirstLineToCreate`](./Resources-:-config.yml#sign)

By default, shops can be created in all worlds. If you want to restrict the worlds, see [Config:Shop-Worlds](./Resources-:-config.yml#shop-worlds)

***

## Step 2
After editing the sign an interface opens. In this interface you can select the block that you want to link with the sign. You can link a block that is in a radius of one block around the sign.\
All blocks that can be used as link block is define in config.yml in variable [`AllowedLinkBlock`](./Resources-:-config.yml#shop-link-block).

With this link block, you will be able to open the shop by clicking on this block in the same way as if you had clicked on the sign.\
![select_shop_type](https://user-images.githubusercontent.com/29657498/52169705-31975380-273d-11e9-87d1-00042f876259.png)

On the enderchest at the bottom of the interface you will find all the informations about the current shop.\
![current_shop](https://user-images.githubusercontent.com/29657498/52169714-555a9980-273d-11e9-959a-e4949bc4f24e.png)

***

## Step 3
After clicking on the button **Validate**, a second and last interface before the shop creation opens. 

In this interface you have a list of enderchest that represent existing other shops, you can choose to assign the shop that you are creating to an other existing shop by clicking on it. They will be linked by a group name and all their auctions will be shared.\
![link_with_other_shop](https://user-images.githubusercontent.com/29657498/52169704-30febd00-273d-11e9-8ae7-80c03feffc01.png)

By default a group name is randomly generated for the shop, you can choose to change it by clicking on the button **Edit Group Name**. It will open your chat and you will be able to write the name that you want.\
![edit_group_name](https://user-images.githubusercontent.com/29657498/52169706-36f49e00-273d-11e9-8206-2dc19a90164f.png)
