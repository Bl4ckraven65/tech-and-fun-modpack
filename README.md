# Tech and Fun

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-62B47A?style=flat-square)
![Loader](https://img.shields.io/badge/Modloader-NeoForge-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Development-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

**Tech and Fun** is a curated tech-focused modpack for **Minecraft 1.21.1 (NeoForge)** designed to bridge the gap between bloated kitchen-sink packs and overly tedious expert packs.

## Core Design Philosophy

- **Centered Around AE2:** Applied Energistics 2 is the logistical backbone of the pack—emphasizing channel planning, sub-networks, and clean auto-crafting.
- **Rewarding Multiblocks, Zero Microcrafting:** Large industrial machines and multiblock structures take center stage without forcing 15-step manual crafting chains for basic components.
- **No Create Dependency:** Built purely around classic and modern tech mods (machines, power grids, gases, and digital logistics) without mandatory kinetic contraptions.
- **Curated & Performant:** Focused mod selection paired with modern performance optimizations for high FPS and stable server TPS.

## Core Mods (WIP)

- **Storage & Logistics:** Applied Energistics 2, Advanced AE, Applied Mekanistics, GuideME
- **Tech & Power:** Mekanism, Mekanism: Generators, Powah
- **Tweaks & Progression:** KubeJS, Just Enough Items (JEI), Jade
- **Performance:** Sodium, Lithium, ModernFix, FerriteCore, ImmediatelyFast

## Local Development Setup

This repository tracks `config/`, `kubejs/`, and pack metadata (`.jar` files are excluded via `.gitignore`).

1. Install **Prism Launcher** and create a **Minecraft 1.21.1** instance with **NeoForge**.
2. Clone this repository directly into the instance's `minecraft/` directory:
   ```bash
   git clone https://github.com/Bl4ckraven65/tech-and-fun-modpack.git .
   ```
3. Install the required mods via Prism Launcher (see `modlist.md` once exported).

## Contributing & Feedback

Found a broken recipe, duplicate ore, or balance issue? Please open an [Issue](https://github.com/Bl4ckraven65/tech-and-fun-modpack/issues) using the bug report template.

## License

All custom scripts (`kubejs/`), configurations (`config/`), and pack documentation in this repository are licensed under the **MIT License**. Individual mods remain the property of their respective authors.