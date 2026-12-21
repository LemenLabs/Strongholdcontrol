# StrongholdControl

A small data-resource mod for **Minecraft 1.19.2** that replaces the stronghold structure-set definition supplied by **YUNG's Better Strongholds**.

## What it changes

It supplies `data/betterstrongholds/worldgen/structure_set/stronghold.json` with the settings from the supplied Strongheld datapack:

- salt: `596881924`
- spacing: `80`
- separation: `50`
- first ring distance: `80` chunks
- ring thickness: `96` chunks
- maximum ring section: `1`

YUNG's Better Strongholds 3.2.0 uses a custom ring placement algorithm. In that algorithm, `max_ring_section: 1` restricts placement to the first eligible ring section; the first ring section contains three candidate stronghold positions. This is intended to produce **three strongholds total**, not three in every region.

## Requirements

- Minecraft 1.19.2
- Java 17
- Fabric Loader (also usable on Quilt when running Fabric-compatible mods)
- YUNG's Better Strongholds for 1.19.2, version 3.2.0
- The dependencies required by YUNG's Better Strongholds, including YUNG's API and Cloth Config

This mod does not replace YUNG's Better Strongholds. It changes its structure placement data, so YUNG's Better Strongholds must remain installed.

## Installation

Put `strongholdcontrol-1.0.0.jar` in the server's `mods` folder alongside YUNG's Better Strongholds and its dependencies. Clients do not need this mod for a dedicated server's world generation, but installing the same modpack on clients keeps the pack consistent.

Remove the old Strongheld datapack from the world's `datapacks` folder to avoid competing definitions. Back up an existing world before changing world-generation mods or datapacks.

## Important limitations

- Structure placement is determined when a world is created. Use a **new world** to test the change.
- Already generated strongholds and chunks are not deleted or moved.
- The configuration controls the eligible ring section. It does not scan the world and delete extra strongholds that may already exist.
- Minecraft's structure placement is seed-dependent. Validate the three locations in a newly created world before using this on a long-running server.

## Build

Use Java 17 and Gradle 8.x. From this directory run:

```bash
gradle build
```

The mod JAR will be in `build/libs/`.

## GitHub

Commit the project files and `src/`. Do not commit `.gradle/` or `build/`.
