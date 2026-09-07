# ❓ 疑难解答与常见问题 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **代码仓库源码免责声明**：本维基文档反映了**仓库当前的源代码状态**，可能包含领先于 CurseForge 与 Modrinth 上公开发布版本的最新开发提交或未发布功能。

## ❓ 常见问题及解决方案

### Q1: Why are bats not spawning in my world?
1. Check the active GameRule value using `/gamerule better-bats:bat_spawn_weight`. If set to `0`, spawning is completely disabled.
2. Remember that surface spawning requires nighttime or dark forest overhangs (`Sky Light <= 7`) over valid spawn blocks (`#minecraft:bats_spawnable_on`).

### Q2: Why are changes in `better-bats.json` not taking effect in my existing world?
Config file options provide default values for **newly created worlds**. In existing worlds, GameRules take precedence. Use `/gamerule` or the in-game World Edit GameRules screen to update settings on an active world.

### Q3: Why do bats scatter suddenly in caves?
Bats possess acoustic sensitivity. Sprinting without sneaking, exploding TNT, or mining blocks nearby triggers the panic scattering response (`BatPanicGoal`).

> ☕ *独立开发者寄语*：如果你喜欢蝙蝠逼真的三维群飞和鸟粪为庄稼施肥的生态体验，欢迎在 [Ko-fi](https://ko-fi.com/dasikigaijin) 上支持我的独立开发！

---

**Guides**: [[动态游戏规则参考表|zh_cn-Dynamic-GameRules-Reference]] | [[HUD 诊断与配置界面|zh_cn-HUD-Diagnostics-and-Config-Screens]]