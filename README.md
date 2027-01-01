# Hexxit Adventure Bedrock — Minecraft Bedrock Add-On

Hexxit Adventure Bedrock is a Hexxit-style adventure add-on (behavior pack) for Minecraft Bedrock Edition that brings hostile exploration mobs into your worlds: a Goblin Raider that spawns in dark forest biomes, a Pirate Raider that stalks beaches and ocean shores with sword or bow, and a Shadow Wraith, an undead stalker that burns in daylight. Each mob has its own health, attack damage, spawn rules, targeting AI and loot table, so night-time exploration and coastal travel become genuinely dangerous again — in the spirit of the classic Hexxit modpack, rebuilt with Bedrock-native data.

## Install

1. Run the build to produce the `.mcaddon` file (or use the provided pack folder).
2. Import the pack:
   - Windows: double-click the `.mcaddon` file, or import via Minecraft's settings.
   - Mobile: open the file with Minecraft.
   - Console: direct file import is not supported; apply the pack through a realm or a compatible device.
3. Create a new world (or edit an existing one) and enable the "Hexxit Adventure Bedrock" behavior pack under Add-Ons.
4. Enable cheats if you want to use the summon commands below.

## Use

- Mobs spawn naturally according to their spawn rules:
  - Goblin Raider: forest biomes, light level 0–0.5 (darkness), groups of 1–3, easy+ difficulty.
  - Pirate Raider: beach and ocean biomes, light level 0–0.6, groups of 1–2, easy+ difficulty, may carry an iron sword or bow.
  - Shadow Wraith: any overworld biome, very dark (light ≤ 0.25), single spawns, normal+ difficulty, burns in daylight.
- To summon manually:
  - `/summon hexxit:goblin_raider`
  - `/summon hexxit:pirate_raider`
  - `/summon hexxit:shadow_wraith`
- Loot on defeat:
  - Goblin Raider: emeralds, iron nuggets, bread.
  - Pirate Raider: gold ingots, iron swords, cooked salmon.
  - Shadow Wraith: coal, occasionally a diamond.

## Notes

- This is a behavior pack only. Models, textures, animations and sounds are not included; the mobs will use default placeholder visuals unless a resource pack with client entity definitions and textures is added.
- Hexxit is originally a Java Edition modpack; this add-on recreates its adventure spirit with Bedrock-native behavior data, not the original mods.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/ae27800e-376f-4090-8cd4-28e40f1d3a07?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=ae27800e-376f-4090-8cd4-28e40f1d3a07
