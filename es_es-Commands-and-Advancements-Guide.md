# 📜 Guía de comandos y sistema de avances

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

| Feature Domain | Implementation Status | Technical Mechanism |
|---|---|---|
| **Custom Brigadier Subtrees** | Not Implemented (By Design) | Integrated directly with vanilla `/gamerule` system |
| **Custom Advancement JSONs** | Not Implemented (By Design) | Leverages vanilla mob triggers and Advancement criteria |
| **GameRule Registration** | Active | `DynamicGameRuleManager.integerRule()` & `booleanRule()` |

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📌 Estándar de marca auténtica sin comandos ficticios

In strict adherence to the **Authentic Branding Standard (Anti-Deception Invariant)**, Better Bats does not register artificial or redundant `/betterbats` subcommands when vanilla Minecraft already provides native infrastructure. All configuration is handled cleanly through vanilla `/gamerule`.

---

## 🎮 Comandos mediante GameRules

Administrators can query and modify bat behaviors directly in chat:
```text
/gamerule better-bats:bat_spawn_weight 45
/gamerule better-bats:bat_guano_threshold 6000
/gamerule better-bats:bat_drop_guano_item true
/gamerule better-bats:bat_pest_control false
```

---

**See full list**: [[Tabla de reglas GameRules|es_es-Dynamic-GameRules-Reference]]