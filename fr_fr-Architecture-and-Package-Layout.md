# 🏛️ Architecture système et organisation des paquets

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Clause de non-responsabilité relative au code source** : La documentation de ce Wiki reflète **l'état actuel du code source dans le dépôt**, incluant d'éventuels commits récents non publiés sur CurseForge ou Modrinth.

| Design Principle | Architectural Policy |
|---|---|
| **Core Philosophy** | Vanilla Outsider (VO) — Diegetic, non-destructive, input-consistent |
| **Design Rule** | 1 File, 1 Function Law (Single-responsibility Cohesion) |
| **Main Package Namespace** | `net.vanillaoutsider.betterbats` |
| **Thread Safety Model** | Server-Thread Main Looper Sync (No async world mutation) |

> ☕ *Note du développeur*: Si vous appréciez les nuées de chauves-souris en 3D réaliste fertilisant vos cultures avec leur guano, soutenez mon travail sur [Ko-fi](https://ko-fi.com/dasikigaijin) !

---

## 🌳 Arborescence des paquets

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

## 🧩 Responsabilités des classes

- `BatFlightHelper`: Stateless mathematical engine computing flocking, cohesion, separation, alignment, and altitude bounds.
- `BatRoostHelper`: Checks valid roosting blocks (dripstone, chains, lanterns, leaves, solid ceilings).
- `BatMixin`: Surgical bytecode hooks ensuring complete vanilla world-save safety.

---

**Next**: [[Référence des Mixins|fr_fr-Mixin-Reference-and-Hooks]] | [[Profils comportementaux AI|fr_fr-Behavior-Profiles-and-Conditions]]