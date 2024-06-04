## Important Foreword and Warning

Hello and thank you for using Garbage Can Tweaks! It always makes me happy to see people using my mods, and if you're here then that mean you are even going the extra mile to create some content for it as well! So first and foremost, thank you for your hard work! However I must warn you: Garbage Can Tweaks can be a dangerous mod. Ask anyone who makes Content Patcher mods, sometimes they can be rather finicky. Garbage Can Tweaks does not use Content Patcher, but it is rather similar. Jsons can be tough to get right, and thus can cause a lot of issues and game crashes. It is important to thoroughly test any Garbage Can packs you make, even if you followed this guide to the letter.

### What is in a Garbage Can Pack?

Garbage Can packs more or less just take the exact data found in `Data/GarbageCans.json` from the source content and swap some values with custom values. The basic structure of a Garbage Can pack is as follows:

Group               | Content
:------------------ | :------
DefaultBaseChance   | `float` default value for the chance that an item will be produced. This is independent from the chance a specific item is produced. <br>There are 2 checks: the chance that *any* item will be produced, then the chance that a *particular* item is the one that is produced.
BeforeAll           | A list of items checked before Garbage Cans.<br>By default, these are typically quest items like Qi Beans, or special items such as the Garbage Hat or Trash Catalogue.
AfterAll            | A list of items checked after Garbage Cans.<br>By default, these are seasonal items, seeds, or a chance for the trash can lid to explode off and give you one of those items.
GarbageCans         | A list of every Garbage Can in Pelican Town.<br>These further break down into certain behaviors such as specific item lists, their own specific base chance, and custom fields for mods.

Each of these categories, except `DefaultBaseChance` has different fields, as well, that have their own content.
In `BeforeAll` and `AfterAll`, the content will just be item lists. For that reason, I will be skipping those sections in this guide, as item lists will be covered below as we cover `GarbageCans`.

## `GarbageCan` Data Structure

Garbage cans follow a basic structure pattern you can use as a sort of "blueprint" when altering garbage can values.  
I highly recommend keeping `assets/default.json` or `GarbageCans.json` from the source files as a reference.  
Each garbage can is introduced with a `string` **key** that indicates which garbage can the containing data is for. 
This key will be named after which house the garbage can is outside of, such as `"Blacksmith"`, `"EmilyAndHaley"`, or `"Mayor"`.  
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
BaseChance      | `float` value. Overrides `DefaultBaseChance`. Provides the same function as described previously. Most garbage cans default to `-1.0` for this field.
Items           | `List`. The list of items that can be produced from the can. We will cover filling this shortly, but the default for an empty item list is simply `[]`.
CustomFields    | Custom fields for use with modding. This is most unnecessary to alter in your packs, unless for compatibility with other mods. Default value for this field is `null`.

### Item Lists

The item lists are wrapped within square brackets `[]` and each entry into the item list is wrapped within curly braces `{}` and separated by commas. For example:  
```
"Items": [
    { // this is one item
        "ExampleKey": "Example Value"
    }, // a comma before the next entry
    { // this is a second item
        "ExampleKey": "Example Value"
    }
]
```
The last entry will not have a comma, as it is the end of the list and there are no values following it.  
It is important to note that <u>all fields must be present, even if they are empty.</u>  
Where applicable, I will try to note a default value and what the acceptable values are.

