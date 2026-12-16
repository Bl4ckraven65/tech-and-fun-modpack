# Tech and Fun

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-brightgreen)
![Modloader](https://img.shields.io/badge/Modloader-NeoForge%2021.1.268-orange)
![Mods](https://img.shields.io/badge/Mods-99-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

**Tech and Fun** is a curated tech and questing modpack for **Minecraft 1.21.1 (NeoForge 21.1.268)** designed to deliver ~200 hours of rewarding progression—bridging the gap between bloated kitchen-sink packs and overly tedious expert packs.

## Core Design Philosophy

- **Centered Around AE2:** Applied Energistics 2 (with *Advanced AE*, *ExtendedAE*, and *MEGA Cells*) is the logistical backbone of the pack—emphasizing channel planning, sub-networks, and clean on-demand auto-crafting.
- **Rewarding Multiblocks, Zero Tedious Microcrafting:** Large industrial structures, fusion crafting, and space infrastructure take center stage without forcing 15-step manual crafting chains for basic components.
- **No Create Dependency:** Built purely around classic and modern tech mods (machines, power grids, gases, and digital logistics) without mandatory kinetic contraptions.
- **Meaningful Endgame Goal:** Rather than throwing random unrelated items into a giant crafting grid, all major tech and exploration paths converge into constructing a massive endgame multiblock with real functional rewards.
- **Cozy & Customizable Bases:** Extensive building, lighting, and cosmetic options let players build lived-in bases alongside high-tech factories.

## Featured Mods (99 Total)

- **Storage & Logistics:** Applied Energistics 2, Advanced AE, ExtendedAE, MEGA Cells, Applied Mekanistics, Super Factory Manager (SFM), Modular Routers, Pipez, EnderStorage, Sophisticated Storage & Backpacks
- **Tech, Industry & Power:** Mekanism (+ Generators), Draconic Evolution, Oritech, Immersive Engineering, Industrial Foregoing, Powah, Just Dire Things, Flux Networks, Compact Machines
- **Space, World & Progression:** Ad Astra, Apotheosis, Terralith, FTB Quests, Farmer's Delight, Cooking for Blockheads, Easy Villagers
- **Building, Deco & Cosmetics:** Rechiseled, Chipped, FramedBlocks, Domum Ornamentum, Handcrafted, Supplementaries, Night Lights, Simply Light, Macaw's Roofs, CosmeticArmorReworked
- **Tweaks, Unification & Performance:** KubeJS, Almost Unified, Polymorph, Just Enough Items (JEI), Jade, Sodium, Lithium, ModernFix, FerriteCore, ImmediatelyFast

For the full list of installed mods, check out [`modlist.md`](./modlist.md).

## Local Development Setup

This repository tracks `config/`, `kubejs/`, and **packwiz** mod metadata (`pack.toml`, `index.toml`, and `mods/*.pw.toml`). Mod `.jar` files and local caches are excluded via `.gitignore`.

### 1. Instance & Repository Setup

1. Install **Prism Launcher** and create a **Minecraft 1.21.1** instance with **NeoForge `21.1.268`**.
2. Open a terminal inside the instance's `minecraft/` directory and pull this repository:
   ```bash
   git init
   git branch -M main
   git remote add origin [https://github.com/Bl4ckraven65/tech-and-fun-modpack.git](https://github.com/Bl4ckraven65/tech-and-fun-modpack.git)
   git pull origin main
   ```

### 2. Automatic Mod Sync (packwiz)

1. Download `packwiz-installer-bootstrap.jar` from the [official packwiz-installer-bootstrap releases](https://github.com/packwiz/packwiz-installer-bootstrap/releases) and place it in the **instance root folder** (one level above `minecraft/`, next to `instance.cfg`).
2. In Prism Launcher, open **Edit Instance → Settings → Custom Commands**, enable **Custom Commands**, and set the **Pre-launch command** to:
   ```bash
   "$INST_JAVA" -jar "$INST_DIR/packwiz-installer-bootstrap.jar" pack.toml
   ```
3. Launch the instance — `packwiz-installer` will automatically download and update all required CurseForge mods before Minecraft starts.

### 3. Managing Mods

When adding or updating mods on any machine (requires the [packwiz CLI](https://github.com/packwiz/packwiz/releases)), run inside `minecraft/`:
```bash
packwiz curseforge add mod-slug
packwiz update --all
```
Commit and push the updated `pack.toml`, `index.toml`, and `mods/*.pw.toml` files afterwards.

## Contributing & Feedback

Found a broken recipe, duplicate ore, or balance issue? Please open an [Issue](https://github.com/Bl4ckraven65/tech-and-fun-modpack/issues) using the bug report template.

## License

All custom scripts (`kubejs/`), configurations (`config/`), and pack documentation in this repository are licensed under the **MIT License**. Individual mods remain the property of their respective authors.