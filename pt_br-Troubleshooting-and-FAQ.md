# ❓ Solução de problemas e perguntas frequentes (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

## ❓ Perguntas frequentes e soluções

### Q1: Why are bats not spawning in my world?
1. Check the active GameRule value using `/gamerule better-bats:bat_spawn_weight`. If set to `0`, spawning is completely disabled.
2. Remember that surface spawning requires nighttime or dark forest overhangs (`Sky Light <= 7`) over valid spawn blocks (`#minecraft:bats_spawnable_on`).

### Q2: Why are changes in `better-bats.json` not taking effect in my existing world?
Config file options provide default values for **newly created worlds**. In existing worlds, GameRules take precedence. Use `/gamerule` or the in-game World Edit GameRules screen to update settings on an active world.

### Q3: Why do bats scatter suddenly in caves?
Bats possess acoustic sensitivity. Sprinting without sneaking, exploding TNT, or mining blocks nearby triggers the panic scattering response (`BatPanicGoal`).

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

**Guides**: [[Tabela de GameRules dinâmicas|pt_br-Dynamic-GameRules-Reference]] | [[Diagnósticos HUD e telas|pt_br-HUD-Diagnostics-and-Config-Screens]]