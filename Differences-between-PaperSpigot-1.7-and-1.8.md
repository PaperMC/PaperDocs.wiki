Differences between PaperSpigot 1.7 and 1.8
=============================================
Use this to keep the 1.7 and 1.8 docs in sync

## 1.8 Only Features
- Prevents entity crashes in addition to tile entities
- Allow certain ItemStacks to keep their invalid data
- Enderman drop the block they're holding when they die
- Only convert player data in online mode
- Always tick falling blocks
- Add PlayerLocaleChangeEvent
- Fix jar being shaded multiple times
- TNT Cannon Fix

## 1.7 Only Features
- Inverted Daylight Detector Toggle
- Add 1.8 recipes to stone variants
- Fix directional TNT bias
- Fix zombie sieges and their spawn mechanics
- Better EULA Handling
- Fix random generator tendency to go north
- Center TNT grid sample points
  - Fixes TNT doing more damage to entities on one side of it than the other
- Fix rails dupe
- Improve NetworkManager packet processing
- Player lookup improvements
- Only save modified chunks (#0042)
- Backport Entity activation range fixes
- Backport NBTReadLimiter fixes
  - Backport 1.8 security fixes
- Only do container calculations if the player can use it (#0057)
- Flat Bedrock is **in seperate patch** (#0059)
- Fix scoreboard prefix and suffix in tab list (#0061)
- Fix race condition in PacketPlayOutMultiBlockChange
- Backport NextTickList changes (#0064)
- Send absolute position the first time an entity is seen