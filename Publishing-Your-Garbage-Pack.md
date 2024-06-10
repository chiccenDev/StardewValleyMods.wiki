# Publishing Foreword

Garbage Can Tweaks is an active project, and thus, the steps here can change. The current plans for the future account for packs that follow this guide, and thus they should be fine even when further updates do arrive.  

The current method for implementing Garbage Packs is also a bit medieval, which is something I am hoping to rectify with further update. At the moment, any Garbage Packs published to Nexus must be manually downloaded 
and installed by users.  

In future updates, I intend to add support to uploading Garbage Packs that can be downloaded similarly to Content Patcher packs and automatically detected by Garbage Can Tweaks to implement. 

For the time being, this is not supported and thus, this guide will tell you how to handle publishing packs, and how to inform your users how your pack must be installed.

It is also important that in your published pack, you include Garbage Can Tweaks as a dependency. This can be done in the "Required Files" tab on Nexus.  
You should also include some optional instructions or disclaimers, such as whether you naturally increased loot drop rates so users can know if increading the Loot Chance config option is necessary.

## Garbage Can Pack Requirements

Garbage Packs must contain all the fields present in default.json or the default Garbage Can data from the base game.  
This is also something I plan to remedy in the future, but for the time being all packs must be complete.  
Garbage Packs can be named anything, so long as they are .json files.  
This will never change, as json files are the only files that can be detected and run into the game, as the structure is necessary to translate the fields into readable object data.  

## Garbage Can Pack Installation Location

All Garbage Packs must be installed to <samp>Stardew Valley/Mods/GarbageCanTweaks/assets/</samp>. In the future, Garbage Packs can be installed there, or like a Content Pack with the following format: <samp>Stardew Valley/Mods/[GCT] my pack</samp>, but this is not yet supported. 
When users download your mod, please include instructions on how to locate their Mods folder so they can install the Garbage Pack. If your Garbage Pack is installed in any other location, it will not be detected by Garbage Can Tweaks.  
The following strcture is how you want your Garbage Pack to be installed:

<samp>  
Stardew Valley/  <br>
├── Mods/  <br>
│   └── GarbageCanTweaks/  <br>
│       ├── assets/  <br>
│       │   ├── debug.json  <br>
│       │   ├── default.json  <br>
│       │   ├── tweaked.json  <br>
│       │   └── yourpack.json  <br>
│       ├── i18n/  <br>
│       ├── GarbageCanTweaks.dll  <br>
│       └── manifest.json  <br>
</samp>  

## Garbage Pack Location By Platform

### Steam

1. Open Steam  
2. Find Stardew Valley  
3. Right click  
4. Hover "Manage"  
5. Click "Browse local files"  
This will open your local Stardew Valley folder, with the <samp>Mods</samp> folder accessible there.

### Windows / Xbox App

1. Open the Xbox app  
2. Find Stardew Valley  
3. Right click  
4. Click "Manage"  
5. Click "Files"  
6. Click "Browse"  
This will open your local Stardew Valley folder, with the <samp>Mods</samp> folder accessible there.

## Garbage Can Pack Uninstallation

Uninstalling your Garbage Pack is easy: just delete the json from the <samp>assets</samp> folder. Ensure this information is included somewhere on your mod page so users can know how to uninstall your pack.