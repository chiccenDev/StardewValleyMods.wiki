## Important Foreword and Warning

Hello and thank you for using Garbage Can Tweaks! It always makes me happy to see people using my mods, and if you're here then that mean you are even going the extra mile to create some content for it as well! So first and foremost, thank you for your hard work! However I must warn you: Garbage Can Tweaks can be a dangerous mod. Ask anyone who makes Content Patcher mods, sometimes they can be rather finicky. Garbage Can Tweaks does not use Content Patcher, but it is rather similar. Jsons can be tough to get right, and thus can cause a lot of issues and game crashes. It is important to thoroughly test any Garbage Can packs you make, even if you followed this guide to the letter.

### What is in a Garbage Can Pack?

Garbage Can packs more or less just take the exact data found in <samp>Data/GarbageCans.json</samp> from the source content and swap some values with custom values. The basic structure of a Garbage Can pack is as follows:

Group               | Content
:------------------ | :------
DefaultBaseChance   | `float` default value for the chance that an item will be produced. This is independent from the chance a specific item is produced. <br>There are 2 checks: the chance that *any* item will be produced, then the chance that a *particular* item is the one that is produced.
BeforeAll           | A list of items checked before Garbage Cans.<br>By default, these are typically quest items like Qi Beans, or special items such as the Garbage Hat or Trash Catalogue.
AfterAll            | A list of items checked after Garbage Cans.<br>By default, these are seasonal items, seeds, or a chance for the trash can lid to explode off and give you one of those items.
GarbageCans         | A list of every Garbage Can in Pelican Town.<br>These further break down into certain behaviors such as specific item lists, their own specific base chance, and custom fields for mods.

Each of these categories, except `DefaultBaseChance` has different fields, as well, that have their own content.
In `BeforeAll` and `AfterAll`, the content will just be item lists. For that reason, I will be skipping those sections in this guide, as item lists will be covered below as we cover `GarbageCans`.

## <samp>GarbageCan</samp> Data Structure

