# 🏛️ Systemarchitektur & Paket-Layout

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Quellcode-Hinweis**: Die Dokumentation in diesem Wiki gibt den **aktuellen Stand des Quellcodes im Repository** wieder, einschließlich unfertiger Commits und Entwicklungsfunktionen vor der offiziellen Veröffentlichung auf CurseForge und Modrinth.

| Design Principle | Architectural Policy |
|---|---|
| **Core Philosophy** | Vanilla Outsider (VO) — Diegetic, non-destructive, input-consistent |
| **Design Rule** | 1 File, 1 Function Law (Single-responsibility Cohesion) |
| **Main Package Namespace** | `net.vanillaoutsider.betterbats` |
| **Thread Safety Model** | Server-Thread Main Looper Sync (No async world mutation) |

> ☕ *Solo-Entwickler-Notiz*: Wenn dir die realistischen 3D-Fledermausschwärme und die Guano-Düngung deiner Felder gefallen, unterstütze mich gerne auf [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🌳 Paket-Hierarchiebaum

```
net.vanillaoutsider.betterbats
├── BetterBatsFabric.java          # Mod initialization, GameRules registration
├── BetterBatsFabricClient.java    # Client render layer, debug toggles
├── ai/                            # AI Goal domain logic
│   ├── BatDiveBombGoal.java       # Predatory hunting of silverfish/endermites
│   ├── BatFlightHelper.java       # 3D BOIDs flocking and vector math
│   ├── BatHuntLightGoal.java      # Nighttime phototaxis light orbiting
│   ├── BatPanicGoal.java          # Vibration acoustic panic dispersion
│   ├── BatRoostHelper.java        # Daytime roost surface validator
│   └── BatSleepGoal.java          # Roosting and guano accumulation
├── config/                        # YACL v3 and Cloth Config menus
│   ├── BetterBatsConfig.java      # Plain Java config data model
│   └── ModMenuIntegration.java    # ModMenu screen factory provider
└── mixin/                         # Bytecode injection layer
    ├── BatMixin.java              # Injects AI goals, flight forces, save data
    ├── GameEventDispatcherMixin.java # Acoustic vibration listener hook
    └── NaturalSpawnerMixin.java   # Dynamic ambient spawner weight replacement
```

---

## 🧩 Klassenverantwortlichkeiten

- `BatFlightHelper`: Stateless mathematical engine computing flocking, cohesion, separation, alignment, and altitude bounds.
- `BatRoostHelper`: Checks valid roosting blocks (dripstone, chains, lanterns, leaves, solid ceilings).
- `BatMixin`: Surgical bytecode hooks ensuring complete vanilla world-save safety.

---

**Next**: [[Mixin-Referenz & Injektionen|de_de-Mixin-Reference-and-Hooks]] | [[Verhaltensprofile & Status|de_de-Behavior-Profiles-and-Conditions]]