# OLFW PvP – ND-Framework txAdmin Recipes

txAdmin recipes for Alexander's OLFW PvP server, based on [ND-Framework/ND_Core](https://github.com/ND-Framework/ND_Core).

## Which recipe to use

| Recipe | File | Server binary | Client |
|---|---|---|---|
| **Legacy FXServer** | `nd-main.yaml` | FXServer (legacy) | FiveM (legacy) |
| **Enhanced / cfx-server** | `nd-enhanced.yaml` | cfx-server | FiveM for GTAV Enhanced |

Use `nd-enhanced.yaml` only with cfx-server and the Enhanced client. Legacy FXServer cannot run it.

## txAdmin setup

**Legacy (FXServer):**
```
https://raw.githubusercontent.com/openlewa/txadmin-recipe/main/nd-main.yaml
```

**Enhanced (cfx-server):**
```
https://raw.githubusercontent.com/openlewa/txadmin-recipe/main/nd-enhanced.yaml
```

In txAdmin go to **Recipe deployer → Remote recipe**, paste the matching URL, and follow the wizard.

## What this installs

| Category | Resources |
|---|---|
| ND Framework | ND_Core (fork), ND_Characters, ND_AppearanceShops, ND_Dealership, ND_Casino, ND_Blackjack, ND_Nitro, ND_Status, ND_Banking, ND_MDT, ND_Police, ND_Ambulance |
| Dependencies | pma-voice, ox_lib, oxmysql, fivem-appearance, ox_target, ox_doorlock, ox_inventory, npwd |
| Standalone | vi-hud, InversePower, DriveV, vMenu.Enhanced |
| OLFW PvP | 33 resources (see list below) |

## Recipe differences (Enhanced vs. Legacy)

| | Legacy (`nd-main.yaml`) | Enhanced (`nd-enhanced.yaml`) |
|---|---|---|
| Default resources | `[default]` folder (cfx-server-data) | mapmanager / spawnmanager / basic-gamemode extracted individually |
| `sv_enforceGameBuild` | 3095 | not set (Enhanced loads latest gamebuild) |
| `sv_pureLevel` | 1 | not set (always on for Enhanced) |
| Server listing | hostname/tags/locale in `server.cfg` | configured in [Cfx Portal](https://portal.cfx.re/servers) |
| Voice | pma-voice | `voice_internal` + `setr sv_mumble true` (pma-voice compat) |
| vMenu zip | `vMenu-Enhanced-Legacy-v1.0.23.zip` | `vMenu-Enhanced-v1.0.23.zip` |
| permissions.cfg | no `add_filesystem_permission` | `add_filesystem_permission vMenu.Enhanced write vMenu.Enhanced` |
| npwd_lostube | — | `setr nui_callback_strict_mode 'false'` (NUI iframe compat) |

## OLFW PvP resources (33)

All installed to `resources/[nd-pvp]/` from their own public GitHub repos (`openlewa/OLFW_<name>`).
Resource folder names keep the original name without the `OLFW_` prefix.

`nd-pvp-bridge` · `nd-pvp-consumables` · `nd-pvp-revive` · `nd-pvp-vihud` ·
`pvp-atv-dismount` · `pvp-combat-hotzones` · `pvp-combat-hotzones-Enemies` ·
`pvp-combat-hotzones-loot` · `pvp-deathdrop` · `pvp-fitness` ·
`pvp-freedomstrike-crypto` · `pvp-gasmask-smoke` · `pvp-killfeed-stats` ·
`pvp-lung-capacity` · `pvp-npc-retaliation` · `pvp-police-taser` ·
`pvp-police-vehicle-theft` · `pvp-risk-reward` · `pvp-roadblocks` ·
`pvp-shop-staff` · `pvp-smokegrenades` · `pvp-spawn-protection` ·
`pvp-store-robbery` · `pvp-swat-response` · `pvp-vehicle-inventory` ·
`pvp-wanted-plus` · `pvp-wanted-search` · `pvp-weapon-balance` ·
`pvp-zones` · `vehicle_limit` · `npwd_lostube` · `npwd_stats` · `player_detection`

## ND_Core fork

This recipe uses [`openlewa/ND_Core`](https://github.com/openlewa/ND_Core) (fork of
`ND-Framework/ND_Core`). The fork has no releases yet, so it is downloaded from the
`main` branch via `download_github`.

## Tools

[`openlewa/Modloader_for_FiveM`](https://github.com/openlewa/Modloader_for_FiveM) —
recipe generator/inspector and mod-loader web app (formerly the `tools/` folder of the
Qbox Fast-Paced PvP Gameplay monorepo).

## Upstream

Upstream recipe: [ND-Framework/txadmin-recipe](https://github.com/ND-Framework/txadmin-recipe)  
Setup guide: <https://ndcore.dev/setup#txadmin-recipe>