Garbage cans follow a basic structure pattern you can use as a sort of "blueprint" when altering garbage can values.  
I highly recommend keeping <samp>assets/default.json</samp> or <samp>Data/GarbageCans</samp> from the source files as a reference.  
Each garbage can is introduced with a <samp>string</samp> **key** that indicates which garbage can the containing data is for. 
This key will be named after which house the garbage can is outside of, such as <samp>"Blacksmith"</samp>, <samp>"EmilyAndHaley"</samp>, or <samp>"Mayor"</samp>.  
There are nine garbage cans in Stardew valley 1.6:  
GarbageCan      | Location
:-----          | :-------
BlackSmith      | Clint's Blacksmith shop.
EmilyAndHaley   | 2 Willow Lane. Home of Emily and Haley.
Evelyn          | 1 River Road. Home of Evelyn, George, and Alex.
JodiAndKent     | 1 Willow Lane. Home of Jodi, Kent, Sam, and Vincent.
JojaMart        | Just south of Joja Mart/Movie Theater
Mayor           | Mayor Lewis' house. This is where you will also find birthday items for NPCs without garbage cans in Garbage Can Tweaks.
Museum          | The Museum.
Saloon          | The Stardrop Saloon.
DesertFestival  | Only accessible during the [Desert Festival](https://stardewvalleywiki.com/Desert_Festival). North end of the desert, to the left of the Calico Egg Merchant.
 
I will now cover the base structure of the garbage cans themselves:  

### GarbageCan Base Fields
Field           | Content
:----           | :------
BaseChance      | `float` value. Overrides `DefaultBaseChance`. Provides the same function as described previously. Most garbage cans default to <samp>-1.0</samp> for this field.
Items           | `List`. The list of items that can be produced from the can. We will cover filling this shortly, but the default for an empty item list is simply <samp>[]</samp>.
CustomFields    | Custom fields for use with modding. This is most unnecessary to alter in your packs, unless for compatibility with other mods. Default value for this field is <samp>null</samp>.

### Item Lists

The item lists are wrapped within square brackets <samp>[]</samp> and each entry into the item list is wrapped within curly braces <samp>{}</samp> and separated by commas. For example:  
```
"Items": [
    {
        "ExampleKey": "Example Value" // this is one item

    }, // a comma before the next entry

    {
        "ExampleKey": "Example Value" // this is a second item
    }
]
```
The last entry will not have a comma, as it is the end of the list and there are no values following it.  
It is important to note that <u>all fields must be present, even if they are empty or <samp>null</samp>.</u>  
Where applicable, I will try to note a default value and what the acceptable values are.

## Item Data Structure
Key                     | Value
:--                     | :----
IgnoreBaseChance        | `bool` <samp>true</samp> or <samp>false</samp>. Whether to ignore the base chance and only use item chance.
IsMegaSuccess           | `bool` <samp>true</samp> or <samp>false</samp>. Whether finding this item should make a crit sound and launch the trash can lid higher than normal.
IsDoubleMegaSuccess     | `bool` <samp>true</samp> or <samp>false</samp>. Whether finding this item should have the trash can lid explode off the can dramatically.
AddToInventoryDirectly  | `bool` <samp>true</samp> or <samp>false</samp>. Whether the item should be added directly to the inventory, or drop on the ground to be picked up as item debris. Most commonly <samp>false</samp>.
CreateMultipleDebris    | `bool` <samp>true</samp> or <samp>false</samp>. Whether to splits stacks into multiple debris items, instead of a single item with a stack size. Most commonly <samp>false</samp>.
Condition               | `string` <samp>GameStateQuery defintion</samp>. This is where the individual chance checks come into play from my `DefaultBaseChance` description. For more information about implementing custom conditions, read the article on [Game State Queries](https://github.com/chiccenFL/StardewValleyMods/wiki/Game-State-Queries---Conditions-for-Garbage-Packs).
Id                      | `string` local ID for this item e.g. <samp>"Base_Fallback"</samp>. Used in source to check if this field is empty, and if so then skip. Ensure this has some value.
ItemId                  | `string` <samp>Item.QualifiedItemId</samp>. These is a number preceded by some qualifier, such as <samp>"(O)"</samp> for Objects or <samp>"(H)"</samp> for Hats, etc. Can be <samp>null</samp>. More info on that below.
RandomItemId            | `List<string>`. If `ItemId` is null, you can set a list of item IDs (following the above syntax) that the can will randomly produce. Used by Blacksmith to randomly produce gold, iron, or copper ore.
MaxItems                | `int` The maximum number of item stacks to produce. Leave this <samp>null</samp>.
MinStack                | `int` minimum produced when `CreateMultipleItemDebris` is <samp>true</samp>. Default <samp>-1</samp>.
MaxStack                | `int` maximumm produced when `CreateMultipleItemDebris` is <samp>true</samp>. Default <samp>-1</samp>.
Quality                 | `int` quality of item produced or <samp>-1</samp> to keep as-is (base quality). More info on item qualities below.
ObjectInternalName      | `string` For objects only, the un-localized internal name to use (or <samp>null</samp> for the item's name in data). This should usually be <samp>null</samp>.
ObjectDisplayname       | `string` For objects only, a tokenizable string for the display name to use (or <samp>null</samp> for the item's default display name). This should also usually be <samp>null</samp>.
ToolUpgradeLevel        | `int` For tools only, the tool upgrade level to set, or <samp>-1</samp> to keep it as-is. Not typically relevant for checking garbage cans, so leave this <samp>-1</samp>.
IsRecipe                | `bool` <samp>true</samp> or <samp>false</samp>. Whether to mark the item as a recipe that can be learned by the player, instead of an instance that can be picked up.
StackModifiers          | `List` modifier to apply to item stack size. More info on this below, as it contains its own fields. Commonly <samp>null</samp>.
StackModifierMode       | `string` How multiple `StackModifiers` should be combined. Common default value is `"Stack"`.
QualityModifiers        | `List` The modifiers to apply to the item's quality. Commonly <samp>null</samp>.
QualityModifierMode     | `string` How multiple `"QualityModifiers"` should be combined. Common default value is `"Stack"`.
ModData                 | `Dictionary` Custom metadata to add to the created item's <samp>modData</samp> field for mod use.
PerItemCondition        | `string` <samp>GameStateQuery</samp>. A game state query which indicates whether an item produced from the other fields should be returned. Commonly <samp>null</samp>.

