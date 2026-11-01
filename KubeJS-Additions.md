# KubeJS Additions

GSPack uses **[KubeJS](https://kubejs.com/)** to add its own items and recipes. This page lists everything the pack's scripts add or change, so you know what's custom to GSPack and what comes from the mods themselves.

| Script | Type | What it does |
|---|---|---|
| [`startup_scripts/gspack_endgame_items.js`](https://github.com/steefan1998/GSPack-config/blob/main/kubejs/startup_scripts/gspack_endgame_items.js) | Startup | Registers the 7 endgame items |
| [`server_scripts/gspack_endgame_recipes.js`](https://github.com/steefan1998/GSPack-config/blob/main/kubejs/server_scripts/gspack_endgame_recipes.js) | Server | Recipes for the cores, the singularity, 17 creative items and the trophy |
| [`server_scripts/gspack_allthemodium_alloys.js`](https://github.com/steefan1998/GSPack-config/blob/main/kubejs/server_scripts/gspack_allthemodium_alloys.js) | Server | Crafting-table recipes for the Allthemodium alloys |
| [`client_scripts/gspack_endgame_tooltips.js`](https://github.com/steefan1998/GSPack-config/blob/main/kubejs/client_scripts/gspack_endgame_tooltips.js) | Client | Tooltips for the endgame items |

The textures are in `kubejs/assets/gspack/textures/item/`. The quest book images are in `kubejs/assets/gspack/textures/quests/`.

## Endgame items

All endgame items are **Epic** rarity and **fire resistant** (they don't burn in lava). They stack to 16, except the trophy (1).

| Item | ID | Tooltip |
|---|---|---|
| Technological Core | `gspack:tech_core` | Antimatter, AI and quantum processing in one. *Endgame component: Technology* |
| Arcane Core | `gspack:arcane_core` | Void metal, red matter and godforged pearls. *Endgame component: Magic* |
| Verdant Core | `gspack:verdant_core` | The essence of everything that grows. *Endgame component: Farming* |
| Dimensional Core | `gspack:dimensional_core` | Trophies and metals from far-away worlds. *Endgame component: Exploration* |
| Cosmic Core | `gspack:cosmic_core` | Forged from the bosses of the Moon. *Endgame component: Space* |
| Creative Singularity | `gspack:creative_singularity` | All five cores, collapsed into one point. *Used to craft creative items.* |
| Trophy of Infinity | `gspack:infinity_trophy` | Proof that you have mastered every corner of the pack. *The final goal of GSPack.* |

## Endgame recipes

- **5 cores**, each from the hardest items of one pillar
- **Creative Singularity**: the five cores plus 4 Nether Stars
- **17 creative items**: a singularity surrounded by the best normal version of the item. The original recipes of these items are **removed**.
- **Trophy of Infinity**: a singularity surrounded by 8 creative items

The recipe grids are on the [Endgame Guide](Endgame-Guide). All recipe IDs start with `gspack:endgame/`, for example `gspack:endgame/tech_core` or `gspack:endgame/creative/ae2_storage_cell`.

### Creative items that get a new recipe

| Mod | Items |
|---|---|
| Mekanism | Creative Energy Cube, Creative Fluid Tank, Creative Chemical Tank, Creative Bin |
| Mekanism Extras | Creative Upgrade |
| Applied Energistics 2 | Creative Energy Cell, Creative Storage Cell |
| Oritech | Creative Storage, Creative Tank |
| Powah | Creative Energy Cell |
| Mystical Agradditions | Creative Essence |
| Sophisticated Storage | Infinity Upgrade |
| Sophisticated Backpacks | Infinity Upgrade |
| Storage Drawers | Creative Storage Upgrade, Creative Vending Upgrade |
| Functional Storage | Creative Vending Upgrade |
| Pipez | Infinity Upgrade |

## Allthemodium alloys

GSPack adds simple **shapeless crafting-table recipes** to fuse the Allthemodium metals into their alloys, on top of the mod's own recipes:

| Inputs | Output |
|---|---|
| 2 Allthemodium Ingots + 2 Vibranium Ingots | 2 Vibranium-Allthemodium Alloy Ingots |
| 2 Unobtainium Ingots + 2 Allthemodium Ingots | 2 Unobtainium-Allthemodium Alloy Ingots |
| 2 Unobtainium Ingots + 2 Vibranium Ingots | 2 Unobtainium-Vibranium Alloy Ingots |

The same works with **dusts**: 2 + 2 dusts make 2 alloy dusts. Alloy dust can be **smelted** in a furnace or **blasted** in a blast furnace into the alloy ingot (2 XP).

Recipe IDs: `gspack:allthemodium/<alloy>_ingot_fusing`, `<alloy>_dust_fusing`, `<alloy>_ingot_smelting` and `<alloy>_ingot_blasting`.

## For server owners and pack makers

- **Startup scripts** (items) load when the game starts. Changes need a full restart, on both client and server.
- **Server scripts** (recipes) can be reloaded on a running server with `/reload`.
- **Client scripts** (tooltips) reload together with resources: press **F3 + T** in-game.
- Because the endgame items are registered in a startup script, **clients and the server must have the same `kubejs/` folder**. [GSPackServerInstaller](Server-Setup) copies it for you.
- Rhino, the JavaScript engine KubeJS uses, doesn't support rest parameters (`...args`). The tooltip script passes lines as arrays for that reason.
- To change a recipe, edit the server script and run `/reload`. To check your changes, look the item up in JEI.

KubeJS documentation: [kubejs.com](https://kubejs.com/).
