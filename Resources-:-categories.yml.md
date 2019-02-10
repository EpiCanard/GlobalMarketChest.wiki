# Categories

When using globalshop, in the main interface you have a list of categories to group items.

By default this categories are inspired from minecraft creative tabs, but these categories can totally be customised (added / edited / removed).

All categories used for globalshop are defined in file `categories.yml`.

## Category configuration

Each category has a configuration template describe below that allow to customize each category as you want.

You can have an item in more than one category if you want.


```YAML
# Category name
Tools:
  # Name displayed in interface
  DisplayName: "Tools"
  # Item used as icon for this category
  DisplayItem: minecraft:iron_axe
  # Number of group levels to use (There is 3 levels max)
  GroupLevels: 3
  # Position where place the category,
  # The position must be between 0 and 53 included
  Position: 30
  # Define if the category is enable, if set to false this category will not be used
  # This variable is optional (default: true)
  IsActive: true
  # Items to include inside this category
  Items:
    - minecraft:clock
    - minecraft:compass
    - minecraft:diamond_axe
    - minecraft:diamond_hoe
    - minecraft:diamond_pickaxe
    - minecraft:diamond_shovel
    - minecraft:fishing_rod
    - minecraft:flint_and_steel
    - minecraft:golden_axe
    - minecraft:golden_hoe
    - minecraft:golden_pickaxe
    - minecraft:golden_shovel
    - minecraft:iron_axe
    - minecraft:iron_hoe
    - minecraft:iron_pickaxe
    - minecraft:iron_shovel
    - minecraft:lead
    - minecraft:name_tag
    - minecraft:shears
    - minecraft:stone_axe
    - minecraft:stone_hoe
    - minecraft:stone_pickaxe
    - minecraft:stone_shovel
    - minecraft:wooden_axe
    - minecraft:wooden_hoe
    - minecraft:wooden_pickaxe
    - minecraft:wooden_shovel
```

## Category '!'

The category '!' contains all items that are not inside a category.

This category can be enable/disable with configuration variable [`Options.UncategorizedItems`](./Resources-:-config.yml#options) (true => enable).
By default the uncategorized items category is not enabled.

This category can be useful if you have items without category that you still want to sell/buy.


**/!\ This category must not be deleted from categories.yml**

```YAML
"!": 
  DisplayName: "Uncategorized"
  DisplayItem: minecraft:white_stained_glass_pane
  GroupLevels: 2
  Position: 22
```

As you can see configuration for category '!' is the same than other categories except there isn't list `Items`. Even if you add one it will not be used.

## GroupLevels

GroupLevels is a property defined for each category that define the number of level / depth for auctions.

|                  | GroupLevels: 1 | GroupLevels: 2 | GroupLevels: 3 |
|:----------------:|:--------------:|:--------------:|:--------------:|
| First Interface  | Auctions of current category without group | Auctions of current category group by ItemMeta* | Auctions of current category group by item MinecraftKey* |
| Second Interface | - | Auctions matching ItemMeta* of selected item | Auctions matching item MinecraftKey* group by ItemMeta* |
| Third Interface  | - | - | Auctions matching ItemMeta* of selected item |

*MinecraftKey => Item name. _Example: minecraft:stone_\
*ItemMeta => All data that an item can store, for example enchant, item display name, etc.

### Examples
Examples will be more explicit than words :)


Here with GroupLevels to 3.\
![group_levels_2](https://user-images.githubusercontent.com/29657498/52537674-a8e66c00-2d69-11e9-924f-dcd54ddf20d1.gif)

Here with GroupLevels to 2.\
![group_levels_2](https://user-images.githubusercontent.com/29657498/52537798-d384f480-2d6a-11e9-99c1-03dc7602ab52.gif)

Here with GroupLevels to 1.\
![group_levels_1](https://user-images.githubusercontent.com/29657498/52537797-d253c780-2d6a-11e9-871e-5e8769254582.gif)