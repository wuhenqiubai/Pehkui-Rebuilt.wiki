# Version Differences

Every supported Minecraft version lives on its own git branch. This page records what actually differs between them, so addon and datapack authors do not have to diff the source.

<details open>
<summary><b>Branch matrix</b></summary>

| Branch | Minecraft | Mod version | Loaders | Fabric API | NeoForge | Layout |
| --- | --- | --- | --- | --- | --- | --- |
| `26.4` | 26.4 | 3.9.2 | Fabric + NeoForge | 0.169.3+26.4 | 26.4.0.4-beta | `common` + `fabric` + `neoforge` |
| `future/26.4.x` | 26.4.1 | 3.9.1 | Fabric + NeoForge | 0.169.3+26.4.1 | 26.4.0.0-beta | `common` + `fabric` + `neoforge` |
| `26.3` | 26.3 | 3.9.0 | Fabric + NeoForge | 0.165.0+26.3 | 26.3.0.99 | `common` + `fabric` + `neoforge` |
| `26.2` | 26.2 | 3.9.0 | Fabric + NeoForge | 0.161.0+26.2 | 26.2.0.93 | `common` + `fabric` + `neoforge` |
| `26.1.2` | 26.1.2 | 3.9.0 | Fabric + NeoForge | 0.155.3+26.1.2 | 26.1.2.124 | `common` + `fabric` + `neoforge` |
| `1.21.11` | 1.21.11 | 3.9.0 | Fabric + NeoForge | 0.141.4+1.21.11 | 21.11.45 | `common` + `fabric` + `neoforge` |
| `1.21.1` | 1.21.1 | 3.9.2 | Fabric + NeoForge | 0.116.15+1.21.1 | 21.1.248 | `common` + `fabric` + `neoforge` |
| `fabric/1.21.10` | 1.21.10 | 3.8.4 | Fabric only | 0.138.4+1.21.10 | - | single module |
| `fabric/1.21.4` | 1.21.4 | 3.8.5 | Fabric only | 0.119.4+1.21.4 | - | single module |
| `neoforge/1.21.10` | 1.21.10 | 3.8.4 | NeoForge only | - | 21.10.64 | single module |

</details>

<details>
<summary><b>Feature availability by generation</b></summary>

| Feature | Multi-platform (1.21.1 and newer) | Single-loader (`fabric/1.21.x`, `neoforge/1.21.x`) |
| --- | --- | --- |
| Public API `virtuoel.pehkui.api` | yes | yes |
| Datapack scale rules (`data/<ns>/pehkui_scale_rules/*.json`) | yes | **no** - rule files are never loaded |
| Mod id | `pehkui` on 1.21.1; `pehkui-rebuilt` with `provides: ["pehkui"]` from 1.21.11 on | `pehkui` |
| Fabric config | `config/pehkui/config.json` (KanosConfig) | same |
| NeoForge config | TOML; 26.4 uses `client` / `local` / `synced` files | same |
| NeoForge config screen | native `ConfigurationScreen` generated from the config spec | native screen |
| Fabric config screen | Pehkui's own multi-tab screen | same |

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
| Villager breeding | shared `VillagerBreedTaskMixin` (common) | shared `VillagerBreedTaskMixin` (common) |

The single-loader branches follow the same split: `fabric/1.21.x` ships the mixins, `neoforge/1.21.x` ships the event handlers.

</details>

<details>
<summary><b>Datapack format notes</b></summary>

- Rule files live at `data/<namespace>/pehkui_scale_rules/<name>.json` on every branch that supports the feature.
- Pack metadata changed with 1.21.9: `pack.mcmeta` declares `min_format` / `max_format` instead of a bare `pack_format`. A data pack with `pack_format` above 81 is rejected. 26.3 uses format 121; for other versions check [Minecraft Wiki - Pack format](https://minecraft.wiki/w/Pack_format#Data_pack_format_history).
- Scale type ids are always namespaced `pehkui:<type>`, regardless of the mod id being `pehkui` or `pehkui-rebuilt`.

</details>
