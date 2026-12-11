# Version Differences

Every supported Minecraft version lives on its own git branch. This page records what actually differs between them, so addon and datapack authors do not have to diff the source.

All numbers below were read from the branches themselves (`gradle.properties`, `git ls-tree`) and from each version's `version.json` (the same file the game uses), then cross-checked against [Minecraft Wiki - Pack format](https://minecraft.wiki/w/Pack_format). 26.4 was additionally checked against the decompiled 26.4 sources.

<details open>
<summary><b>Version support status</b></summary>

| MC version range | Status |
| --- | --- |
| 1.21 / 1.21.1 | LTS |
| 1.21.2 - 1.21.10 | EOL |
| 1.21.11 - 26.3 | LTS |
| 26.4 | Beta |

LTS = long-term support, fixes and ports still land here. EOL = kept for download only, no new work. Beta = actively porting, APIs and behaviour may still change.

</details>

<details open>
<summary><b>Branch matrix</b></summary>

| Branch | Minecraft | Mod version | Loaders | Fabric API | NeoForge | Datapack rules |
| --- | --- | --- | --- | --- | --- | --- |
| `1.21.1` | 1.21.1 | 3.9.2 | Fabric + NeoForge | 0.116.15+1.21.1 | 21.1.248 | yes |
| `1.21.11` | 1.21.11 | 3.9.0 | Fabric + NeoForge | 0.141.4+1.21.11 | 21.11.45 | yes |
| `26.1.2` | 26.1.2 | 3.9.0 | Fabric + NeoForge | 0.155.3+26.1.2 | 26.1.2.124 | yes |
| `26.2` | 26.2 | 3.9.0 | Fabric + NeoForge | 0.161.0+26.2 | 26.2.0.93 | yes |
| `26.3` | 26.3 | 3.9.0 | Fabric + NeoForge | 0.165.0+26.3 | 26.3.0.99 | yes |
| `26.4` | 26.4 | 3.9.2 | Fabric + NeoForge | 0.169.3+26.4 | 26.4.0.4-beta | yes |
| `future/26.4.x` | 26.4.1 | 3.9.1 | Fabric + NeoForge | 0.169.3+26.4.1 | 26.4.0.0-beta | yes |
| `fabric/1.21.4` | 1.21.4 | 3.8.5 | Fabric only | 0.119.4+1.21.4 | - | yes |
| `neoforge/1.21.4` | 1.21.4 | 3.8.5 | NeoForge only | - | 21.4.157 | yes |
| `fabric/1.21.5` | 1.21.5 | 3.8.4 | Fabric only | 0.128.2+1.21.5 | - | no |
| `fabric/1.21.8` | 1.21.8 | 3.8.4 | Fabric only | 0.136.1+1.21.8 | - | no |
| `fabric/1.21.9` | 1.21.9 | 3.8.4 | Fabric only | 0.134.1+1.21.9 | - | no |
| `fabric/1.21.10` | 1.21.10 | 3.8.4 | Fabric only | 0.138.4+1.21.10 | - | no |
| `neoforge/1.21.5` | 1.21.5 | 3.8.4 | NeoForge only | - | 21.5.98 | no |
| `neoforge/1.21.8` | 1.21.8 | 3.8.4 | NeoForge only | - | 21.8.54 | no |
| `neoforge/1.21.9` | 1.21.9 | 3.8.4 | NeoForge only | - | 21.9.16-beta | no |
| `neoforge/1.21.10` | 1.21.10 | 3.8.4 | NeoForge only | - | 21.10.64 | no |

26.4 rows are verified against the branch files, `version.json` and the decompiled 26.4 sources; they have not been run in game yet.

</details>

<details open>
<summary><b>Data pack format per version</b></summary>

Read from `version.json` inside each version's client jar. Since 1.21.9 the format is a `major.minor` pair used as `min_format` / `max_format`; older versions use a single `pack_format` number.

| Minecraft | Data pack format | Resource pack format | `pack.mcmeta` style |
| --- | --- | --- | --- |
| 1.21.1 | 48 | 34 | `pack_format` |
| 1.21.4 | 61 | 46 | `pack_format` |
| 1.21.5 | 71 | 55 | `pack_format` |
| 1.21.8 | 81 | 64 | `pack_format` |
| 1.21.9 | 88.0 | 69.0 | `min_format` / `max_format` |
| 1.21.10 | 88.0 | 69.0 | `min_format` / `max_format` |
| 1.21.11 | 94.1 | 75.0 | `min_format` / `max_format` |
| 26.1 - 26.1.2 | 101.1 | 84.0 | `min_format` / `max_format` |
| 26.2 | 107.1 | 88.0 | `min_format` / `max_format` |
| 26.3 | 121.0 | 97.1 | `min_format` / `max_format` |
| 26.4 | 129.0 | 104.0 | `min_format` / `max_format` |

A data pack that still uses a bare `pack_format` above 81 is rejected on 1.21.9 and newer; use the range form there.

</details>

<details>
<summary><b>Feature availability by generation</b></summary>

| Feature | Multi-platform (1.21.1 and newer) | Single-loader 3.8.5 (`*/1.21.4`) | Single-loader 3.8.4 (1.21.5 - 1.21.10) |
| --- | --- | --- | --- |
| Public API `virtuoel.pehkui.api` | yes | yes | yes |
| Datapack scale rules | yes | yes | **no** |
| Mod id | `pehkui` on 1.21.1; `pehkui-rebuilt` (provides `pehkui`) from 1.21.11 on | `pehkui` | `pehkui` |
| Fabric config | `config/pehkui/config.json` (KanosConfig) | same | same |
| NeoForge config | TOML; 26.4 splits into `client` / `local` / `synced` | TOML | TOML |
| NeoForge config screen | native `ConfigurationScreen` generated from the spec | native screen | native screen |
| Fabric config screen | Pehkui multi-tab screen | same | same |

</details>

<details>
<summary><b>How behaviour is delivered per loader</b></summary>

| Behaviour | Fabric side | NeoForge side |
| --- | --- | --- |
| Breeding children inherit averaged parent scale | `AnimalEntityMixin` / `FoxEntityMateGoalMixin` | `BabyEntitySpawnEvent` handler |
| Player respawn / dimension change keeps scale | `ServerPlayerEntityMixin` | `PlayerEvent.Clone` handler |
| Player join marks every scale for sync | `PlayerManagerMixin` | `PlayerEvent.PlayerLoggedInEvent` handler |
| Slime split copies scale | `SlimeEntityMixin` | `MobSplitEvent` handler |
| Start-tracking scale sync | `EntityMixin` hook | `PlayerEvent.StartTracking` handler |
| Villager breeding | shared `VillagerBreedTaskMixin` | shared `VillagerBreedTaskMixin` |

The single-loader branches follow the same split: `fabric/*` ships the mixins, `neoforge/*` ships the event handlers.

</details>

<details>
<summary><b>Datapack format notes</b></summary>

- Rule files live at `data/<namespace>/pehkui_scale_rules/<name>.json` on every branch that supports the feature (mod 3.8.5+).
- Scale type ids are always `pehkui:<type>`, regardless of the mod id being `pehkui` or `pehkui-rebuilt`.
- Pack metadata changed with 1.21.9: `pack.mcmeta` declares `min_format` / `max_format` instead of a bare `pack_format`.

</details>
