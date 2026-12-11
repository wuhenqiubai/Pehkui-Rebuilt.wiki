# Pehkui Rebuilt

Pehkui Rebuilt is an independent rebuild of **Pehkui**, the library mod that lets other mods, commands and datapacks change entity scale - and with it hitboxes, movement, reach, camera behaviour, item drops, projectiles and explosions.

The public API (`virtuoel.pehkui.api`) stays compatible with upstream, and the mod still declares itself as a `pehkui` provider, so mods and datapacks written for Pehkui keep working.

## Version support status

| MC version range | Status |
| --- | --- |
| 1.21 / 1.21.1 | LTS |
| 1.21.2 - 1.21.10 | EOL |
| 1.21.11 - 26.3 | LTS |
| 26.4 | Beta |

## Wiki pages

| Page | Contents |
| --- | --- |
| [Datapack Scale Rules](Datapack-Scale-Rules) | JSON format, conditions, operations, examples, troubleshooting |
| [Version Differences](Version-Differences) | Branch matrix, per-generation features, config and loader differences |

## Which build do I need?

| Minecraft | Branch | Loaders | Mod version |
| --- | --- | --- | --- |
| 26.4 | `26.4` | Fabric + NeoForge | 3.9.2 |
| 26.4.1 | `future/26.4.x` | Fabric + NeoForge | 3.9.1 |
| 26.3 | `26.3` | Fabric + NeoForge | 3.9.0 |
| 26.2 | `26.2` | Fabric + NeoForge | 3.9.0 |
| 26.1.2 | `26.1.2` | Fabric + NeoForge | 3.9.0 |
| 1.21.11 | `1.21.11` | Fabric + NeoForge | 3.9.0 |
| 1.21.1 | `1.21.1` | Fabric + NeoForge | 3.9.2 |
| 1.21.10 / 1.21.4 | `fabric/*`, `neoforge/*` | one loader per branch | 3.8.4 / 3.8.5 |

> Datapack scale rules exist on mod **3.8.5+**: the multi-platform branches plus `fabric/1.21.4` / `neoforge/1.21.4`. Branches on 3.8.4 (1.21.5 through 1.21.10) do not load rule files. See [Version Differences](Version-Differences).

## Links

- Source: <https://github.com/wuhenqiubai/Pehkui-Rebuilt>
- Issues: <https://github.com/wuhenqiubai/Pehkui-Rebuilt/issues>
