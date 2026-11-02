The easiest way to run a GSPack server is **[GSPackServerInstaller](https://github.com/steefan1998/GSPackServerInstaller)**. It builds a ready-to-run server on Windows, Linux or macOS. No CurseForge API key is needed.

> **Download:** [GSPackServerInstaller v0.3](https://github.com/steefan1998/GSPackServerInstaller/releases/latest) (every GSPack release, Minecraft 26.1.2). Get `GSPackServerInstaller-v0.3.zip` under **Assets**. On Windows it includes a program, `GSPackInstaller.exe`.

> Using a hosting panel? See **[Server Setup: AMP Panel](Server-Setup-AMP)** for CubeCoders AMP. Other panels (Pterodactyl, etc.) work the same way with the `-FilesOnly` option below.

## What the installer does

1. Downloads the latest GSPack release from CurseForge (project `1777849`), or any older version you pick, or uses a local export zip. Dev builds are never used. It tells you when a newer GSPack is out.
2. Downloads every mod in the pack's `manifest.json`.
   - If a mod can't be downloaded automatically, the installer **opens that mod's download page** in your browser so you can get it by hand.
   - **Client-only mods are skipped** (for example Sodium, Iris and FancyMenu), as are resource packs and shader packs.
   - Mods tagged client-only on CurseForge that still add blocks or recipes (for example **Equivox**) are **kept**, because players can't join without them.
3. Copies the overrides: `config/`, `kubejs/` and similar folders, plus any `server-overrides`.
4. Installs **NeoForge**.
5. Downloads a portable **Java** (Temurin) if the right version isn't installed (GSPack needs Java 25).
6. Writes `start.bat` / `start.sh` (with auto-restart), `user_jvm_args.txt` (**8 GB RAM**) and `eula.txt`.
7. Adds the GSPack `server-icon.png` for the server list.

## Requirements

| System | Needs |
|---|---|
| Windows | PowerShell (built in) |
| Linux / macOS | `bash`, `curl`, `unzip` and `jq`. On Debian/Ubuntu: `sudo apt install curl unzip jq` |
| Both | About **8 GB of free RAM** for the server, plus some for the OS |

## Quick start

### Windows: the program

1. Download `GSPackServerInstaller-v0.3.zip` from the [latest release](https://github.com/steefan1998/GSPackServerInstaller/releases/latest) and unzip it. Keep all files together.
2. Start **`GSPackInstaller.exe`**. Windows may warn because the program isn't signed: click **More info → Run anyway**.
3. Leave **Latest from CurseForge** selected (or pick a version) and click **Build / Update server**.
4. Click **Server console** to run the server inside the program: you see the live log, can type commands (for example `op <name>`) and **Stop** saves the world first. **Start server** runs it in its own window instead. The first time you're asked to accept the [Minecraft EULA](https://aka.ms/MinecraftEULA).

The program shows which GSPack version is installed and the newest one on CurseForge, so you can see when there's an update.

### Windows: the menu

Double-click `Build-ServerPack.bat` for the same options in a text menu: build or update, choose a version, build from a local zip, start the server, open the server folder, files only, and settings (RAM, EULA). Or run it directly:
```powershell
powershell -ExecutionPolicy Bypass -File .\Build-ServerPack.ps1 -AcceptEula
```

### Linux / macOS

```bash
chmod +x build-serverpack.sh
./build-serverpack.sh --accept-eula
```
`-AcceptEula` / `--accept-eula` sets `eula=true`, which means you agree to the [Minecraft EULA](https://aka.ms/MinecraftEULA). Start the server with `GSPackServer/start.sh`.

### Connecting

Players connect on the default port **25565**. Open or forward that port on your router or firewall if friends join over the internet.

The first start takes a few minutes while NeoForge and all mods load and the world generates.

## Options

| PowerShell | bash | What it does | Default |
|---|---|---|---|
| `-Zip <file>` | `--zip <file>` | Build from a local CurseForge export zip | Download from CurseForge |
| `-Version <x>` | `--version <x>` | Build a specific GSPack version, for example `0.3` | Latest release |
| `-ListVersions` | `--list` | List the GSPack versions on CurseForge and the installed one | |
| `-ProjectId` / `-FileId` | `--project` / `--file` | Use a specific CurseForge project or pack file | GSPack (`1777849`), latest version |
| `-OutDir <dir>` | `--out <dir>` | Output folder | `GSPackServer` |
| `-AcceptEula` | `--accept-eula` | Set `eula=true` | Off |
| `-RamMB <mb>` | `--ram <mb>` | Server memory in MB | `8192` (8 GB) |
| `-JavaPath <path>` | `--java <path>` | Use your own Java instead of the portable one | Auto |
| `-ExcludeMods <regex>` | `--exclude <regex>` | Extra mods to leave off the server | None |
| `-KeepClientMods` | `--keep-client-mods` | Turn off the client-only filter | Off |
| `-FilesOnly` | `--files-only` | Only create the server folders and the NeoForge installer, no start scripts or Java. Use this for hosting panels. | Off |
| `-NoBrowser` | `--no-browser` | Don't open the download page of mods that couldn't be downloaded | Off |

## The server folder

| Path | Notes |
|---|---|
| `mods/` | **Rebuilt on every build.** Don't put your own mods here. |
| `extra-mods/` | Your own server-only mods. Copied into `mods/` on every build. |
| `config/`, `kubejs/` | The pack's configs and scripts |
| `start.bat` / `start.sh` | Start scripts with auto-restart |
| `user_jvm_args.txt` | Memory settings (8 GB by default) |
| `server.properties`, whitelist | **Kept** when you rebuild |
| `world/` | **Kept** when you rebuild |
| `skipped-client-mods.txt` | Mods left out as client-only |
| `failed-mods.txt` | Mods that could not be downloaded |
| `pack-version.txt` | The GSPack version this server was built with (used for the update check) |
| `server-icon.png` | The GSPack icon in the server list. Replace it with your own if you like; it's kept on rebuild. |

Downloads are cached in `.cache/`, so rebuilds are fast.

## Updating to a new pack version

The program, the menu and every build check CurseForge and tell you when a newer GSPack is out.

1. **Stop the server** and make a backup of `world/` (FTB Backups also keeps copies in `ftbackups3/`).
2. Build again with the latest version: **Build / Update server** in the program, **1** in the menu, or the script without `-Zip` / `-Version`. It shows `Updating server: GSPack 0.3 -> GSPack 0.4`.
3. Start the server.

`mods/` is rebuilt, `extra-mods/` is copied in again, and your world, `server.properties` and whitelist stay as they are. Quest progress is kept, because quest IDs don't change between versions.

## Admin basics

### Make yourself operator
In the server console:
```
op <your name>
```

### Useful commands
| Command | What it does |
|---|---|
| `/ftbquests reload` | Reload the quest book after changing quest files |
| `/ftbquests editing_mode` | Edit quests in-game (operators) |
| `/ftbteams` | Create, join and manage teams |
| `/ftbranks` | Manage ranks and permissions (FTB Ranks) |
| `/spark profiler start` / `stop` | Profile the server to find lag (spark) |

### Pack defaults worth knowing
These come from the pack's configs. Change them in your server's config files if you want:

| Setting | Value | File |
|---|---|---|
| Max claimed chunks per team | 500 | `config/ftbchunks-world.json5` (`max_claimed_chunks`) |
| Max force-loaded chunks per team | 25 | `config/ftbchunks-world.json5` (`max_force_loaded_chunks`) |
| Offline force-loading | Only for teams with a player who has the `ftbchunks.chunk_load_offline` permission | `config/ftbchunks-world.json5` (`force_load_mode: "default"`) |
| PvP in claimed chunks | Always allowed | `config/ftbchunks-world.json5` (`pvp_mode`) |
| Backups | Every 2 hours (`backup_timer: 120` minutes), max 50 GB total | `config/ftbbackups3-server.json5` |

To give extra claims or offline force-loading to everyone (or a rank), use FTB Ranks permissions such as `ftbchunks.max_claimed`, `ftbchunks.max_force_loaded` and `ftbchunks.chunk_load_offline`. Edit ranks with `/ftbranks` or in `world/serverconfig/ftbranks/ranks.json5`, not in `config/ftbranks-pack.json5` (that file can be overwritten by pack updates).

## Troubleshooting

| Problem | Fix |
|---|---|
| **"Channel … is missing on the server side"** when joining | A mod that was skipped as client-only is needed on the server. Find it in `skipped-client-mods.txt`, put the jar in `extra-mods/` and rebuild. Or rebuild with `-KeepClientMods`. |
| A mod didn't download | The installer opens that mod's download page in your browser (on Windows also the `extra-mods\` folder). Download the jar into `extra-mods/` and rebuild. The links are also in `failed-mods.txt`. |
| "Mod rejections" / mismatched mods when joining | Client and server are on different pack versions. Update both to the same version. |
| Server runs out of memory or lags | Raise `-RamMB` (for example `-RamMB 10240`) and rebuild, or edit `user_jvm_args.txt`. Use `/spark profiler start` to find the cause. |
| Players can't connect from outside | Forward TCP port 25565 (or the `server-port` in `server.properties`) and allow it in the firewall. |

More questions: [FAQ & Troubleshooting](FAQ).