## Item Data Structure
Key                     | Value
:--                     | :----
IgnoreBaseChance        | `true` or `false`. Whether to ignore the base chance and only use item chance.
IsMegaSuccess           | `true` or `false`. Whether finding this item should make a crit sound and launch the trash can lid higher than normal.
IsDoubleMegaSuccess     | `true` or `false`. Whether finding this item should have the trash can lid explode off the can dramatically.
AddToInventoryDirectly  | `true` or `false`. Whether the item should be added directly to the inventory, or drop on the ground to be picked up as item debris. Most commonly `false`.
CreateMultipleDebris    | `true` or `false`. Whether to splits stacks into multiple debris items, instead of a single item with a stack size. Most commonly `false`.
Condition               | `string` GameStateQuery defintion. This is where the individual chance checks come into play from my `DefaultBaseChance` description. More info below.
Id                      | `string` local ID for this item e.g. `"Base_Fallback"`. Used in source to check if this field is empty, and if so then skip. Ensure this has some value.
ItemId                  | `string` Item.QualifiedItemId. These is a number preceded by some qualifier, such as `"(O)"` for Objects or `"(H)"` for Hats, etc. Can be `null`. More info on that below.
RandomItemId            | `List<string>`. If `ItemId` is null, you can set a list of item IDs (following the above syntax) that the can will randomly produce. Used by Blacksmith to randomly produce gold, iron, or copper ore.
MaxItems                | `int` The maximum number of item stacks to produce. Leave this `null`.
MinStack                | `int` minimum produced when `CreateMultipleItemDebris` is `true`. Default `-1`.
MaxStack                | `int` maximumm produced when `CreateMultipleItemDebris` is `true`. Default `-1`.
Quality                 | `int` quality of item produced or `-1` to keep as-is (base quality). More info on item qualities below.
ObjectInternalName      | `string` For objects only, the un-localized internal name to use (or `null` for the item's name in data). This should usually be `null`.
ObjectDisplayname       | `string` For objects only, a tokenizable string for the display name to use (or `null` for the item's default display name). This should also usually be `null`.
ToolUpgradeLevel        | `int` For tools only, the tool upgrade level to set, or `-1` to keep it as-is. Not typically relevant for checking garbage cans, so leave this `-1`.
IsRecipe                | `true` or `false`. Whether to mark the item as a recipe that can be learned by the player, instead of an instance that can be picked up.
StackModifiers          | `List` modifier to apply to item stack size. More info on this below, as it contains its own fields. Commonly `null`.
StackModifierMode       | `string` How multiple `StackModifiers` should be combined. Common default value is `"Stack"`.
QualityModifiers        | `List` The modifiers to apply to the item's quality. Commonly `null`.
QualityModifierMode     | `string` How multiple `"QualityModifiers"` should be combined. Common default value is `"Stack"`.
ModData                 | `Dictionary` Custom metadata to add to the created item's `modData` field for mod use.
PerItemCondition        | `string` GameStateQuery. A game state query which indicates whether an item produced from the other fields should be returned. Commonly `null`.

## GameStateQuery / Condition Foreword

Some items only spawn given certain game state conditions. This can be having current quests active, the community center being completed, a certain cutscene having been seen, having a certain amount of hearts with an NPC, and more.
Below, I will break down some of the common Game State Queries you can use to create conditions for producing items. You can also review more in-depth about Game State Queries on the [Stardew Valley Wiki](https://stardewvalleywiki.com/Modding:Game_state_queries).

### Query Format

A query consist of a comma-delimited list of conditions in the form `<type> [arguments]`. The type can be prefixed with `!` to negate it (for example, if player has NOT seen a cutscene or does NOT have a certain mount of hearts with an NPC.)
It is important to note that queries are onconsistently case-sensitive. For safest practice is to always follow strict casing. It should also be noted that blank or null conditions are *always* true.

### Argument Format

Gamestate queries can take space delimited arguments. For example, `BUILDINGS_CONSTRUCTED Here "Cabins"` has two arguments: `Here` and `Cabins`.
If you have sapced within an argument, you can use double-quotes with escape characters, or simply single-quotes.

```
// Double-quotes with escape characters  
"Condition": "BUILDINGS_CONSTRUCTED Here \"Junimo Hut\""
```

```
// Single quotes  
"Condition": "BUILDINGS_CONSTRUCTED Here 'Junimo Hut'"
```

If you have experience with Content Patcher and the `When` condition, be warned: <u>GameStateQuery and Content Patcher's "When" are *not* the same.</u>
Refer only to this guide, or [the wiki](https://stardewvalleywiki.com/Modding:Game_state_queries), for GameStateQueries.

## GameStateQuery / Condition Reference

I'll reiterate: you can find more info, and arguably prettier info, on [the Stardew Valley Official Wiki](https://stardewvalleywiki.com/Modding:Game_state_queries).  
However, if you'd like to keep everything in one place, this reference should be enough. Most of this information is copy/pasted from the wiki, and sometimes slightly paraphrased.

### Meta

Condition       | Effect
:--------       | :-----
ANY `query`+    | Get whether at least one of the listed queries match, where each argument is an individual query.<br>E.g. `ANY "SEASON Winter" "SEASON Spring, DAY_OF_WEEK Friday"` is true if it is Winter or it's a Friday in Spring.

### Date & Time

Condition                                           | Effect
:--------                                           | :-----
DAY_OF_MONTH `<day>`                                | Day of the month. Can be an integer between 1-28, or `odd`/`even` to match any odd or even day. You can specify multiple values to match any of them.
DAY_OF_WEEK `<day>`                                 | Day of the week. An integer 0-1 for Sunday through Saturday, three-letter English name (e.g. `Fri`) or full English name (e.g. `Friday`).
DAYS_PLAYED `<min>` `[max]`                         | Whether `min` to `max` days have been played in the current save, including that current day. Mods may mess with this value.
IS_FESTIVAL_DAY `[location context]` `[day offset]` | Whether there's a festival today, with an optional day offset (e.g. `1` for tomorrow). The `[location context]` must be `Any`, `Here`, or `Target`. Default is `Any`.
IS_PASSIVE_FESTIVAL_OPEN `<id>`                     | Whether a [passive festival](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_passive_festivals) with the given ID is active today and the current time is within its open hours.
IS_PASSIVE_FESTIVAL_TODAY `<id>`                    | Whether a [passive festival](https://stardewvalleywiki.com/Modding:Migrate_to_Stardew_Valley_1.6#Custom_passive_festivals) with the given ID is active today.
SEASON `<season>`                                   | The season (`spring`, `summer`, `fall`, or `winter`). You can specify multiple values to match any of the listed values (e.g. `SEASON spring summer` for spring *or* summer).
TIME `<min>` `[max]`                                | Whether the current time is between the specified values (default unlimited) inclusively. Specified in [26-hour time](https://stardewvalleywiki.com/Modding:Modder_Guide/Game_Fundamentals#Time_format).
YEAR `<min>` `[max]`                                | Whether the current year is between the specific values (default unlimited) inclusively.