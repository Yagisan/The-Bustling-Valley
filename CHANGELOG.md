# Changelog

- [Changelog](#changelog)
  - [Semantic Versioning](#semantic-versioning)
  - [0.10.1](#0101)
    - [Known Issues](#known-issues)
  - [0.10.0](#0100)
    - [Known Issues](#known-issues-1)
  - [0.9.2](#092)
    - [Known Issues](#known-issues-2)
  - [0.9.1](#091)
    - [Known Issues](#known-issues-3)
  - [0.9.0](#090)
  - [0.8.18](#0818)
  - [0.8.17](#0817)
  - [0.8.16](#0816)
  - [0.8.15](#0815)
  - [0.8.14](#0814)
  - [0.8.13](#0813)
  - [0.8.12](#0812)
  - [0.8.11](#0811)
  - [0.8.10](#0810)
  - [0.8.9](#089)
  - [0.8.8](#088)
  - [0.8.7](#087)
  - [0.8.6](#086)
  - [0.8.5](#085)
  - [0.8.4](#084)
  - [0.8.3](#083)
  - [0.8.2](#082)
  - [0.8.1](#081)
  - [0.8.0](#080)
  - [0.7.10](#0710)
  - [0.7.9](#079)
  - [0.7.8](#078)
  - [0.7.7](#077)
  - [0.7.6](#076)
  - [0.7.5](#075)
  - [0.7.4](#074)
  - [0.7.3](#073)
  - [0.7.2](#072)
  - [0.7.1](#071)
  - [0.7.0](#070)

## Semantic Versioning

This modlist uses semantic versioning, where given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when you make incompatible mod list changes. **a new game is required**
2. MINOR version when you add functionality in a backwards compatible manner, **a new game is recommended**
3. PATCH version when you make backwards compatible bug fixes.

**Major version zero (0.y.z) is for initial development. Anything MAY change at any time.** Read more about [Semantic Versioning here](https://semver.org/).

Due to the nature of some of the larger mods included in this mod list, a MAJOR update may be required when updating. If that is the case, consider finishing your current game before updating.

## 0.10.1

**Released:** `21 Dec 2026`

### Info <!-- omit in toc -->

This release supports a new [Perfection Handbook](https://www.nexusmods.com/stardewvalley/mods/45150) to properly track the perfection changes from a modded game. You can access it in game by pressing **Right Shift + J** to open the handbook. The exports screenshots it creates will be found in the Mod Organizer overwrite folder.

This includes the tree update from [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508). For the smoothest upgrade experience you must do the following BEFORE you upgrade.

Chop down any **olive bushes**, **bamboo crops**, **melaleuca**, **camphor**, **cinnamon**, and **eucalyptus** trees. This will give you back the seeds. Go to bed to save the game as normal. Update the Bustling Valley. Replant the items when you restart. Anything you missed will look like an error item in game. Chop those down with an axe, but you won't get the seeds back.

The Camphor, Cinnamon, Melaleuca, and Eucalyptus trees are now "wild trees" (like Pine and Maple), which can be shaken for their produce items in more seasons as well as spread on their own. The Cinnamon Tree can be chopped down for Cinnamon items. Bamboo is now a "wild tree" that spreads faster than other wild trees. It can be chopped down for Bamboo instead of wood. Bamboo item is no longer a vegetable. These "wild trees" will only spread if placed on the farm. Olive is now a fruit tree instead of a bush. Cashew is now a spring fruit tree.

[Flexible Cooking](https://www.nexusmods.com/stardewvalley/mods/38862) now includes upstream support for using crab pot items to make Sushi and Sashimi. As a result we have switched to the upstream method, and I have retired the Bustling Valley's personal patch.

### Known Issues

[Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305) does not support all crop mods. Known affected mods mods include:
- [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197) For example Stone Bramble.
- [East Scarp Remastered](https://www.nexusmods.com/stardewvalley/mods/5787) Missing support for Biteback Melon.
- [Crop Regrowth and Perennial Crops](https://www.nexusmods.com/stardewvalley/mods/4685) No support for any of the season changes.

[Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286) has Kiwi do random farm visits. Some of this dialogue assumes the farmer is married, even if the farmer is not. Reported upstream https://discord.com/channels/783148418029715487/964558691930091610/1528652735639982203

[Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508) and [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842) both provide a Nectarine tree. As per existing patches in [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508), and upstream's statements, I need to write my own patch to replace the Cornucopia Nectarine with Claire's Nectarine.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Mod Name Tooltip](https://www.nexusmods.com/stardewvalley/mods/50688)
- Added [Perfection Handbook](https://www.nexusmods.com/stardewvalley/mods/45150)

### Updates <!-- omit in toc -->

- Updated [Quest Helper](https://www.nexusmods.com/stardewvalley/mods/41150)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Better Friendship](https://www.nexusmods.com/stardewvalley/mods/10287)
- Updated [Better Ranching](https://www.nexusmods.com/stardewvalley/mods/859)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [Downhill Project - Expanded Map for Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/32872)
- Updated [Ridgeside Rival Hearts - Jeric and Alex](https://www.nexusmods.com/stardewvalley/mods/9558)
- Updated [Once Upon a Fleurine](https://www.nexusmods.com/stardewvalley/mods/33082)
- Updated [Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883)
- Updated [Spouse's Pet Comes Along](https://www.nexusmods.com/stardewvalley/mods/50129)
- Updated [Spouses Move House](https://www.nexusmods.com/stardewvalley/mods/44103)
- Updated [Star Crossed - A Rival Hearts and Marriage Mod](https://www.nexusmods.com/stardewvalley/mods/34252)
- Updated [Woodsman Hurst](https://www.nexusmods.com/stardewvalley/mods/45324)
- Updated [Mizu's Alpaca and Llama](https://www.nexusmods.com/stardewvalley/mods/47417)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - Cooking Recipes](https://www.nexusmods.com/stardewvalley/mods/39057)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Clocks](https://www.nexusmods.com/stardewvalley/mods/47733)
- Updated [Flexible Cooking](https://www.nexusmods.com/stardewvalley/mods/38862)
- Updated [Little Red School House - Students and Teachers](https://www.nexusmods.com/stardewvalley/mods/9695)
- Updated [Extra Animal Configs](https://www.nexusmods.com/stardewvalley/mods/25328)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Xiddav's Tilesheet](https://www.nexusmods.com/stardewvalley/mods/10881)
- Updated [DaisyNiko's Tilesheets](https://www.nexusmods.com/stardewvalley/mods/4736)

### Removals <!-- omit in toc -->

## 0.10.0

**Released:** `30 Sep 2026`

### Info <!-- omit in toc -->

Major update. New Game required.

As per the overwhelming poll response on discord, the [Ecosystem Superpack Expansion](https://www.nexusmods.com/stardewvalley/mods/40376) was removed, and replaced with [Trolley - An Ecosystem Expansion](https://www.nexusmods.com/stardewvalley/mods/48918). This is the primary reason for a new farm event.

Removed [Perfection Tweaker](https://www.nexusmods.com/stardewvalley/mods/8615) as it simply no longer works as intended. Perfection changes will be disabled in other mods where possible, but as not all mods support this, it will now be much harder to get perfection, and claim your golden chicken reward. May Yoba have mercy on you for those meet every villager quests.

Using  [Aba's Universal Loves Begone](https://www.nexusmods.com/stardewvalley/mods/50533) all *Universal* Loves and Likes have been removed from all NPCs. You now need to give the NPC specfic items they like or love. No more spamming the same items for everyone. You'll need to actually pick out gifts they like. The former universally loved items are now treated as neutral items. Yes, some NPCs are now much harder to find loved or liked goods for - this is not a bug.

With [Birthday Knowledge Friendship](https://www.nexusmods.com/stardewvalley/mods/17974) you'll now need 4 hearts with a NPC before their birthday appears on the calender.

[SinZational Speedy Solutions](https://www.nexusmods.com/stardewvalley/mods/37301) is inclyuded, but only for the audio processing improvements. Do not turn on the map caching it breaks several maps. In any case [Stardew Location Preload - Faster Map Loading](https://www.nexusmods.com/stardewvalley/mods/40517) will background load the maps before you need them.

### Known Issues

[Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305) does not support all crop mods. Known affected mods mods include:
- [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197) For example Stone Bramble.
- [East Scarp Remastered](https://www.nexusmods.com/stardewvalley/mods/5787) Missing support for Biteback Melon.
- [Crop Regrowth and Perennial Crops](https://www.nexusmods.com/stardewvalley/mods/4685) No support for any of the season changes.

[Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286) has Kiwi do random farm visits. Some of this dialogue assumes the farmer is married, even if the farmer is not. Reported upstream https://discord.com/channels/783148418029715487/964558691930091610/1528652735639982203

[Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508) and [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842) both provide a Nectarine tree. As per existing patches in [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508), and upstream's statements, I need to write my own patch to replace the Cornucopia Nectarine with Claire's Nectarine.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Trolley - An Ecosystem Expansion](https://www.nexusmods.com/stardewvalley/mods/48918)
- Added [Aba's Universal Loves Begone](https://www.nexusmods.com/stardewvalley/mods/50533)
- Added [Birthday Knowledge Friendship](https://www.nexusmods.com/stardewvalley/mods/17974)
- Added [Spouse's Pet Comes Along](https://www.nexusmods.com/stardewvalley/mods/50129)
- Added [SinZational Speedy Solutions](https://www.nexusmods.com/stardewvalley/mods/37301)

### Updates <!-- omit in toc -->

- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Misc Map Actions Properties - MMAP](https://www.nexusmods.com/stardewvalley/mods/28423)
- Updated [StardewUI Continued](https://www.nexusmods.com/stardewvalley/mods/43861)
- Updated [Livestock Bazaar](https://www.nexusmods.com/stardewvalley/mods/29997)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Extra Animal Configs](https://www.nexusmods.com/stardewvalley/mods/25328)
- Updated [Festival Nudge](https://www.nexusmods.com/stardewvalley/mods/44141)
- Updated [Event Indicators](https://www.nexusmods.com/stardewvalley/mods/41183)
- Updated [Eidee Easy Fishing](https://www.nexusmods.com/stardewvalley/mods/4806)
- Updated [Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305)
- Updated [Spouses Move House](https://www.nexusmods.com/stardewvalley/mods/44103)
- Updated [Little Red School House](https://www.nexusmods.com/stardewvalley/mods/9695)
- Updated [Little Red School House - Students and Teachers](https://www.nexusmods.com/stardewvalley/mods/9695)
- Updated [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [Dwarf Portrait Replacement](https://www.nexusmods.com/stardewvalley/mods/14916)
- Updated [Lani - Custom NPC for Sunberry Village](https://www.nexusmods.com/stardewvalley/mods/32689)
- Updated [Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883)
- Updated [Mizu's Alpaca and Llama](https://www.nexusmods.com/stardewvalley/mods/47417)
- Updated [Mizu's Buffalo](https://www.nexusmods.com/stardewvalley/mods/45940)
- Updated [Mizu's Capybara](https://www.nexusmods.com/stardewvalley/mods/46817)
- Updated [Mizu's Deer](https://www.nexusmods.com/stardewvalley/mods/45939)
- Updated [Mizu's Dodo](https://www.nexusmods.com/stardewvalley/mods/45533)
- Updated [Mizu's Emu](https://www.nexusmods.com/stardewvalley/mods/46819)
- Updated [Mizu's Peafowl](https://www.nexusmods.com/stardewvalley/mods/45161)
- Updated [Mizu's Phoenix](https://www.nexusmods.com/stardewvalley/mods/46295)
- Updated [Mizu's Quail](https://www.nexusmods.com/stardewvalley/mods/25028)
- Updated [Mizu's Reindeer](https://www.nexusmods.com/stardewvalley/mods/45763)
- Updated [Mizu's Turkey](https://www.nexusmods.com/stardewvalley/mods/25071)
- Updated [Mizu's Yak](https://www.nexusmods.com/stardewvalley/mods/46466)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Susan of Emerald Farm - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/45990)
- Updated [Woodsman Hurst](https://www.nexusmods.com/stardewvalley/mods/45324)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)

### Removals <!-- omit in toc -->

- Removed [Mizu's Goose](https://www.nexusmods.com/stardewvalley/mods/45160)
- Removed [Ecosystem Superpack Expansion](https://www.nexusmods.com/stardewvalley/mods/40376)
- Removed [Perfection Tweaker](https://www.nexusmods.com/stardewvalley/mods/8615)

## 0.9.2

**Released:** `28 Jul 2026`

### Info <!-- omit in toc -->

[Creative Differences](https://www.nexusmods.com/stardewvalley/mods/13437) has been updated. If you had the broken 6 heart event you can retrigger it by typing `debug ebi 134371003` into the SMAPI console.

[Event Limiter](https://www.nexusmods.com/stardewvalley/mods/10735) has a new hotkey `L` - pressing this temporarily disabled the event limiter. This may be helpful with multi-event mods that are yet to be whitelisted.

[Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883) now includes a lot of content for Linus.

### Known Issues

[Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305) does not support all crop mods. Known affected mods mods include:
- [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197) For example Stone Bramble.
- [East Scarp Remastered](https://www.nexusmods.com/stardewvalley/mods/5787) Missing support for Biteback Melon.
- [Crop Regrowth and Perennial Crops](https://www.nexusmods.com/stardewvalley/mods/4685) No support for any of the season changes.

[Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286) has Kiwi do random farm visits. Some of this dialogue assumes the farmer is married, even if the farmer is not. Reported upstream https://discord.com/channels/783148418029715487/964558691930091610/1528652735639982203

[Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508) and [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842) both provide a Nectarine tree. As per existing patches in [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508), and upstream's statements, I need to write my own patch to replace the Cornucopia Nectarine with Claire's Nectarine.

[Ecosystem Superpack Expansion](https://www.nexusmods.com/stardewvalley/mods/40376) has been removed from Nexus. It is no longer possible to fix bugs in this mod. There is a replacement mod, but **it is not** compatible. Removing this mod, is a new farm event. Replacing it is a new farm event. Keeping it is unsupported.

### Modifications <!-- omit in toc -->

- Edited [A Pelican Town](https://www.nexusmods.com/stardewvalley/mods/14585). Event `14585652` has a broken string. It wants `14585652.031` but that does not exist. `14585652.31` looks like the closest match. Rename `14585652.31` to `14585652.031` to fix the event. Reported upstream https://www.nexusmods.com/stardewvalley/mods/14585?tab=bugs
- Edited [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852). Jellyfish event year 2 has a broken string. It wants `2summer28s.APTAshida` but that does not exist. `2summer28.APTAshida` looks like the closest match. Edit event to point to `2summer28.APTAshida`. Reported upstream https://www.nexusmods.com/stardewvalley/mods/24852?tab=bugs
- Edited [Seasonal Outfits for Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/18202). Corine's Spirit's Eve Year 2 event has a broken string. It wants `piritEve.Corine_spouse.2-8heart` but that does not exist. `SpiritEve.Corine.2-8heart` looks like the closest match. Edit event to point to `SpiritEve.Corine.2-8heart`. Reported upstream https://discord.com/channels/783148418029715487/964558691930091610/1528656329403666542

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Creative Differences](https://www.nexusmods.com/stardewvalley/mods/13437)
- Updated [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842)
- Updated [Marigold - The Romanceable Crop Fairy](https://www.nexusmods.com/stardewvalley/mods/42996)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Misc Map Actions Properties - MMAP](https://www.nexusmods.com/stardewvalley/mods/28423)
- Updated [Xiddav's Tilesheet](https://www.nexusmods.com/stardewvalley/mods/10881)
- Updated [Event Limiter](https://www.nexusmods.com/stardewvalley/mods/10735)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Extra Animal Configs](https://www.nexusmods.com/stardewvalley/mods/25328)
- Updated [Susan of Emerald Farm - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/45990)
- Updated [Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883)

### Removals <!-- omit in toc -->

## 0.9.1

**Released:** `5 Jul 2026`

### Info <!-- omit in toc -->

Created a new local patch for [Flexible Cooking](https://www.nexusmods.com/stardewvalley/mods/38862) to revert sashimi changes. You can once again make sashimi from crab pot "fish". This isn't realistic, but these fish are so low value, it's actually more profitable to use them for quests. This is still balanced by [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681) capping full cooking experience to the first 10 made.

Updated the Bustling Valley consistency patch for duplicate names in Sunberry crops.

Updated the Bustling Valley event limiter glue mod for multi-part events in Sunberry.

There is a new NPC in this update. For the first day after adding a new NPC they have no schedule. This will automatically correct on the second day. This is NOT a bug.

Fix Livestock menu issues by updating Livestock Bazaar and switching to Stardew UI Continued.

### Known Issues

[Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305) does not support all crop mods. Known affected mods mods include:
- [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197) For example Stone Bramble.
- [East Scarp Remastered](https://www.nexusmods.com/stardewvalley/mods/5787) Missing support for Biteback Melon.
- [Crop Regrowth and Perennial Crops](https://www.nexusmods.com/stardewvalley/mods/4685) No support for any of the season changes.

### Modifications <!-- omit in toc -->

- Local Patch [Flexible Cooking](https://www.nexusmods.com/stardewvalley/mods/38862)

### Additions <!-- omit in toc -->

- Added [Claire the Part-Timer - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/47842)
- Added [StardewUI Continued](https://www.nexusmods.com/stardewvalley/mods/43861)

### Updates <!-- omit in toc -->

- Updated [Livestock Bazaar](https://www.nexusmods.com/stardewvalley/mods/29997)
- Updated [Little Red School House - Students and Teachers](https://www.nexusmods.com/stardewvalley/mods/9695)
- Updated [Visible Pond Fish](https://www.nexusmods.com/stardewvalley/mods/47433)
- Updated [Miss Coriel's Unique Courtship Response CORE](https://www.nexusmods.com/stardewvalley/mods/8284)
- Updated [Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Festival Nudge](https://www.nexusmods.com/stardewvalley/mods/44141)
- Updated [Marriage Overhaul](https://www.nexusmods.com/stardewvalley/mods/47395)
- Updated [Quest Services](https://www.nexusmods.com/stardewvalley/mods/47585)

### Removals <!-- omit in toc -->

## 0.9.0

**Released:** `21 Jun 2026`

### Info <!-- omit in toc -->

Major update. New Game required.

[SMAPI](https://smapi.io/) has updated to 4.5.1 - this now includes an **online** malicious mods check. This is helpful if you have chosen to customise the list. (I can't offer support for customised versions of this list.).

This now uses [East Scarp Remastered](https://www.nexusmods.com/stardewvalley/mods/5787). NPCs have been updated, new NPCs added, and there are updated maps. Please don't rush through the East Scarp content. Now includes new maps, new crops, new forage, new farm animals, new quests, custom weddings and much, much more.

Where possible, Animal NPCs no longer count as friends.

Trees can hold up to 28 fruit, so now you don't need to check them every 3 days.

Maps preload in the background as you travel around. This smooths out transitions when changing maps.

Kent and Jodi have a lot more content to flesh them out.

Many (but not all!) recipes are now more flexible with the ingredients they accept. For example, if a recipe requires cheese, but all you have is goat cheese, in most cases, you can now use goat cheese instead.

Most events are have an indicator before you trigger them.

The community centre becomes useable once completed, with a working kitchen, spinning wheel, dye pots, anvil and more.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [PC's Tilesheets](https://www.nexusmods.com/stardewvalley/mods/38116)
- Added [Lenient Stashing - Add to Existing Stacks Change](https://www.nexusmods.com/stardewvalley/mods/34816)
- Added [Total Level Affected by Spacecore Skill](https://www.nexusmods.com/stardewvalley/mods/37753)
- Added [Stardew Location Preload - Faster Map Loading](https://www.nexusmods.com/stardewvalley/mods/40517)
- Added [Fruit Tree Accumulation](https://www.nexusmods.com/stardewvalley/mods/40575)
- Added [No More Floor Fish - Jodi Event Edit](https://www.nexusmods.com/stardewvalley/mods/31246)
- Added [Kent Gets Therapy - 3 Heart Event Edit](https://www.nexusmods.com/stardewvalley/mods/14535)
- Added [Rekindle - A Kent and Jodi Event Expansion](https://www.nexusmods.com/stardewvalley/mods/39795)
- Added [Shopkeeper Leela - Pierre's Competition (CP)](https://www.nexusmods.com/stardewvalley/mods/39490)
- Added [Downhill Project - Expanded Map for Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/32872)
- Added [Flexible Cooking](https://www.nexusmods.com/stardewvalley/mods/38862)
- Added [Custom Museum Framework (CMF)](https://www.nexusmods.com/stardewvalley/mods/34530)
- Added [Ecosystem Superpack Expansion](https://www.nexusmods.com/stardewvalley/mods/40376)
- Added [Sharogg's Panoramas (MMAP)](https://www.nexusmods.com/stardewvalley/mods/36778)
- Added [Misc Map Actions Properties - MMAP](https://www.nexusmods.com/stardewvalley/mods/28423)
- Added [Do You Do Poisson](https://www.nexusmods.com/stardewvalley/mods/41203)
- Added [Dynamic Reflections](https://www.nexusmods.com/stardewvalley/mods/12831)
- Added [NPC Relationship Tags](https://www.nexusmods.com/stardewvalley/mods/40276)
- Added [Automatic In-Law Relationship Tags](https://www.nexusmods.com/stardewvalley/mods/40276)
- Added [Automatic Friend Relationship Tags](https://www.nexusmods.com/stardewvalley/mods/40276)
- Added [Event Indicators](https://www.nexusmods.com/stardewvalley/mods/41183)
- Added [Festival Nudge](https://www.nexusmods.com/stardewvalley/mods/44141)
- Added [Duplicate Saves](https://www.nexusmods.com/stardewvalley/mods/41638)
- Added [Spouses Move House](https://www.nexusmods.com/stardewvalley/mods/44103)
- Added [Star Crossed - A Rival Hearts and Marriage Mod](https://www.nexusmods.com/stardewvalley/mods/34252)
- Added [Ridgeside Rival Hearts - Jeric and Alex](https://www.nexusmods.com/stardewvalley/mods/9558)
- Added [Ridgeside Rival Hearts - Sam and Alissa](https://www.nexusmods.com/stardewvalley/mods/9022)
- Added [Useable Community Center](https://www.nexusmods.com/stardewvalley/mods/25125)
- Added [Minecart Travel Menu](https://www.nexusmods.com/stardewvalley/mods/47476)
- Added [Pelican Town Expanded](https://www.nexusmods.com/stardewvalley/mods/46883)
- Added [Luau Soup Customizer](https://www.nexusmods.com/stardewvalley/mods/40494)
- Added [Special Power Utilities](https://www.nexusmods.com/stardewvalley/mods/22300)
- Added [Extra Animal Configs](https://www.nexusmods.com/stardewvalley/mods/25328)
- Added [Mizu's Reindeer](https://www.nexusmods.com/stardewvalley/mods/45763)
- Added [Mizu's Buffalo](https://www.nexusmods.com/stardewvalley/mods/45940)
- Added [Mizu's Yak](https://www.nexusmods.com/stardewvalley/mods/46466)
- Added [Mizu's Deer](https://www.nexusmods.com/stardewvalley/mods/45939)
- Added [Mizu's Phoenix](https://www.nexusmods.com/stardewvalley/mods/46295)
- Added [Mizu's Goose](https://www.nexusmods.com/stardewvalley/mods/45160)
- Added [Mizu's Turkey](https://www.nexusmods.com/stardewvalley/mods/25071)
- Added [Mizu's Peafowl](https://www.nexusmods.com/stardewvalley/mods/45161)
- Added [Appleseed's Lathe](https://www.nexusmods.com/stardewvalley/mods/46186)
- Added [Mizu's Dodo](https://www.nexusmods.com/stardewvalley/mods/45533)
- Added [Mizu's Capybara](https://www.nexusmods.com/stardewvalley/mods/46817)
- Added [Mizu's Alpaca and Llama](https://www.nexusmods.com/stardewvalley/mods/47417)
- Added [Mizu's Emu](https://www.nexusmods.com/stardewvalley/mods/46819)
- Added [Mizu's Quail](https://www.nexusmods.com/stardewvalley/mods/25028)
- Added [Paddy Fields](https://www.nexusmods.com/stardewvalley/mods/34254)
- Added [Swimming Pool](https://www.nexusmods.com/stardewvalley/mods/35900)
- Added [Background Tick Throttler](https://www.nexusmods.com/stardewvalley/mods/41920)
- Added [NPC Map Locations - No More Lag](https://www.nexusmods.com/stardewvalley/mods/42199)
- Added [Automate - No More Lag](https://www.nexusmods.com/stardewvalley/mods/41945)
- Added [Xiddav's Tilesheet](https://www.nexusmods.com/stardewvalley/mods/10881)
- Added [Little Red School House](https://www.nexusmods.com/stardewvalley/mods/9695)
- Added [Woodsman Hurst](https://www.nexusmods.com/stardewvalley/mods/45324)
- Added [Wood-fired Fish Smoker](https://www.nexusmods.com/stardewvalley/mods/47187)
- Added [Quest Helper](https://www.nexusmods.com/stardewvalley/mods/41150)
- Added [Livestock Bazaar - Custom Animal Shops Framework](https://www.nexusmods.com/stardewvalley/mods/29997)
- Added [Schedule Viewer](https://www.nexusmods.com/stardewvalley/mods/19305)
- Added [Rose and the Alchemist](https://www.nexusmods.com/stardewvalley/mods/32385)
- Added [Marigold - The Romanceable Crop Fairy](https://www.nexusmods.com/stardewvalley/mods/42996)
- Added [Susan of Emerald Farm - SVE Standalone NPC](https://www.nexusmods.com/stardewvalley/mods/45990)
- Added [Marriage Overhaul](https://www.nexusmods.com/stardewvalley/mods/47395)
- Added [Visible Pond Fish](https://www.nexusmods.com/stardewvalley/mods/47433)
- Added [Clocks](https://www.nexusmods.com/stardewvalley/mods/47733)
- Added [Standardized Seed Sprites](https://www.nexusmods.com/stardewvalley/mods/21305)
- Added [Quest Services](https://www.nexusmods.com/stardewvalley/mods/47585)
- Added [Cornucopia - Cooking Recipes](https://www.nexusmods.com/stardewvalley/mods/39057)

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197)
- Updated [Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883)
- Updated [Metalcore Goes Cottagecore](https://www.nexusmods.com/stardewvalley/mods/29995)
- Updated [Nora The Herpetologist](https://www.nexusmods.com/stardewvalley/mods/18176)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [The Last Smoluanu - A Dwarf Expansion](https://www.nexusmods.com/stardewvalley/mods/9642)
- Updated [A Pelican Town](https://www.nexusmods.com/stardewvalley/mods/14585)
- Updated [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852)
- Updated [Creative Differences](https://www.nexusmods.com/stardewvalley/mods/13437)
- Updated [Lumisteria Visit Mount Vapius](https://www.nexusmods.com/stardewvalley/mods/9600)
- Updated [Ayeisha - The Postal Worker](https://www.nexusmods.com/stardewvalley/mods/6427)
- Updated [Community Center Reimagined](https://www.nexusmods.com/stardewvalley/mods/6966)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Growable Forage and Crop Bushes](https://www.nexusmods.com/stardewvalley/mods/20340)
- Updated [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246)
- Updated [Mini Obelisk (Alternative Textures version)](https://www.nexusmods.com/stardewvalley/mods/12571)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Custom Companions](https://www.nexusmods.com/stardewvalley/mods/8626)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Expanded Preconditions Utility](https://www.nexusmods.com/stardewvalley/mods/6529)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Hay Bales as Silos](https://www.nexusmods.com/stardewvalley/mods/5151)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Sit N' Relax Rest Your Butt](https://www.nexusmods.com/stardewvalley/mods/7336)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Upgrade Empty Cabins](https://www.nexusmods.com/stardewvalley/mods/5253)
- Updated [Automatic Gates](https://www.nexusmods.com/stardewvalley/mods/3109)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Miss Coriel's Unique Courtship Response CORE](https://www.nexusmods.com/stardewvalley/mods/8284)
- Updated [Object Product Display](https://www.nexusmods.com/stardewvalley/mods/18365)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Eidee Easy Fishing](https://www.nexusmods.com/stardewvalley/mods/4806)
- Updated [Egg Festival Winner Randomized](https://www.nexusmods.com/stardewvalley/mods/8574)

### Removals <!-- omit in toc -->

- Removed [Juliet and Jessie the Joja Clerks](https://www.nexusmods.com/stardewvalley/mods/6398) in East Scarp Remastered now
- Removed [Professor Jasper Thomas](https://www.nexusmods.com/stardewvalley/mods/5599) in East Scarp Remastered now
- Removed [Jade](https://www.nexusmods.com/stardewvalley/mods/5559) in East Scarp Remastered now
- Removed [Fievel Goes East Scarp - Hat Mouse NPC](https://www.nexusmods.com/stardewvalley/mods/17315)
- Removed [Mister Ginger (cat NPC)](https://www.nexusmods.com/stardewvalley/mods/5295)
- Removed [Ranger Taro - Custom NPC](https://www.nexusmods.com/stardewvalley/mods/30445)
- Removed [FIASA - a mini expansion](https://www.nexusmods.com/stardewvalley/mods/33880)
- Removed [Sword and Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369)
- Removed [Spacecore Luck Skill](https://www.nexusmods.com/stardewvalley/mods/28103)
- Removed [Anniversary on Calendar](https://www.nexusmods.com/stardewvalley/mods/8351)

## 0.8.18

**Released:** `25 Feb 2026`

### Info <!-- omit in toc -->

The Bustling Valley 0.8.x is transitioning to maintenance mode. Updates from now on are limited to non-npc mods, and bugfixes only.

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)


## 0.8.17

**Released:** `2 Jan 2026`

### Info <!-- omit in toc -->

The Bustling Valley 0.8.x is transitioning to maintenance mode. Updates from now on are limited to non-npc mods, and bugfixes only.

### Updates <!-- omit in toc -->

- Updated [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246)
- Updated [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Updated [Custom Companions](https://www.nexusmods.com/stardewvalley/mods/8626)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Sit N' Relax Rest Your Butt](https://www.nexusmods.com/stardewvalley/mods/7336)


## 0.8.16

**Released:** `30 Nov 2025`

### Info <!-- omit in toc -->

The Bustling Valley 0.8.x is transitioning to maintenance mode. Updates from now on are limited to non-npc mods, and bugfixes only.

### Updates <!-- omit in toc -->

- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Updated [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Spacecore Luck Skill](https://www.nexusmods.com/stardewvalley/mods/28103)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)

## 0.8.15

**Released:** `27 Oct 2025`

### Info <!-- omit in toc -->

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Updated [SpaceCore](https://www.nexusmods.com/stardewvalley/mods/1348)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Morris Redeemed](https://www.nexusmods.com/stardewvalley/mods/12667)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)

### Removals <!-- omit in toc -->

## 0.8.14

**Released:** `30 Sep 2025`

### Info <!-- omit in toc -->

The [HxW Buildable Tea Shop](https://www.nexusmods.com/stardewvalley/mods/28730) and [HxW Tea Conservatory](https://www.nexusmods.com/stardewvalley/mods/28723) have been removed.

**BEFORE UPDATING** empty these buildings **completely**. Store the contents somewhere else. Then visit Robin and destroy the buildings. Finish the day, save the game, and only then update. If you do not, you will break your save.

[Upgrade Empty Cabins](https://www.nexusmods.com/stardewvalley/mods/5253) has updated. You can now open the starter gift box in any cabin, and you can now upgrade cabins placed outside the farm too.

[Show Birthdays](https://www.nexusmods.com/stardewvalley/mods/7495) is using the [Unofficial Patch](https://github.com/NovitoFR/Traktori7-StardewValleyMods/releases/tag/ShowBirthdays-1.3.1-unofficial.2-asuleath) to cycle through multiple birthdays on the calendar. Lookup Anything will not show their details. Find what they like via the social tab instead.

[Water Bot](https://www.nexusmods.com/stardewvalley/mods/8167) will now refill the watering can when done, and recalculate optimal paths if the watering can is refilled.

### Modifications <!-- omit in toc -->

- Fixed Morris and Kenzie stand in the same place in the Luau on odd years. Patch should only apply after Morris is unlocked, and on odd years only. This is untested, as Morris is not unlocked in my test game yet. 

### Additions <!-- omit in toc -->

- Added [Show Birthdays](https://www.nexusmods.com/stardewvalley/mods/7495)

### Updates <!-- omit in toc -->

- Updated [Expanded Preconditions Utility](https://www.nexusmods.com/stardewvalley/mods/6529)
- Updated [Hay Bales as Silos](https://www.nexusmods.com/stardewvalley/mods/5151)
- Updated [Upgrade Empty Cabins](https://www.nexusmods.com/stardewvalley/mods/5253)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Complimentary Clinic Coffee](https://www.nexusmods.com/stardewvalley/mods/36898)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Water Bot](https://www.nexusmods.com/stardewvalley/mods/8167)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)

### Removals <!-- omit in toc -->

- Removed [HxW Buildable Tea Shop](https://www.nexusmods.com/stardewvalley/mods/28730)
- Removed [HxW Tea Conservatory](https://www.nexusmods.com/stardewvalley/mods/28723)

## 0.8.13

**Released:** `7 Sep 2025`

### Info <!-- omit in toc -->

[Complimentary Clinic Coffee](https://www.nexusmods.com/stardewvalley/mods/36898) gives you a reason to drop into the clinic! Pick up a free cup of coffee while you are there.

Items sold directly to vendors now count towards the [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299) competition. But remember, Pierre still takes credit for your good produce, and blames you when he sells expired stuff - so maybe consider only selling to Willy or other stores.

Using [Perfection Tweaker](https://www.nexusmods.com/stardewvalley/mods/8615) the conditions for perfection have been readjusted.

 - Produce & Forage Shipped - 154 (Same as vanilla)
 - Obelisks on Farm	- True (Same as vanilla)
 - Golden Clock on Farm	- True (Same as vanilla)
 - Monster Slayer Hero - True (Same as vanilla)
 - Great Friends - 90 **(Almost three times as vanilla)**
 - Found All Stardrops - True (Same as vanilla)
 - Cooking Recipes Made	- 81 (Same as vanilla)
 - Crafting Recipes Made - 149 (Same as vanilla)
 - Fish Caught - 72 (Same as vanilla)
 - Golden Walnuts Found	- 130 (Same as vanilla)

There are more than 100 friendable NPCs in this list, so you don't have to be friends with everyone. But this should encourage players to discover all the different NPC stories and events.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Perfection Tweaker](https://www.nexusmods.com/stardewvalley/mods/8615)
- Added [NPC Tokens for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/23637)
- Added [Button's Extra Trigger Action Stuff (BETAS)](https://www.nexusmods.com/stardewvalley/mods/27100)
- Added [Complimentary Clinic Coffee](https://www.nexusmods.com/stardewvalley/mods/36898)

### Updates <!-- omit in toc -->

- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [Unique Winter Star](https://www.nexusmods.com/stardewvalley/mods/14709)
- Updated [Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Spacecore Luck Skill](https://www.nexusmods.com/stardewvalley/mods/28103)
- Updated [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Personal Combat Drone Redux](https://www.nexusmods.com/stardewvalley/mods/18224)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)

### Removals <!-- omit in toc -->

## 0.8.12

**Released:** `1 Aug 2025`

### Info <!-- omit in toc -->

This is a no-change rebuild of 0.8.11 to fix compatibility with the GoG release.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

### Removals <!-- omit in toc -->

## 0.8.11

**Released:** `30 Jul 2025`

### Info <!-- omit in toc -->

[SMAPI](https://smapi.io/) has updated to 4.3.2 - this now includes a malicious mods blacklist. This is helpful if you have chosen to customise the list. (I can't offer support for customised versions of this list.) IT also has performance improvements.

[Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842) has changed Sea Salt. It is no longer a mineral, this should fix donation issues with the museum. You can still use it in the crystalarium.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Yagisan's Willy Shop Expanded](https://www.nexusmods.com/stardewvalley/mods/23395)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)
- Updated [HxW Tilesheets](https://www.nexusmods.com/stardewvalley/mods/20139)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [DaisyNiko's Tilesheets](https://www.nexusmods.com/stardewvalley/mods/4736)

### Removals <!-- omit in toc -->

## 0.8.10

**Released:** `29 Jun 2025`

### Info <!-- omit in toc -->

[Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369) - This is a pretty major bugfixing update. There is no content, but there is one notable gameplay loop change: Aether will now regenerate. Once you receive the grimoire from Solomon (it used to unlock the research menu, which is now depreciated) it will instead trigger passive Aether restoration that will improve as your spellcasting skills do.

[Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883) - Special order duration has been fixed - they shouldn't expire and lock people out of Eli and Dylan's later events now. A coin sign has been added to Mouse's shop, which should hopefully be more intuitive (you won't need to click on a blank wall to access the shop anymore). Crop IDs have changed. You'll need to harvest and sell broken crops, and buy replacement seeds at Mouse's shop.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369)
- Updated [Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Creative Differences](https://www.nexusmods.com/stardewvalley/mods/13437)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Alecto the Witch](https://www.nexusmods.com/stardewvalley/mods/10671)
- Updated [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197)
- Updated [Dwarf Portrait Replacement](https://www.nexusmods.com/stardewvalley/mods/14916)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)

### Removals <!-- omit in toc -->

## 0.8.9

**Released:** `2 Jun 2025`

### Info <!-- omit in toc -->

Downgraded [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357) to fix non-functional ore mining.

[Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852) NPC schedules have been updated.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Downgraded [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [SpaceCore](https://www.nexusmods.com/stardewvalley/mods/1348)
- Updated [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852)

### Removals <!-- omit in toc -->

## 0.8.8

**Released:** `24 May 2025`

### Info <!-- omit in toc -->

[East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787) has had some map updates.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Ranger Taro (VMV Version)](https://www.nexusmods.com/stardewvalley/mods/30445)
- Added [FIASA - a mini expansion (Platonic Version)](https://www.nexusmods.com/stardewvalley/mods/33880)
- Added [Metalcore Goes Cottagecore](https://www.nexusmods.com/stardewvalley/mods/29995)
- Added [Bear Family Custom NPCs](https://www.nexusmods.com/stardewvalley/mods/16197)

### Updates <!-- omit in toc -->

- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Lumisteria Visit Mount Vapius](https://www.nexusmods.com/stardewvalley/mods/9600)
- Updated [Morris Redeemed](https://www.nexusmods.com/stardewvalley/mods/12667)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Romanced NPCs in CC Ceremony](https://www.nexusmods.com/stardewvalley/mods/9561)
- Updated [Romanced NPCs in CC Ceremony RSV](https://www.nexusmods.com/stardewvalley/mods/10261)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Nora The Herpetologist](https://www.nexusmods.com/stardewvalley/mods/18176)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)

### Removals <!-- omit in toc -->

## 0.8.7

**Released:** `29 Apr 2025`

### Info <!-- omit in toc -->

The major change in this release is the removal of [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600). This mod is under such rapid development and changes, I can't do it, or The Bustling Valley justice, by shipping a release that I know will be replaced almost immediately.

To remove extra tools from this mod, build a chest. Go to the secret woods. Chop down a hardwood stump. Place the chest in the **exact** spot the hardwood stump was. Now put the tools in the chest. Overnight the stump will respawn destroying the chest and the tools.

I am open to including it again, once it becomes much more stable.

[Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299) now includes a Partial Freshness feature. Items will not instantly become stale overnight. Fridges/Mini-Fridges can now also slow the freshness decay rate.

The specific Farm Fresh competition you now get each month is now randomised.

Please don't forget that competing in the Farm Fresh Produce competitions is entirely optional and there is no penalty for ignoring them, if it's one you don't like. 

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369)
- Updated [Ayeisha - The Postal Worker](https://www.nexusmods.com/stardewvalley/mods/6427)

### Removals <!-- omit in toc -->

- Removed [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Removed [PoohCore](https://www.nexusmods.com/stardewvalley/mods/22941)
- Removed [Secret Note Framework](https://www.nexusmods.com/stardewvalley/mods/25055)

## 0.8.6

**Released:** `31 Mar 2025`

### Info <!-- omit in toc -->

- Visit Mount Vapius polished gems and earrings now count towards jewellers category in Fresh Farm Produce.
- Passerby Cemetery has had significant updates. It is intentionally kept at 2.5.3 for this release.
  - You need to reset all Passerby Cemetery maps. Visit each map, press `v`, select `Terrain` and `Bush` options. Then select reset.
  - Dodo's were renamed. Sell all the errored animals.
  - Dodo eggs were renamed. Sell all the errored eggs.
  - Replacement eggs can be bought from Crank in Passerby Cliffs.
  - Goud now need to be in a Tropical Coup.
  - Stardrop Saloon events are now in Turnabout Saloon.
- HxW Bakery and Cafe Furniture added left and right versions of countertops. This will cause some item errors. Please trash these error items and place new ones.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Lumisteria Visit Mount Vapius](https://www.nexusmods.com/stardewvalley/mods/9600)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Secret Note Framework](https://www.nexusmods.com/stardewvalley/mods/25055)
- Updated [Mail Framework Mod](https://www.nexusmods.com/stardewvalley/mods/1536)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [HxW Tilesheets](https://www.nexusmods.com/stardewvalley/mods/20139)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [The Last Smoluanu - A Dwarf Expansion](https://www.nexusmods.com/stardewvalley/mods/9642)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [HxW Bakery and Cafe Furniture](https://www.nexusmods.com/stardewvalley/mods/9991)

### Removals <!-- omit in toc -->

- Removed [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)

## 0.8.5

**Released:** `23 Feb 2025`

### Info <!-- omit in toc -->

- Yagisan's Event Limiter glue has had a massive update, whitelisting to the best of my ability:
  - All Ridgeside Village repeatable events.
  - All Ridgeside Village Spirit Realm events.
  - All Ridgeside Village Greenhouse events.
  - All Ridgeside Village Special Order events.
  - All Ridgeside Village Heart related multipart events.
  - All Time limited vanilla events.
  - All Sword & Sorcery - Final Encounter events
  - All Passerby Cemetery Story events
- Yagisan's - TBV Consistency Patch has renamed more duplicate name items.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Haystack Silo (AT Version)](https://www.nexusmods.com/stardewvalley/mods/30005)
- Added [Seasonal Doghouses and Pet Bowls for Vanilla](https://www.nexusmods.com/stardewvalley/mods/31792)

### Updates <!-- omit in toc -->

- Updated [Unique Winter Star - Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/30294)
- Updated [Community Park Decorations for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/31367)
- Updated [Bathroom Furniture for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/25536)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [HxW Tilesheets](https://www.nexusmods.com/stardewvalley/mods/20139)
- Updated [HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)

### Removals <!-- omit in toc -->

## 0.8.4

**Released:** `17 Feb 2025`

### Info <!-- omit in toc -->

- Mount Vapius Cliffs needs a terrain reset in this release. The map changed.
- Polished Gemstones are no longer in the category gems. This is a bugfix change for collections.
- Passerby Cemetary needs a terrain reset in this release. The map changed.
- New map. Passerby Road to the left of where the Bookworm Mobile was. Some events moved here.
- Community Park Decorations for Content Patcher allows you to build Market Stalls. They have a small selection of items for sale.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added Yagisan's - Lore Friendly Joja Mart
- Added Yagisan's - TBV Consistency Patch
- Added [Movie Theater Furniture for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/26479)
- Added [Community Park Decorations for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/31367)
- Added [Pirate Furniture and Decorations for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/25536)
- Added [Bathroom Furniture for Content Patcher](https://www.nexusmods.com/stardewvalley/mods/25536)

### Updates <!-- omit in toc -->

- Updated [Upgrade Empty Cabins](https://www.nexusmods.com/stardewvalley/mods/5253)
- Updated [StardewUI](https://www.nexusmods.com/stardewvalley/mods/28870)
- Updated [Secret Note Framework](https://www.nexusmods.com/stardewvalley/mods/25055)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Professor Jasper Thomas](https://www.nexusmods.com/stardewvalley/mods/5599)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Abilities - Experience Bars 1.6](https://www.nexusmods.com/stardewvalley/mods/22751)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Unique Winter Star](https://www.nexusmods.com/stardewvalley/mods/14709)
- Updated [Lumisteria Visit Mount Vapius](https://www.nexusmods.com/stardewvalley/mods/9600)
- Updated [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Water Bot](https://www.nexusmods.com/stardewvalley/mods/8167)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Nora The Herpetologist](https://www.nexusmods.com/stardewvalley/mods/18176)
- Updated [Alecto the Witch](https://www.nexusmods.com/stardewvalley/mods/10671)
- Updated [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)

### Removals <!-- omit in toc -->

## 0.8.3

**Released:** `23 Jan 2025`

### Info <!-- omit in toc -->

- Passerby Cliffs needs a terrain reset in this release. The map changed.
- Ancient Graveyard needs a terrain reset in this release. The map changed.
- Sword and Sorcery had a major update. The Paladin skill should now unlock early. This includes existing farmers.
- Has Eli or Dylan duplicated? In the SMAPI console type **debug killnpc Nova.Eli** or **debug killnpc Nova.Dylan** - they will be fixed the next day.
- Economy changes have been clarified in the tutorial emails. Please view them from the collections tab to see the updated information.
- Hay bales now work anywhere, not just the main farm. Go on, stock up on all that hay.
- Cabin upgrades are now always instant, but still apply the upgrade costs.
- You can now move beds in any empty cabin.
- You can now change the appearance of any empty cabin through Robin's menu.

### Modifications <!-- omit in toc -->

- Updated Alternative Textures configuration. Beets, Cauliflower are no longer changed. Fixes invisible regrowing crops.
- Updated RSV Performance Patch
- Updated TBV Event Limited Glue to Content Patcher 2.4.0
- Updated Snow Covered Craftables Patch to Content Patcher 2.4.0

### Additions <!-- omit in toc -->

- Added [Unique Winter Star - Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/30294)
- Added [Abilities - Experience Bars 1.6](https://www.nexusmods.com/stardewvalley/mods/22751)
- Added [Trinket Tinker](https://www.nexusmods.com/stardewvalley/mods/29073)
- Added Yagisan's TBV Festival Megapatch

### Updates <!-- omit in toc -->

- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883)
- Updated [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Updated [Stardew Progress](https://www.nexusmods.com/stardewvalley/mods/9786)
- Updated [StardewUI](https://www.nexusmods.com/stardewvalley/mods/28870)
- Updated [Expanded Storage](https://www.nexusmods.com/stardewvalley/mods/7431)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Mister Ginger](https://www.nexusmods.com/stardewvalley/mods/5295)
- Updated [Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369)
- Updated [Morris Redeemed (NPC Expansion)](https://www.nexusmods.com/stardewvalley/mods/12667)
- Updated [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Updated [Autonomals](https://www.nexusmods.com/stardewvalley/mods/22879)
- Updated [Better Honey Mead](https://www.nexusmods.com/stardewvalley/mods/22848)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [DaisyNiko's Tilesheets](https://www.nexusmods.com/stardewvalley/mods/4736)
- Updated [Unique Gift Dialogues Expanded](https://www.nexusmods.com/stardewvalley/mods/21501)
- Updated [Dwarf Portrait Replacement](https://www.nexusmods.com/stardewvalley/mods/14916)
- Updated [Yagisan's Willy Shop Expanded](https://www.nexusmods.com/stardewvalley/mods/23395)
- Updated [Demetrius Visits Farm Cave Redux](https://www.nexusmods.com/stardewvalley/mods/17575)
- Updated [Community Center Reimagined](https://www.nexusmods.com/stardewvalley/mods/6966)
- Updated [Mister Ginger (cat NPC)](https://www.nexusmods.com/stardewvalley/mods/6966)
- Updated [The Last Smoluanu - A Dwarf Expansion](https://www.nexusmods.com/stardewvalley/mods/9642)
- Updated [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [Expanded Preconditions Utility](https://www.nexusmods.com/stardewvalley/mods/6529)
- Updated [Hay Bales as Silos](https://www.nexusmods.com/stardewvalley/mods/5151)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Upgrade Empty Cabins](https://www.nexusmods.com/stardewvalley/mods/5253)

### Removals <!-- omit in toc -->

## 0.8.2

**Released:** `22 Dec 2024`

### Info <!-- omit in toc -->

Requires Stardew Valley 1.6.15

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [A Pelican Town](https://www.nexusmods.com/stardewvalley/mods/14585)
- Updated [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)

### Removals <!-- omit in toc -->

- Removed [FauxCore](https://www.nexusmods.com/stardewvalley/mods/20618)

## 0.8.1

**Released:** `18 Dec 2024`

### Info <!-- omit in toc -->

### Modifications <!-- omit in toc -->

- Updated the in-game tutorial.

### Additions <!-- omit in toc -->

- Added [Remapping](https://www.nexusmods.com/stardewvalley/mods/29049)
- Added [Cross-Mod Compatibility Tokens (CMCT)](https://www.nexusmods.com/stardewvalley/mods/28284)

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [FauxCore](https://www.nexusmods.com/stardewvalley/mods/20618)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Updated [Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883)
- Updated [Unique Gift Dialogues Expanded](https://www.nexusmods.com/stardewvalley/mods/21501)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Seasonal Wedding Arch](https://www.nexusmods.com/stardewvalley/mods/23020)
- Updated [StardewUI](https://www.nexusmods.com/stardewvalley/mods/28870)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Growable Forage and Crop Bushes](https://www.nexusmods.com/stardewvalley/mods/20340)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)
- Updated [Dwarf Portrait Replacement](https://www.nexusmods.com/stardewvalley/mods/14916)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Expanded Storage](https://www.nexusmods.com/stardewvalley/mods/7431)

### Removals <!-- omit in toc -->

## 0.8.0

**Released:** `2 Dec 2024`

### Info <!-- omit in toc -->

1.6.9 broke the list. Multiple mods were broken, and some were removed that make it hard to continue playing with.

As a result, this is a rebuild of the list, and a new game is required.

### Additions <!-- omit in toc -->

- Added [Flower Dancing - A Flower Dance Mod](https://www.nexusmods.com/stardewvalley/mods/8107)
- Added [HxW Fairy Fountain Furniture](https://www.nexusmods.com/stardewvalley/mods/16718)
- Added [HxW Buildable Tea Shop](https://www.nexusmods.com/stardewvalley/mods/28730)
- Added [HxW Tea Conservatory](https://www.nexusmods.com/stardewvalley/mods/28723)
- Added [HxW Tilesheets](https://www.nexusmods.com/stardewvalley/mods/20139)
- Added [PCs Rattan Furniture](https://www.nexusmods.com/stardewvalley/mods/27047)
- Added [Fresh Farm Produce](https://www.nexusmods.com/stardewvalley/mods/29299)
- Added [Cornucopia - Artisan Machines](https://www.nexusmods.com/stardewvalley/mods/24842)
- Added [Extra Machine Configs](https://www.nexusmods.com/stardewvalley/mods/22256)
- Added [StardewUI](https://www.nexusmods.com/stardewvalley/mods/28870)
- Added [Esca's Modding Plugins (EMP)](https://www.nexusmods.com/stardewvalley/mods/9296)
- Added [Eli and Dylan - Custom NPCs for East Scarp](https://www.nexusmods.com/stardewvalley/mods/13883)
- Added [Coal Point Farm](https://www.nexusmods.com/stardewvalley/mods/24852)
- Added [A Pelican Town](https://www.nexusmods.com/stardewvalley/mods/14585)
- Added [Lumisteria Visit Mount Vapius](https://www.nexusmods.com/stardewvalley/mods/9600)

### Updates <!-- omit in toc -->

- Updated [SMAPI](https://smapi.io/)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Clear Glasses](https://www.nexusmods.com/stardewvalley/mods/21090)
- Updated [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246)
- Updated [SpaceCore](https://www.nexusmods.com/stardewvalley/mods/1348)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900)
- Updated [NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/239)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [Multiple Mini-Obelisks](https://www.nexusmods.com/stardewvalley/mods/7900)
- Updated [Custom Companions](https://www.nexusmods.com/stardewvalley/mods/8626)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Spouse patio for Krobus - seasonal](https://www.nexusmods.com/stardewvalley/mods/10225)
- Updated [Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Sword and Sorcery - A Fantasy Expansion for East Scarp](https://www.nexusmods.com/stardewvalley/mods/12369)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Mister Ginger](https://www.nexusmods.com/stardewvalley/mods/5295)
- Updated [HxW Bakery and Cafe Furniture](https://www.nexusmods.com/stardewvalley/mods/9991)
- Updated [HxW Bathroom Furniture](https://www.nexusmods.com/stardewvalley/mods/17665)
- Updated [HxW Decorative Plants Furniture Set](https://www.nexusmods.com/stardewvalley/mods/27174)
- Updated [HxW Fairy Garden Furniture](https://www.nexusmods.com/stardewvalley/mods/16874)
- Updated [HxW Fairy Garden Furniture Indoors](https://www.nexusmods.com/stardewvalley/mods/9989)
- Updated [HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814)
- Updated [HxW Farmer's Market Furniture - Fishmonger and Butcher Set](https://www.nexusmods.com/stardewvalley/mods/9994)
- Updated [HxW Farmer's Market Furniture - Bakery Set](https://www.nexusmods.com/stardewvalley/mods/9992)
- Updated [HxW Greenhouse Furniture](https://www.nexusmods.com/stardewvalley/mods/16717)
- Updated [HxW Outdoor Furniture](https://www.nexusmods.com/stardewvalley/mods/16693)
- Updated [HxW Plant Lovers Furniture](https://www.nexusmods.com/stardewvalley/mods/27124)
- Updated [HxW Romantic Furniture](https://www.nexusmods.com/stardewvalley/mods/17577)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Relocate Buildings And Farm Animals](https://www.nexusmods.com/stardewvalley/mods/20606)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [FauxCore](https://www.nexusmods.com/stardewvalley/mods/20618)
- Updated [Expanded Storage](https://www.nexusmods.com/stardewvalley/mods/7431)
- Updated [Refill Silos](https://www.nexusmods.com/stardewvalley/mods/20779)
- Updated [Skull Cavern Elevator](https://www.nexusmods.com/stardewvalley/mods/963)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Seed Information - Continued](https://www.nexusmods.com/stardewvalley/mods/22519)
- Updated [Birb Core](https://www.nexusmods.com/stardewvalley/mods/19140)
- Updated [Spacecore Luck Skill](https://www.nexusmods.com/stardewvalley/mods/28103)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Socializing Skill](https://www.nexusmods.com/stardewvalley/mods/14142)
- Updated [Heart Event Helper](https://www.nexusmods.com/stardewvalley/mods/21924)
- Updated [MissCoriel's NPC Unique Courtship Response 5 - Gifting Friends](https://www.nexusmods.com/stardewvalley/mods/3312)
- Updated [Better Friendship](https://www.nexusmods.com/stardewvalley/mods/10287)
- Updated [(AT) New Crop Variety - Alternative 1.6 Crops Textures](https://www.nexusmods.com/stardewvalley/mods/22342)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Stardew Progress](https://www.nexusmods.com/stardewvalley/mods/9786)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)

### Removals <!-- omit in toc -->

- Removed [The Music of Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286) - now part of the main mod
- Removed [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599) - breaks NPC mods
- Removed [Lantana character redraw](https://www.nexusmods.com/stardewvalley/mods/23781)
- Removed [Ellie's Ideal Greenhouse](https://www.nexusmods.com/stardewvalley/mods/7497)
- Removed [Island Cellar Update](https://www.nexusmods.com/stardewvalley/mods/21177)
- Removed [Lavril - East Scarp NPC (King's Raid)](https://www.nexusmods.com/stardewvalley/mods/10016)
- Removed [Copper Still](https://www.nexusmods.com/stardewvalley/mods/15333)
- Removed [cantibleChaos's BFAV Peafowl for 1.6](https://www.nexusmods.com/stardewvalley/mods/22318)
- Removed [cantibleChaos's BFAV Camels for 1.6](https://www.nexusmods.com/stardewvalley/mods/22323)
- Removed [Tortoises as Farm Animals](https://www.nexusmods.com/stardewvalley/mods/21790)
- Removed [Donkeys](https://www.nexusmods.com/stardewvalley/mods/8410)
- Removed [Alpacas](https://www.nexusmods.com/stardewvalley/mods/8515)
- Removed [cantibleChaos's BFAV Yaks for 1.6](https://www.nexusmods.com/stardewvalley/mods/22319)
- Removed [cantibleChaos's BFAV Oxen for 1.6](https://www.nexusmods.com/stardewvalley/mods/22320)
- Removed [Syanide23's Turkeys for 1.6](https://www.nexusmods.com/stardewvalley/mods/22207)
- Removed [Animals Die - Old Age - Hunger - Illness](https://www.nexusmods.com/stardewvalley/mods/7769)
- Removed [Crab Pot Loot Has Quality And Bait Effects](https://www.nexusmods.com/stardewvalley/mods/7767)
- Removed [Reptile Hut as Farm Building](https://www.nexusmods.com/stardewvalley/mods/22172)
- Removed [Ilucie's Adopt a Hermy](https://www.nexusmods.com/stardewvalley/mods/21409)

## 0.7.10

**Released:** `26 Oct 2024`

### Info <!-- omit in toc -->

All Alternative Texture options for the Slime Hutch should now be disabled as they were for the old Stardew Valley 1.5 size, and not the new Stardew Valley 1.6 size.

Passerby Cemetery dodo eggs should now hatch in the Tropical Hutch again.

The minecart network has been expanded, however I have specifically separated the Ginger Island network. Take the boat to the Island! The Junimos/Joja Mart are not going to build you a tunnel under the sea!

[Ellie's Ideal Greenhouse](https://www.nexusmods.com/stardewvalley/mods/7497) will remain on version 1.4.2 - 1.5.0 has changed all greenhouse layouts. Please DO NOT manually update it. You will break your greenhouse.

[Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544) will remain on version 2.3.1 until 3.x is out of beta. Please DO NOT manually update it.

[Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059) will remain on version 5.1.2 until [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544) 3.x is out of beta. It removed CFDE support, as that is now in the CFDE beta.

Users updating from 0.7.8 or older,please be aware.

[HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814). All crafting machines and objects from this mod will need to be trashed or sold before this mod is updated. Untrashable objects can be trashed by dropping them into water.

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) merged with [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295). All animals, furniture and objects from [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295) will need to be trashed or sold before this mod is updated. Untrashable objects can be trashed by dropping them into water. All maps from this mod, and the main East Scarpe map will need to be reset after updating this mod. Friendship will carry over, but all A New Dream events will replay.

To reset a map. Go to the map that needs to be reset. Press the **V** key. You will get a popup. Select the following options:

* Bush
* Tree
* Weeds
* Grass
* Twig
* Rock
* Forage
* Stump
* Log
* Boulder

Then click on reset. Then click on the red X to quit. The maps will have been fixed.

There will be some logs that did not reset, and they may be out of bounds. Press the **F10** key to enable noclip mode, and walk over to them and chop them down.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [HxW Fairy Garden Furniture Indoors](https://www.nexusmods.com/stardewvalley/mods/9989)
- Added [HxW Plant Lovers Furniture](https://www.nexusmods.com/stardewvalley/mods/27124)
- Added [HxW Fairy Fountain Furniture](https://www.nexusmods.com/stardewvalley/mods/16718)
- Added [HxW Decorative Plants Furniture Set](https://www.nexusmods.com/stardewvalley/mods/27174)
- Added [Secret Note Framework](https://www.nexusmods.com/stardewvalley/mods/25055)

### Updates <!-- omit in toc -->

- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [cantibleChaos's BFAV Yaks for 1.6](https://www.nexusmods.com/stardewvalley/mods/22319)
- Updated [Syanide23's Turkeys for 1.6](https://www.nexusmods.com/stardewvalley/mods/22207)
- Updated [cantibleChaos's BFAV Oxen for 1.6](https://www.nexusmods.com/stardewvalley/mods/22320)
- Updated [cantibleChaos's BFAV Peafowl for 1.6](https://www.nexusmods.com/stardewvalley/mods/22318)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Growable Forage and Crop Bushes](https://www.nexusmods.com/stardewvalley/mods/20340)
- Updated [Juliet and Jessie the Joja Clerks](https://www.nexusmods.com/stardewvalley/mods/6398)
- Updated [HxW Outdoor Furniture](https://www.nexusmods.com/stardewvalley/mods/16693)
- Updated [HxW Greenhouse Furniture](https://www.nexusmods.com/stardewvalley/mods/16717)
- Updated [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Reset Terrain Features](https://github.com/Lake1059/ResetTerrainFeatures_NET6/releases)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)

### Removals <!-- omit in toc -->

## 0.7.9

**Released:** `29 Sep 2024`

### Info <!-- omit in toc -->

[Ellie's Ideal Greenhouse](https://www.nexusmods.com/stardewvalley/mods/7497) will remain on version 1.4.2 - 1.5.0 has changed all greenhouse layouts. Please DO NOT manually update it. You will break your greenhouse.

[Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544) will remain on version 2.3.1 until 3.x is out of beta. Please DO NOT manually update it.

[Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059) will remain on version 5.1.2 until [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544) 3.x is out of beta. It removed CFDE support, as that is now in the CFDE beta.

[HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814). All crafting machines and objects from this mod will need to be trashed or sold before this mod is updated. Untrashable objects can be trashed by dropping them into water.

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) merged with [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295). All animals, furniture and objects from [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295) will need to be trashed or sold before this mod is updated. Untrashable objects can be trashed by dropping them into water. All maps from this mod, and the main East Scarpe map will need to be reset after updating this mod. Friendship will carry over, but all A New Dream events will replay.

To reset a map. Go to the map that needs to be reset. Press the **V** key. You will get a popup. Select the following options:

* Bush
* Tree
* Weeds
* Grass
* Twig
* Rock
* Forage
* Stump
* Log
* Boulder

Then click on reset. Then click on the red X to quit. The maps will have been fixed.

There will be some logs that did not reset, and they may be out of bounds. Press the **F10** key to enable noclip mode, and walk over to them and chop them down.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Luck Skill](https://github.com/Pet-Slime/StardewValley/releases/tag/v1.2.0)
- Updated [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599)
- Updated [Animals Die - Old Age - Hunger - Illness](https://www.nexusmods.com/stardewvalley/mods/7769)
- Updated [Relocate Buildings And Farm Animals](https://www.nexusmods.com/stardewvalley/mods/20606)
- Updated [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [HxW Outdoor Furniture](https://www.nexusmods.com/stardewvalley/mods/16693)
- Updated [HxW Fairy Garden Furniture](https://www.nexusmods.com/stardewvalley/mods/16874)
- Updated [HxW Greenhouse Furniture](https://www.nexusmods.com/stardewvalley/mods/16717)
- Updated [HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814)
- Updated [HxW Farmer's Market Furniture - Fishmonger and Butcher Set](https://www.nexusmods.com/stardewvalley/mods/9994)
- Updated [HxW Farmer's Market Furniture - Bakery Set](https://www.nexusmods.com/stardewvalley/mods/9992)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)

### Removals <!-- omit in toc -->

- Removed [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)

## 0.7.8

**Released:** `27 Aug 2024`

### Info <!-- omit in toc -->

Mod Organizer was updated to 2.5.2

If the altar for the [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) Offerings quest has disappeared run the console command `sns_finishorders` to finish that quest. Then just wait until the next season.

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) has had map changes. You will need to reset everything on the Passerby Cemetery maps. Press `v`, select all options except for all maps, then press reset. 

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer/releases)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Updated [Unique Children](https://www.nexusmods.com/stardewvalley/mods/6278)
- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (25 Aug 2024 Discord Release)
- Updated [SpaceCore](https://www.nexusmods.com/stardewvalley/mods/1348)
- Updated [Clear Glasses](https://www.nexusmods.com/stardewvalley/mods/21090)
- Updated [Donkeys](https://www.nexusmods.com/stardewvalley/mods/8410)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [(CP) HxW Fairy Garden Furniture](https://www.nexusmods.com/stardewvalley/mods/16874)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [The Last Smoluanu - A Dwarf Expansion.](https://www.nexusmods.com/stardewvalley/mods/9642)

## 0.7.7

**Released:** `4 Aug 2024`

### Info <!-- omit in toc -->

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) has had map changes. You will need to reset everything on the Passerby Cemetery maps. Press `v`, select all options except for all maps, then press reset. Unfortunately not all map changes will be fixed by this.

Added [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900) to enable escaping broken maps or to remove items that have spawned inside buildings or the void due to map changes. Press `F10` to toggle.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

- Added [Unlockable Bundles](https://www.nexusmods.com/stardewvalley/mods/17265)
- Added [Noclip Mode](https://www.nexusmods.com/stardewvalley/mods/3900)

### Updates <!-- omit in toc -->

- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (28 Jul 2024 Discord Release)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Donkeys](https://www.nexusmods.com/stardewvalley/mods/8410)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Clear Glasses](https://www.nexusmods.com/stardewvalley/mods/21090)

## 0.7.6

**Released:** `28 Jul 2024`

### Info <!-- omit in toc -->

[Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) now has a new planned skill line. **Witchcraft** (not implemented yet). These use a resource called essences. These are Air, Earth, Water, and Fire essences. They will drop from appropriate sources across the world (air: flying monsters, fire: volcano monsters, water: fishing, earth: mining). 

The planned witchcraft professions are:

Witchcraft
1) Hedge Witch - Double essence drops 
2) Magus - +25% damage from spells

Alchemist 
1) Master Alchemist - Philosophers Stone: 1 to 1 Essence Conversion 
2) Master Alkahestrist - Custom teleportation cost reduced to zero. 

Sorcerer
1) Abjurant Champion: Immune to damage briefly after casting plus 25% damage buff
2) Umbral Strider: 100 Max Aether and restore aether on taking damage

Essences will be used to craft potions and as components for rituals in a future update. 
Alkahestry in the context of SDV will be the practice of setting up custom teleportation circles anywhere in the world.

Many animals have had updates making them more than just decorative objects.

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) has had map changes. You will need to reset everything on the Passerby Cemetery maps. Press `v`, select all options except for all maps, then press reset. Unfortunately not all map changes will be fixed by this.

[Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304) has been added. This is mostly to allow people to remove the bush that sometimes spawns over the Special Orders board. You require a Steel Axe to chop down these bushes. These bushes will **never** regrow once chopped down.

Lantana from [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599) now has a more vanilla looking sprite thanks to [Lantana character redraw](https://www.nexusmods.com/stardewvalley/mods/23781). She should feel less out of place now.

### Modifications <!-- omit in toc -->

Ayeisha's config has been changed. She should not ask the pet question because we use modded pets, and she doesn't know about them. This will only take effect in new games.

### Additions <!-- omit in toc -->

- Added [Destroyable Bushes](https://www.nexusmods.com/stardewvalley/mods/6304)
- Added [Lantana character redraw](https://www.nexusmods.com/stardewvalley/mods/23781)

### Updates <!-- omit in toc -->

- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (21 Jul 2024 Discord Release)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [cantibleChaos's BFAV Yaks for 1.6](https://www.nexusmods.com/stardewvalley/mods/22319)
- Updated [cantibleChaos's BFAV Camels for 1.6](https://www.nexusmods.com/stardewvalley/mods/22323)
- Updated [Syanide23's Turkeys for 1.6](https://www.nexusmods.com/stardewvalley/mods/22207)
- Updated [cantibleChaos's BFAV Oxen for 1.6](https://www.nexusmods.com/stardewvalley/mods/22320)
- Updated [cantibleChaos's BFAV Peafowl for 1.6](https://www.nexusmods.com/stardewvalley/mods/22318)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Snow-Covered Craftables](https://www.nexusmods.com/stardewvalley/mods/3990)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Growable Forage and Crop Bushes](https://www.nexusmods.com/stardewvalley/mods/20340)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [SpaceCore](https://www.nexusmods.com/stardewvalley/mods/1348)
- Updated [Alecto the Witch](https://www.nexusmods.com/stardewvalley/mods/10671)
- Updated [Nora The Herpetologist](https://www.nexusmods.com/stardewvalley/mods/18176)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Unique Winter Star](https://www.nexusmods.com/stardewvalley/mods/14709)
- Updated [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)

## 0.7.5

**Released:** `24 Jun 2024`

### Info <!-- omit in toc -->

If the altar for the [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) Offerings quest has disappeared run the console command `sns_finishorders` to finish that quest. Then just wait until the next season.

Barron's 2nd Heart event in [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295) has been rewritten.  If you have already seen it, run `debug ebi Fellowclown.AND_PesterMarlon` to re-trigger it.

[Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600) has had an update and some items may be jumbled (It will look like a JSON shuffle). You should sell them in the shipping bin. To replace the initial Dodo egg from a quest, run `player_add name "Fellowclown.PC_FrenchDodoEgg"` in the console to spawn a new one.

[Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770) had a significant update - if you are updating from 0.7.2 or older, and have the special flower from Sen, you should trash all of the ones you have, and spawn a new one from the console with the following command. `player_add name "7thAxis.DitR.CP_Items.SensCrocusSeeds"`. This will give you 1 pack of seeds to grow the flower.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [(CP) Blue Eggs and Golden Mayo](https://www.nexusmods.com/stardewvalley/mods/20266)
- Updated [Miss Coriel's Unique Courtship Response CORE](https://www.nexusmods.com/stardewvalley/mods/8284)
- Updated [Farmhouse Fixes](https://www.nexusmods.com/stardewvalley/mods/16507)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286)
- Updated [The Music of Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286)
- Updated [Seasonal Outfits for Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/18202)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Beach Minecart (CP)](https://www.nexusmods.com/stardewvalley/mods/13650)
- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (22 Jun 2024 Discord Release)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [Cornucopia - More Crops](https://www.nexusmods.com/stardewvalley/mods/19508)
- Updated [Cornucopia - More Flowers](https://www.nexusmods.com/stardewvalley/mods/20290)
- Updated [Growable Forage and Crop Bushes](https://www.nexusmods.com/stardewvalley/mods/20340)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)
- Updated [cantibleChaos's BFAV Yaks for 1.6](https://www.nexusmods.com/stardewvalley/mods/22319)
- Updated [cantibleChaos's BFAV Camels for 1.6](https://www.nexusmods.com/stardewvalley/mods/22323)
- Updated [Syanide23's Turkeys for 1.6](https://www.nexusmods.com/stardewvalley/mods/22207)
- Updated [cantibleChaos's BFAV Oxen for 1.6](https://www.nexusmods.com/stardewvalley/mods/22320)
- Updated [cantibleChaos's BFAV Peafowl for 1.6](https://www.nexusmods.com/stardewvalley/mods/22318)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Mini Obelisk (Alternative Textures version)](https://www.nexusmods.com/stardewvalley/mods/12571)
- Updated [Alpacas](https://www.nexusmods.com/stardewvalley/mods/8515)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [East Scarp](https://www.nexusmods.com/stardewvalley/mods/5787)
- Updated [Professor Jasper Thomas](https://www.nexusmods.com/stardewvalley/mods/5599)
- Updated [Juliet and Jessie the Joja Clerks](https://www.nexusmods.com/stardewvalley/mods/6398)
- Updated [The Last Smoluanu](https://www.nexusmods.com/stardewvalley/mods/9642)
- Updated [Mister Ginger](https://www.nexusmods.com/stardewvalley/mods/5295)

## 0.7.4

**Released:** `30 May 2024`

### Info <!-- omit in toc -->

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (27 May 2024 Discord Release)
- Updated [Yagisan's Custom NPCs for NPC Map Locations](https://www.nexusmods.com/stardewvalley/mods/8174)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Relocate Buildings And Farm Animals](https://www.nexusmods.com/stardewvalley/mods/20606)
- Updated [Faster Path Speed](https://www.nexusmods.com/stardewvalley/mods/9344)
- Updated [Buildable Ginger Island Farm](https://www.nexusmods.com/stardewvalley/mods/20600)
- Updated [Integrated Minecarts](https://www.nexusmods.com/stardewvalley/mods/11881)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [(AT) DustBeauty's Industrial Furniture](https://www.nexusmods.com/stardewvalley/mods/17656)

### Removals <!-- omit in toc -->

## 0.7.3

**Released:** `28 May 2024`

### Info <!-- omit in toc -->

### Modifications <!-- omit in toc -->

- Updated [MO2 Python Runner](https://github.com/ModOrganizer2/modorganizer/issues/1928#issuecomment-1837200402) to fix issues with loading system python. Fix will be in MO2 2.5.1

### Additions <!-- omit in toc -->

- Added [HxW Bakery and Cafe Furniture](https://www.nexusmods.com/stardewvalley/mods/9991)
- Added [PoohCore](https://www.nexusmods.com/stardewvalley/mods/22941)
- Added [Diverse Stardew Valley FQC - Ridgeside Village (DSV RSV)](https://www.nexusmods.com/stardewvalley/mods/18633)
- Added [Anniversary on Calendar](https://www.nexusmods.com/stardewvalley/mods/8351)

### Updates <!-- omit in toc -->

- Updated [Better Honey Mead](https://www.nexusmods.com/stardewvalley/mods/22848)
- Updated [Horse Overhaul - Thin - Faster - Saddle Bags - Friendship](https://www.nexusmods.com/stardewvalley/mods/7911)
- Updated [Mapping Extensions and Extra Properties (MEEP)](https://www.nexusmods.com/stardewvalley/mods/14493)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Crop Regrowth and Perennial Crops](https://www.nexusmods.com/stardewvalley/mods/4685)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Ferngill Simple Economy](https://www.nexusmods.com/stardewvalley/mods/21414)
- Updated [Sword & Sorcery](https://www.nexusmods.com/stardewvalley/mods/12369) (12 May 2024 Discord Release)
- Updated [Heart Event Helper](https://www.nexusmods.com/stardewvalley/mods/21924)
- Updated [Event Limiter](https://www.nexusmods.com/stardewvalley/mods/10735)
- Updated [Date Night Redux](https://www.nexusmods.com/stardewvalley/mods/22714)
- Updated [PolyamorySweet](https://www.nexusmods.com/stardewvalley/mods/20599)
- Updated [Unique Gift Dialogues Expanded](https://www.nexusmods.com/stardewvalley/mods/21501)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Nora The Herpetologist](https://www.nexusmods.com/stardewvalley/mods/18176)
- Updated [Lurking in the Dark](https://www.nexusmods.com/stardewvalley/mods/10770)
- Updated [Syanide23's Turkeys for 1.6](https://www.nexusmods.com/stardewvalley/mods/22207)
- Updated [Hitme's Spouse Portraits Reworked](https://www.nexusmods.com/stardewvalley/mods/23151)
- Updated [Mail Framework Mod](https://www.nexusmods.com/stardewvalley/mods/1536)
- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [Luck Skill](https://github.com/Pet-Slime/StardewValley/releases/tag/v1.1.0)
- Updated [Farm Type Manager (FTM)](https://www.nexusmods.com/stardewvalley/mods/3231)
- Updated [Autonomals](https://www.nexusmods.com/stardewvalley/mods/22879)
- Updated [Donkeys](https://www.nexusmods.com/stardewvalley/mods/8410)
- Updated [Diverse Stardew Valley - Seasonal Outfits (DSV)](https://www.nexusmods.com/stardewvalley/mods/17059)
- Updated [Distant Lands - A Small Witch Swamp Expansion](https://www.nexusmods.com/stardewvalley/mods/18109)
- Updated [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246)
- Updated [Passerby Cemetery](https://www.nexusmods.com/stardewvalley/mods/22600)
- Updated [Ridgeside Village](https://www.nexusmods.com/stardewvalley/mods/7286)
- Updated [(CP) HxW Farmer's Market Furniture - Core](https://www.nexusmods.com/stardewvalley/mods/18814)
- Updated [(AT) DustBeauty's Industrial Furniture](https://www.nexusmods.com/stardewvalley/mods/17656)
- Updated [Custom Cask Mod](https://www.nexusmods.com/stardewvalley/mods/2642)
- Updated [Custom Companions](https://www.nexusmods.com/stardewvalley/mods/8626)
- Updated [Seasonal Wedding Arch](https://www.nexusmods.com/stardewvalley/mods/23020)
- Updated [Seed Information - Continued](https://www.nexusmods.com/stardewvalley/mods/22519)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [Automate](https://www.nexusmods.com/stardewvalley/mods/1063)
- Updated [Chests Anywhere](https://www.nexusmods.com/stardewvalley/mods/518)
- Updated [Data Layers](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Horse Flute Anywhere](https://www.nexusmods.com/stardewvalley/mods/1691)
- Updated [Skip Intro](https://www.nexusmods.com/stardewvalley/mods/533)
- Updated [Lookup Anything](https://www.nexusmods.com/stardewvalley/mods/541)
- Updated [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
- Updated [cantibleChaos's BFAV Peafowl for 1.6](https://www.nexusmods.com/stardewvalley/mods/22318)
- Updated [cantibleChaos's BFAV Yaks for 1.6](https://www.nexusmods.com/stardewvalley/mods/22319)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)
- Updated [Creative Differences](https://www.nexusmods.com/stardewvalley/mods/13437)
- Updated [Item Extensions](https://www.nexusmods.com/stardewvalley/mods/20357)
- Updated [Unique Gift Dialogues Expanded](https://www.nexusmods.com/stardewvalley/mods/21501)

### Removals <!-- omit in toc -->

## 0.7.2

**Released:** `3 May 2024`

### Info <!-- omit in toc -->

This is a hotfix release to fix item and eating related bugs.

### Modifications <!-- omit in toc -->

- Fixed broken manifest in [Hitme's Spouse Portraits Reworked](https://www.nexusmods.com/stardewvalley/mods/23151)
- Changed default configuration for [Alternative Textures](https://www.nexusmods.com/stardewvalley/mods/9246) closes [#8](https://github.com/Yagisan/The-Bustling-Valley/issues/8)

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [YACS - Yet Another Cooking Skill](https://www.nexusmods.com/stardewvalley/mods/22681)
- Updated [ClownCore](https://www.nexusmods.com/stardewvalley/mods/19200)
- Updated [Better Crafting](https://www.nexusmods.com/stardewvalley/mods/11115)
- Updated [A New Dream](https://www.nexusmods.com/stardewvalley/mods/20295)
- Updated [Better Ranching](https://www.nexusmods.com/stardewvalley/mods/859)
- Updated [Canon-Friendly Dialogue Expansion](https://www.nexusmods.com/stardewvalley/mods/2544)

### Removals <!-- omit in toc -->

## 0.7.1

**Released:** `2 May 2024`

### Info <!-- omit in toc -->

This is a hotfix release to fix graphics corruption, broken schedules, invalid items and SMAPI/SDV 1.6 related changes.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

- Updated [Non Destructive NPCs](https://www.nexusmods.com/stardewvalley/mods/5176) to the unofficial 1.6.0 port from the [Stardew Forums](https://forums.stardewvalley.net/threads/unofficial-mod-updates.2096/page-134#post-121034)
- Updated [HxW Bathroom Furniture](https://www.nexusmods.com/stardewvalley/mods/17665)
- Updated [HxW Farmer's Market Furniture - Fishmonger and Butcher Set](https://www.nexusmods.com/stardewvalley/mods/9994)
- Updated [Ilucie's Adopt a Hermy](https://www.nexusmods.com/stardewvalley/mods/21409)
- Updated [Part of a Saloon Breakfast](https://www.nexusmods.com/stardewvalley/mods/17775)
- Updated [Custom Bush](https://www.nexusmods.com/stardewvalley/mods/20619)
- Updated [Hitme's Spouse Portraits Reworked](https://www.nexusmods.com/stardewvalley/mods/23151)

### Removals <!-- omit in toc -->

- Removed [Fall Colors and gradual seasonal foliage changes](https://www.nexusmods.com/stardewvalley/mods/11769) - multiple reports of graphics corruption when used with [Clear Glasses](https://www.nexusmods.com/stardewvalley/mods/21090)

## 0.7.0

**Released:** `2 May 2024`

### Info <!-- omit in toc -->

Initial public release. Rebuilt the entire list.

### Modifications <!-- omit in toc -->

### Additions <!-- omit in toc -->

### Updates <!-- omit in toc -->

### Removals <!-- omit in toc -->
