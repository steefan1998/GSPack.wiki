## Playing

**Where do I start?**
Open the quest book (button in the top-left of your inventory) and follow **Welcome to GSPack** and **Getting Started**. See [Getting Started](Getting-Started).

**Do I have to follow the chapters in order?**
No. Every chapter can be played in any order. Only the [Endgame](Endgame-Guide) needs the final quests of several chapters.

**Are items taken when I complete a quest?**
No. Item tasks only check your inventory.

**How do I see a recipe?**
Hover over the item and press **R** in JEI. Press **U** to see what it's used in. You can also click any item in the quest book.

**Where can I learn how a mod works?**
Use its in-game guide (see [Getting Started](Getting-Started#in-game-guides)) or follow the link to its wiki on the [Mod List](Mod-List).

**Can I craft creative items?**
Yes. That's the GSPack endgame. See the [Endgame Guide](Endgame-Guide).

**Mekanism osmium vs. AllTheOres osmium?**
Both work in recipes, but Mekanism quests ask for Mekanism's ingot. Smelting Mekanism osmium dust gives Mekanism ingots.

**How do I get to the Twilight Forest, Aether, Allthemodium dimensions or the Moon?**
See [Dimensions](Dimensions).

**How do I play with friends?**
Join the same FTB Team to share quest progress (`/ftbteams`). For a world that's always online, set up a [server](Server-Setup). For a quick session, open your singleplayer world to friends with **e4mc**.

**My game is slow.**
- Give the game at least 8 GB of RAM in your launcher.
- Lower the render distance. Sodium's video settings have many more options.
- Turn off shaders (Iris) if you use them.

### Where did Mekanism's osmium (or Railcraft's steel) go?

GSPack 0.5 keeps one item per material, mostly the AllTheOres version. Recipes accept any mod's version and give the AllTheOres one, and JEI only shows that one. Old items in your inventory and in chests you open turn into the AllTheOres item on their own. See [Pack Customizations](Pack-Customizations#one-item-per-material).

### A quest doesn't complete although I have the items

Wait a few seconds: the quest book checks your inventory every 5 seconds. Material tasks marked *(any mod)* take every mod's version. If it still doesn't complete, run `/ftbquests reload` (operator) and report it.

## Problems

**Quest banners or icons are missing.**
Press **F3 + T** to reload textures.

**The quest book looks outdated after an update.**
On a server, an operator can run `/ftbquests reload`. Your progress is kept.

**I can't join a server: "Mod rejections", missing or mismatched mods.**
Your client and the server must be on the **same pack version**. Update both.

**"Channel … is missing on the server side".**
The server is missing a mod that clients have. See [Server Setup troubleshooting](Server-Setup#troubleshooting).

**The game crashes on start.**
- Check that the launcher gives it enough memory (8 GB).
- Don't add or remove mods by hand unless you know what you're doing.
- Look at `logs/latest.log` or the crash report in `crash-reports/` for the mod that caused it.

**I lost my world.**
FTB Backups makes backups automatically every 2 hours. They're in the `ftbackups3/` folder of your instance.

## Server owners

**How do I set up a server?** [Server Setup](Server-Setup), or [Server Setup: AMP Panel](Server-Setup-AMP) for CubeCoders AMP.

**Which Java version?** Minecraft 26.1 needs **Java 25**. The server installer downloads it for you if it's missing.

**How much RAM?** 8 GB by default. Raise it for many players or large bases.

## Reporting bugs

If something in GSPack itself is broken (a quest, a recipe or a config), open an issue on [steefan1998/GSPack](https://github.com/steefan1998/GSPack/issues). Include the pack version and, for crashes, the crash report or `logs/latest.log`.

## Why is my mastery overview empty?

`/mastery` only shows completed chapters; unfinished chapters are hidden. Mastery follows your current FTB Quests team. Use `/mastery player <player>` for an online player and `/mastery chapter ae2` for completed teams, including offline teams. See [Chapter Mastery](Mastery) for all commands and keys.
