# ❓ トラブルシューティングとよくある質問 (FAQ)

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

## ❓ よくある質問と解決策

### Q1: Why are bats not spawning in my world?
1. Check the active GameRule value using `/gamerule better-bats:bat_spawn_weight`. If set to `0`, spawning is completely disabled.
2. Remember that surface spawning requires nighttime or dark forest overhangs (`Sky Light <= 7`) over valid spawn blocks (`#minecraft:bats_spawnable_on`).

### Q2: Why are changes in `better-bats.json` not taking effect in my existing world?
Config file options provide default values for **newly created worlds**. In existing worlds, GameRules take precedence. Use `/gamerule` or the in-game World Edit GameRules screen to update settings on an active world.

### Q3: Why do bats scatter suddenly in caves?
Bats possess acoustic sensitivity. Sprinting without sneaking, exploding TNT, or mining blocks nearby triggers the panic scattering response (`BatPanicGoal`).

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

**Guides**: [[動的ゲームルール一覧表|ja_jp-Dynamic-GameRules-Reference]] | [[HUD診断とクライアント設定|ja_jp-HUD-Diagnostics-and-Config-Screens]]