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
It is important to note that queries are onconsistently case-sensitive. For safest practice, always follow strict casing. It should also be noted that blank or null conditions are *always* true.

### Argument Format

Gamestate queries can take space delimited arguments. For example, `BUILDINGS_CONSTRUCTED Here "Cabins"` has two arguments: `Here` and `Cabins`.
If you have spaces within an argument, you can use double-quotes with escape characters, or simply single-quotes.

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

### Events

Condition               | Effect
:--------               | :-----
IS_EVENT                | Whether the player is viewing any events or attending any active festival, not including passive festivals.
IS_EVENT `<event ID>`   | Whether the player is viewing an event or attending an active festical matching an ID specified by `<event ID>`. Festivals IDs are in the form `festival_<season><day>` e.g. `festival_spring13` for the Egg Festival.

### World

Condition                                                                                   | Effect
:--------                                                                                   | :-----
BUILDINGS_CONSTRUCTED `<locations>` `[building type]`<br>`[min]` `[max]` `[count unbuilt]`  | Whether the number of matching buildings is within range<br>For example:<ul><br><li>`"BUILDINGS_CONSTRUCTED Here"` checks if any buildings were constructed in the player's current location</li><br><li>`"BUILDINGS_CONSTRUCTED Target Cabin"` checks if there's at least one cabin in the target location</li><br><li>`"BUILDINGS_CONSTRUCTED All 'Junimo Hut' 3 5` checks if there's between 3 and 5 (inclusive) Junimo Huts anywhere in the world.</li></ul><br> Arguments:<ul><br><li>`<locations>`: a target location, or `All` to count all buildings in all locations.</li><br><li>`[building type]`: the building ID in <samp>Data/Buildings</samp> to count, or `All` (which includes default buildings, such as the farmhouse).</li><br><li>`[min]`/`[max]`: the minimum (default 1) and maximum (default unlimited) count to require.</li><br><li>`[count unbuilt]`: whether to count buildings that haven't been fully constructed yet.</li></ul>
CAN_BUILD_CABIN                                                                             | Whether players can build more cabins (i.e. they haven't reached the maximum number of player slots yet).
CAN_BUILD_FOR_CABINS `<building ID>`                                                        | Whether there are fewer of the given building constructed than there are cabins.
FARM_CAVE `<type>`                                                                          | The current farm cave (one of `Bats`, `Mushrooms`, or `None`).
FARM_NAME `<name>`                                                                          | The name of the farm.
FARM_TYPE `<type>`                                                                          | The farm type. The `<type>` can be one of...<ul><br><li>a numeric ID for a vanilla farm type: `1` (standard), `2` (riverland), `3` (forest), `4` (hilltop), `5` (combat), `6` (four corners), or `7` (beach);</li><br><li>a readable key for a vanilla farm type: `Standard`, `Beach`, `Forest`, `FourCorners`, `Hilltop`, `Riverland`, or `Wilderness`;</li><br><li>or the ID for a custom farm type.</li></ul>
FOUND_ALL_LOST_BOOKS                                                                        | Whether all the Lost Books for the museum have been found.
HAS_TARGET_LOCATION                                                                         | Whether the `'Target'` `location` is explicitly set for the current context (ignoring the fallback to the current player's location).
IS_COMMUNITY_CENTER_COMPLETE                                                                | Whether the community center has been repaired.
IS_CUSTOM_FARM_TYPE                                                                         | Whether the farm type is a custom one created by a mod. (This returns `false` for mods which edit/replace a vanilla farm type.)
IS_HOST                                                                                     | Whether the current player is the main/host player.
IS_ISLAND_NORTH_BRIDGE_FIXED                                                                | Whether the North Ginger Island bridge to the dig site has been repaired.
IS_JOJA_MART_COMPLETE                                                                       | Whether the Joja warehouse has been built.
IS_MULTIPLAYER                                                                              | Whether the game is currently in multiplayer mode (regardless of whether there's multiple players connected).
IS_VISITING_ISLAND `<name>`                                                                 | Whether the named NPC is visiting Ginger Island today.
LOCATION_ACCESSIBLE `<name>`                                                                | Whether the given `location` is accessible. For vanilla locations, this is relevant to CommunityCenter, JojaMart, or Railroad; any other location will return true unless a mod customizes the query.
LOCATION_CONTEXT `<location>` `<context ID>`                                                | The location context ID for the given `location`.
LOCATION_HAS_CUSTOM_FIELD `<location>` `<key>` `[value]`                                    | Checks to see if the location has a given value in its CustomFields. If the value is omitted, checks to see if the key exists at all.
LOCATION_IS_INDOORS `<location>`                                                            | Whether the given location is indoors.
LOCATION_IS_OUTDOORS `<location>`                                                           | Whether the given location is outdoors.
LOCATION_IS_MINES `<location>`                                                              | Whether the given location is in the mines.
LOCATION_IS_SKULL_CAVE `<location>`                                                         | Whether the given location is in the Skull Cavern.
LOCATION_NAME `<location>` `<name>`                                                         | Whether the given location has the specified name (you can see names in-game using the [Debug Mode](https://www.nexusmods.com/stardewvalley/mods/679) mod).
LOCATION_UNIQUE_NAME `<location>` `<name>`                                                  | Whether the given location has the unique instanced name (you can see names in-game using the [Debug Mode](https://www.nexusmods.com/stardewvalley/mods/679) mod).
LOCATION_SEASON `<location>` `[<season>]`                                                   | Whether the given location is in one of the given seasons (which can be spring, summer, fall, or winter). This accounts for the SeasonOverride field in the location's context data.<br>For example, this is valid in spring or summer: `LOCATION_SEASON Here spring summer`.
MUSEUM_DONATIONS `<min count>` `[max count]` `[object type]`                                | Whether all players have donated a total of `<min count>` to `[max count]` (default unlimited) inclusively to the museum. This can optionally be filtered by the object type field, like MUSEUM_DONATIONS 40 Arch Minerals to require at least 40 artifacts and minerals combined. You can omit the max count and still specify a filter.
WEATHER `<location>` `<weather>`                                                            | The weather ID in the given location. The weather can be one of `Festival`, `Rain`, `Snow`, `Storm`, `Sun`, `Wind`, or a custom weather ID.
WORLD_STATE_FIELD `<name>` `<value>`                                                        | Whether a property on `Game1.netWorldState` has the given value. If the property is numeric, this is the minimum value. There are some useful values for this not covered by their own query that I will list in it's own small chart below this one.
WORLD_STATE_FIELD `<name>` `<min>` `[max]`                                                  | For numeric properties only, whether a property on `Game1.netWorldState` has a value between `<min>` and `[max]` (default unlimited). If `[max]` is omitted or the properties isn't numeric, the previous form is used. See the previous entry for a list of useful properties.
WORLD_STATE_ID `<id>`                                                                       | Whether any world state flag matching the given `<id>` values is set.

#### WORLD_STATE_FIELD Useful Values

Condition                               | Effect
:--------                               | :-----
GoldenCoconutCracked                    | Whether the player has cracked open any Golden Coconuts (`true` or `false`).
GoldenWalnutsFound<br>GoldenWalnuts     | The total number of Golden Walnuts found or held by any player. To check how many one player currently holds, see the `PLAYER_HAS_ITEM` query.
IsGoblinRemoved                         | Whether the Henchman has been removed, so the player can access Witch's Hut (`true` or `false`).
IsSubmarineLocked                       | Whether the Night Market submarine is currently in use by a player (`true` or `false`).
LostBooksFound                          | The total number of [Lost Books](https://stardewvalleywiki.com/Lost_Book) found or held by any player.
MinesDifficulty<br>SkullCavesDifficulty | The current [Shrine of Challenge](https://stardewvalleywiki.com/The_Mines#Shrine_of_Challenge) difficulty level for the mine or Skull Cavern (a numeric value, where `0` is the default level when the shrine is deactivated).
MiniShippingBinsObtained                | The number of times the player has obtained a Mini-Shipping Bin.
ParrotPlatformsUnlocked                 | Whether the player has unlocked Ginger Island parrot platforms, regardless of whether they've completed them (`true` or `false`).
ServerPrivacy                           | The multiplayer connection privacy mode (`InviteOnly` or `FriendsOnly`).
ShuffleMineChests                       | The value of the 'mine rewards' game option (`Default` or `Remixed`).
WeatherForTomorrow                      | The weather ID for tomorrow in the main valley area.
VisitsuntilY1Guarantee                  | The number of times the Traveling Cart will visit before Red Cabbage is guaranteed to drop.

For example, the Traveling Cart shop uses a `WORLD_STATE_FIELD VisitsUntilY1Guarantee 0` condition to check if it should guarantee a Red Cabbage item.

### Player Info & Progress

Condition                                                                                                                                                                                                                                                                                                                               | Effect
:--------                                                                                                                                                                                                                                                                                                                               | :-----
MINES_LOWEST_LEVEL_REACHED `<min>` `[max]`                                                                                                                                                                                                                                                                                              | Whether any player has reached a level between `<min>` and `[max]` (default unlimited) inclusively in the mines.
PLAYER_COMBAT_LEVEL `<player>` `<min>` `[max]`<br>PLAYER_FARMING_LEVEL `<player>` `<min>` `[max]`<br> `<player>` `<min>` `[max]`PLAYER_FISHING_LEVEL `<player>` `<min>` `[max]`<br>PLAYER_FORAGING_LEVEL `<player>` `<min>` `[max]`<br>PLAYER_LUCK_LEVEL `<player>` `<min>` `[max]`<br>PLAYER_MINING_LEVEL `<player>` `<min>` `[max]`   | Whether the specified player(s) have a skill level between `<min>` and `[max]` (default unlimited) inclusively, including the effects of buffs which raise them.
PLAYER_CURRENT_MONEY `<player>` `<min>` `[max]`                                                                                                                                                                                                                                                                                         | Whether the specified player(s) have between `<min>` and `[max]` (default unlimited) gold inclusively.
PLAYER_FARMHOUSE_UPGRADE `<player>` `<min>` `[max]`                                                                                                                                                                                                                                                                                     | Whether the specified player(s) have upgraded their farmhouse or cabin to a level between `<min>` and `[max]` (default unlimited) inclusively. Normal values are:<ul><br><li>`0` (initial farmhouse)</li><br><li>`1` (adds kitchen)</li><br><li>`2` (add children's bedroom)</li><br><li>`3` (add cellar)</li></ul><br>Mods may add upgrade levels beyond that.
PLAYER_GENDER `<player>` `<gender>`                                                                                                                                                                                                                                                                                                     | Whether the specified player(s) are `Male` or `Female`.
PLAYER_HAS_ACHIEVEMENT `<player>` `<achievement id>`                                                                                                                                                                                                                                                                                    | Whether the specified player(s) have unlocked a specific achievement ID. The valid IDs are listed in <samp>Data/Achievements</samp> or in a table I will include below, plus a few Steam achievement IDs that aren't listed.
PLAYER_HAS_ALL_ACHIEVEMENTS `<player>`                                                                                                                                                                                                                                                                                                  | Whether the specified player(s) have unlocked every achievement listed in <samp>Data/Achievements</samp>. This doesn't count the extra Steam achievement IDs that aren't listed in that file.
PLAYER_HAS_BUFF `<player>` `<id>`                                                                                                                                                                                                                                                                                                       | Whether the specified player(s) have a given buff ID currently applied.
PLAYER_HAS_CAUGHT_FISH `<player>` `<id>`                                                                                                                                                                                                                                                                                                | Whether the specified player(s) have caught at least one fish with the given ID.
PLAYER_HAS_CONVERSATION_TOPIC `<player>` `<id>`                                                                                                                                                                                                                                                                                         | Whether the specified player(s) have a conversation topic with the ID `<id>` active.
PLAYER_HAS_COOKING_RECIPE<br>PLAYER_HAS_CRAFTING_RECIPE `<player>` `<recipe name>`                                                                                                                                                                                                                                                      | Whether the specified player(s) know the crafting/cooking recipe identified by its internal name (spaces allowed). For example, `PLAYER_HAS_CRAFTING_RECIPE Current Field Snack`.
PLAYER_HAS_DIALOGUE_ANSWER `<player>` `<id>`                                                                                                                                                                                                                                                                                            | Whether the specified player(s) have chosen the given dialogue answer in a previous dialogue.
PLAYER_HAS_HEARD_SONG `<player>` `<id>`                                                                                                                                                                                                                                                                                                 | Whether the specified player(s) have heard a song track's cue name (e.g. for the jukebox track selection).
PLAYER_HAS_ITEM `<player>` `<item>` `[min]` `[max]`                                                                                                                                                                                                                                                                                     | Whether the specified player(s) have between [min] and [max] (default unlimited) matching items in their inventory, inclusively. The `<item>` can be `858` or `(O)858` (Qi Gems), `73` or `(O)73` (Walnuts), or the [qualified or unqualified item ID](https://stardewvalleywiki.com/Modding:Common_data_field_types#Item_ID).
PLAYER_HAS_MAIL `<player>` `<mail id>` [type]                                                                                                                                                                                                                                                                                           | Whether the specified player(s) have the given mail flag set. The `[type]` (default `Any`) can be one of:<ul><br><li>`Any` : Mail in the mailbox, in the queue for tomorrow's mailbox, or already received.</li><br><li>`Mailbox` : Mail in the mailbox.</li><br><li>`Tomorrow` : Mail in the queue for tomorrow's mailbox</li><br><li>`Received` : Mail which either:<ul><br><li>was in the mailbox and read by the player;</li><br><li>or has no letter in <samp>Data/mail</samp>, so it was added to the received list directly.</ul></li></ul>
PLAYER_HAS_PROFESSION                                                                                                                                                                                                                                                                                                                   | Whether the specified player(s) have the given profession ID.
PLAYER_HAS_RUN_TRIGGER_ACTION `<player>` `<id>`                                                                                                                                                                                                                                                                                         | Whether the specified player(s) have applied the trigger action with the given `<id>`.
PLAYER_HAS_SECRET_NOTE `<player>` `<id>`                                                                                                                                                                                                                                                                                                | Whether the specified player(s) have read a secret note, where `<id>` is the secret note's integer ID.
PLAYER_HAS_SEEN_EVENT `<player>` `<id>`                                                                                                                                                                                                                                                                                                 | Whether the specified player(s) have seen the event with the given `<id>`.
PLAYER_HAS_TOWN_KEY `<player>` `<id>`                                                                                                                                                                                                                                                                                                   | Whether the specified player(s) have the town key.
PLAYER_HAS_TRASH_CAN_LEVEL `<player>` `<min>` `[max]`                                                                                                                                                                                                                                                                                   | Whether the specified player(s) have a trash can upgrade level between `<min>` and `[max]` (default unlimited) inclusively. The `<level>` can be `0` (base), `1` (copper), `2` (steel), `3` (gold), or `4` (iridium).
PLAYER_LOCATION_CONTEXT `<player>` `<location context>`                                                                                                                                                                                                                                                                                 | Whether the specified player(s) are in the given location context.
PLAYER_LOCATION_NAME `<player>` `<location name>`<br>PLAYER_LOCATION_UNIQUE_NAME `<player>` `<location name>`                                                                                                                                                                                                                           | Whether the specified player(s) are in the given location, using the name or unique instanced name (you can see both names in-game using the [Debug Mode](https://www.nexusmods.com/stardewvalley/mods/679) mod). The `<location name>` value doesn't recognize target location keywords like `Here`.
PLAYER_MOD_DATA `<player>` `<key>` `<value>`                                                                                                                                                                                                                                                                                            | Whether the specified player(s) have a `player.modData` entry added by a mod with the given `<key>` and `<value>`.
PLAYER_MONEY_EARNED `<player>` `<min>` `[max]`                                                                                                                                                                                                                                                                                          | Whether the specified player(s) have earned between `<min>` and `[max]` (default unlimited) gold inclusively.
PLAYER_KILLED_MONSTERS `<player>` `<monster name>` `[min count]` `[max count]`                                                                                                                                                                                                                                                          | Whether the specified player(s) have killed the given monster(s) between `[min count]` (default 1) and `[max count]` (default unlimited) times inclusively. If you list multiple monsters, it'll check the combined count for all of them.<br>For example:<br>`PLAYER_KILLED_MONSTERS Current "Green Slime" Skeleton Bug 50 // killed 50+ slimes, skeletons, and bugs combined`
PLAYER_SHIPPED_BASIC_ITEM `<player>` `<item ID>` `[min count]` `[max count]`                                                                                                                                                                                                                                                            | Whether the specified player(s) have shipped the given item between `[min count]` (default 1) and `[max count]` (default unlimited) times inclusively. This only works for the items tracked by the game for shipping stats (shown in the [shipping collections menu](https://stardewvalleywiki.com/Shipping#Collection)).
PLAYER_SPECIAL_ORDER_ACTIVE `<player>` `<order id>`                                                                                                                                                                                                                                                                                     | Whether the specified player(s) have the given special order active.
PLAYER_SPECIAL_ORDER_COMPLETE `<player>` `<order id>`                                                                                                                                                                                                                                                                                   | Whether the specified player(s) have completed the given special order.
PLAYER_SPECIAL_ORDER_RULE_ACTIVE `<player>` `<rule id>`                                                                                                                                                                                                                                                                                 | Whether the specified player(s) have a special rule active.
PLAYER_STAT `<player>` `<stat name>` `<min>` `[max]`                                                                                                                                                                                                                                                                                    | Whether a stat counter for the specified player(s) has a value between `<min>` and `[max]` (default unlimited) inclusively. The available stat names are...<ul><br><li>averageBedtime;</li><li>beachFarmSpawns;</li><li>beveragesMade;</li><li>boatRidesToIsland;</li><li>bouldersCracked;</li><li>caveCarrotsFound;</li><li>cheeseMade;</li><li>chickenEggsLayed;</li><li>childrenTurnedToDoves;</li><li>coalFound;</li><li>coinsFound;</li><li>copperFound;</li><li>cowMilkproduced;</li><li>cropsShipped;</li><li>daysPlayed;</li><li>diamondsFound;</li><li>dirtHoes;</li><li>duckEggsLayed;</li><li>exMemoriesWiped;</li><li>fishCaught;</li><li>geodesCracked;</li><li>giftsGiven;</li><li>goatCheeseMade;</li><li>goatMilkProduced;</li><li>goldFound;</li><li>goodFriends;</li><li>hardModeMonstersKilled;</li><li>individualMoneyEarned;</li><li>iridiumFound;</li><li>ironFound;</li><li>itemsCooked;</li><li>itemsCrafted;</li><li>itemsForaged;</li><li>itemsShipped;</li><li>monstersKilled;</li><li>mysticStonesCrushed;</li><li>notesFound;</li><li>otherPreciousGemsFound;</li><li>piecesOfTrashRecycled;</li><li>preservesMade;</li><li>prismaticShardsFound;</li><li>questsCompleted;</li><li>rabbitWoolProduced;</li><li>rocksCrushed;</li><li>seedsSown;</li><li>sheepWoolProduced;</li><li>slimesKilled;</li><li>starLevelCropsShipped;</li><li>stepsTaken;</li><li>sticksChopped;</li><li>stoneGathered;</li><li>stumpsChopped;</li><li>timesEnchanted;</li><li>timesFished;</li><li>timeUnconscious;</li><li>totalMoneyGifted;</li><li>trashCansChecked;</li><li>trufflesFound;</li><li>walnutsFound;</li><li>weedsEliminated</li></ul>(thank God that's over...)
PLAYER_VISITED_LOCATION `<player>` `<location name>`                                                                                                                                                                                                                                                                                    | Whether the specified player(s) have visited one of the given location names. For example, `PLAYER_VISITED_LOCATION Current IslandWest` checks whether the current player has ever visited Ginger Island West.<br>Notes:<ul><li>Some locations have both a common name (like <samp>Barn</samp>) and unique name (like <samp>Barn{unique ID}</samp>). This tracks the common name.</li></li>Generated mine and volcano dungeon levels aren't tracked.

#### Achievement IDs
ID  | Achievement           | Description
:-  | :----------           | :----------
0   | Greenhorn (15k)       | Earn 15,000g
1   | Cowpoke (50k)         | Earn 50,000g
2   | Homesteader (250k)    | Earn 250,000g
3   | Millionaire (1mil)    | Earn 1,000,000g
4   | Legend (10mil)        | Earn 10,000,000g
5   | A Complete Collection | Complete the museum collection
6   | A New Friend          | Reach a 5-heart friend level with someone
7   | Best Friends          | Reach a 10-heart friend level with someone
9   | The Beloved Farmer    | Reach a 10-heart friend level with 8 people
11  | Cliques               | Reach a 5-heart friend level with 4 people
12  | Networking            | Reach a 5-heart friend level with 10 people
13  | Popular               | Reach a 5-heart friend level with 20 people.
15  | Cook                  | Cook 10 different recipes
16  | Sous Chef             | Cook 25 different recipes
17  | Gourmet Chef          | Cook every recipe
18  | Moving Up             | Upgrade your house
19  | Living Large          | Upgrade your house to its maximum size
20  | D.I.Y.                | Craft 15 different items
21  | Artisan               | Craft 30 different items
22  | Craft Master          | Craft every item
24  | Fisherman             | Catch 10 different fish
25  | Ol' Mariner           | Catch 24 different fish
26  | Master Angler         | Catch every fish
27  | Mother Catch          | Catch 100 fish
28  | Treasure Trover       | Donate 40 different items to the museum
29  | Gofer                 | Complete 10 'Help Wanted' requests
30  | A Big Help            | Complete 40 'Help Wanted' requests
31  | Polyculture           | Ship 15 of each crop
32  | Monoculture           | Ship 300 of one crop
34  | full Shipment         | Ship every item
40  | A Distant Shore       | Reach Ginger Island
35  | Well-read             | Read every book
36  | Two Thumbs Up         | See a movie
37  | Blue ribbon           | Get 1st place in the [Stardew Valley Fair Competition](https://stardewvalleywiki.com/Stardew_Valley_Fair#Grange_Display)
38  | An Unforgettable Soup | [Delight the Governor](https://stardewvalleywiki.com/Luau#Potluck)
39  | Good Neighbors        | Help your forest neighbors [grow their family](https://stardewvalleywiki.com/Giant_Stump#Raccoon.27s_Requests)
41  | Danger in The Deep    | Reach the bottom of the 'dangerous' mines
42  | Infinite Power        | Obtain the [most powerful weapon](https://stardewvalleywiki.com/Infinity_Blade)
44  | Perfection            | Reach [the summit](https://stardewvalleywiki.com/The_Summit)

### Player Relationships

Condition                                                                   | Effect
:--------                                                                   | :-----
PLAYER_FRIENDSHIP_POINTS `<player>` `<npc>` `<min points>` `[max points]`   | Whether the specified player(s) have a friend with friendship points between `<min points>` and `[max points]` (default unlimited) inclusively. The `<npc>` can be an NPC's internal name, `Any` (check every NPC), or `AnyDateable` (check every romanceable NPC). Each heart is 250 points.<br>For exmaple, this checks if the current player has 750 or more points (i.e. 3+ hearts) with Abigail:<br>`PLAYER_FRIENDSHIP_POINTS Current Abigail 750`
PLAYER_HAS_CHILDREN `<player>` `[min]` `[max]`                              | Whether the specified player(s) have a number of children between `[min]` (default 1) and `[max]` (default unlimited) inclusively.
PLAYER_HAS_PET `<player>`                                                   | Whether the specified player(s) have a pet.
PLAYER_HEARTS `<player>` `<npc>` <min hearts> [max hearts]                  | Whether the specified player(s) have a friend with a heart level between `<min hearts>` and `[max hearts]` (default unlimited) inclusively. The `<npc>` can be an NPC's internal name, `Any` (check every NPC), or `AnyDateable` (check every romanceable NPC).<br>For example, this checks if the current player has 3 or more hearts with Abigail:<br>`PLAYER_HEARTS Current Abigail 3`
PLAYER_HAS_MET `<player>` `<npc>`                                           | Whether the specified player(s) have talked to one of the given NPCs at least once. The `<npc>` is an NPC's internal name.
PLAYER_NPC_RELATIONSHIP `<player>` `<npc>` `<type>`                         | Whether the specified player(s) have one of the relationship statuses with an NPC. The `<npc>` can be an NPC's internal name or `Any` (match any NPC).<br>`<type>` can be any combination of these values:<ul><li><samp>Friendly</samp> -- Met the NPC, but no other status applies.</li><li><samp>Roommate</samp> -- The NPC has moved in with the player as a roommate (e.g. Krobus).</li><li><samp>Dating</samp> -- The player has given a bouquet to the NPC, but havem't yet given them a mermaid's pendant.</li><li><samp>Engaged</samp> -- The playerhas given a mermaid's pendant to the NPC, the the marriage hasn't happened yet.</li><li><samp>Married</samp> -- The NPC has moved in with the player as a spouse.</li><li><samp>Divorced</samp> -- The player has dissolved their marriage with the NPC.</li></ul>
PLAYER_PLAYER_RELATIONSHIP `<player>` `<other player>` `<type>`             | Whether the specified player(s) have one of the relationship types with the other specified player(s). The `<other player>` can be a target player or `Any` (match any player).<br>`<type>` can be any combination of these values:<ul><li><samp>Friendly</samp> -- No other status applies.</li><li><samp>Engaged</samp> -- One of the players has given a wedding ring to the other, but the marriage hasn't happened yet.</li><li><samp>Married</samp> -- The players are married.</li></ul>
PLAYER_PREFERRED_PET `<player>` `<pet type>`                                | Whether the preferred pet for the specified player(s) is one of the given types. The vanilla pet types are <samp>Cat</samp> and <samp>Dog</samp>.

### Randomization

If using lower/easier randomization in a pack you intend on publishing (to Nexus or otherwise), it is recommended you discourage players from altering the "item chance" config option in Garbage Can Tweaks.

Condition                                                       | Effect
:--------                                                       | :-----
RANDOM `<chance>` `[@addDailyLuck]`                             | A random probability check which is re-rolled each time it's called. For example, `RANDOM 0.4` is true 40% of the time.<br>If the exact text <samp>@addDailyLuck</samp> is specified, the current player's daily luck is added to the probability.
SYNCED_CHOICE `<interval>` `<key>` `<min>` `<max>` `<choices>`  | Choose a random integer between `<min>` and `<max>` inclusively, and check whether it matches one of the `<choices>`. The result will be identical for all queries with the same `<key>` value during the given `<interval>` (one of <samp>tick</samp>, <samp>day</samp>, <samp>season</samp>, or <samp>year</samp>), including between players in multiplayer mode.<br>For example, `SYNCED_CHOICE day example_key 1 5 1 2` chooses a random value between 1 and 5, and checks if it's either 1 or 2.<br>This is mainly useful in cases where you need to pick between a number of discrete cases. For regular probability checks, see `SYNCED_RANDOM` instead.
SYNCED_RANDOM `<interval>` `<key>` `<chance>` `[@addDailyLuck]` | A random probability check. The result will be identical for all queries with the same `<key>` value during the given `<interval>` (one of <samp>tick</samp>, <samp>day</samp>, <samp>season</samp>, or <samp>year</samp>), including between players in multiplayer mode.<br>For example, `SYNCED_RANDOM day cart_rare_seed 0.4` has a 40% chance to be true the first time it's called that day, and will always be the same value if called again with the same key on the same day.<br>If the exact text @addDailyLuck is specified, the current player's daily luck is added to the probability.
SYNCED_SUMMER_RAIN_RANDOM `<base chance>` `<day multiplier>`    | A specialized variant of `SYNCED_DAY_RANDOM` used to calculate the chance of rain in summer, which increases with the day number.

### For Items Only

These queries apply in cases where there's an item (e.g. machine recipes, shops, etc); they'll return <samp>false</samp> if not applicable. They take a `<type>` argument which can be <samp>Input</samp> (the machine input item) or <samp>Target</samp> (the machine output, tree fruit, shop item, etc).

Condition                                       | Effect
:--------                                       | :-----
ITEM_CATEGORY `<target>`                        | Whether the item has a non-zero category.
ITEM_CATEGORY `<target>` `[category]`           | Whether the item's category number matches one of the given values.
ITEM_CONTEXT_TAG `<target>` `<tags>`            | Whether the item has all of the given space-delimited tags. For example, `ITEM_CONTEXT_TAG Target bone_item marine_item` will only match items with both tags.
ITEM_EDIBILITY `<target>` `[min]` `[max]`       | Whether the item's edibility is between `[min]` (default -299) and `[max]` (default unlimited) inclusively. A value of -300 is inedible, so <samp>ITEM_EDIBILITY</samp> `<target>` without min/max values checks if the item is edible.
ITEM_ID `<target>` `<item ID>`                  | Whether the item has one of the given qualified or unqualified item IDs.
ITEM_ID_PREFIX `<target>` `<prefix>`            | Whether the item's qualified or unqualified item ID starts with the given prefix.
ITEM_NUMERIC_ID `<target>` `[min]` `[max]`      | Whether the item has a numeric unqualified item ID which is between `[min]` and `[max]` (both defaulting to the lowest and highest possible value).
ITEM_OBJECT_TYPE `<target>` `<type>`            | Whether the item has one of the given [object types](https://stardewvalleywiki.com/Modding:Items#Objects).
ITEM_PRICE `<target>` `[min]` `[max]`           | Whether the item has a purchase-from-shop price between `<min>` and `[max]` (default highest possible value).
ITEM_QUALITY `<target>` `[min]` `[max]`         | Whether the item's quality is between `<min>` and `[max]` (default unlimited) inclusively. The possible values are 0 (normal), 1 (silver), 2 (gold), or 4 (iridium).
ITEM_STACK `<target>` `[min]` `[max]`           | Whether the item stack size is between `<min>` and `[max]` (default unlimited) inclusively. Note that this only applies to the target item, it doesn't include other stacks in the inventory.
ITEM_TYPE `<target>` `<type>`                   | Whether the item's type definition ID matches one of the given values. For example, `ITEM_TYPE Target (BC)` matches bigcraftables.
ITEM_HAS_EXPLICIT_OBJECT_CATEGORY `<target>`    | *(Specialized)* Whether the item has an explicit category set in <samp>Data/Objects</samp>, ignoring categories assigned dynamically in code (e.g. for rings). Items without an explicit category are often (but not always) special items like secret notes or unimplemented items.

