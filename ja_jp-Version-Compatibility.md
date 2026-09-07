# 📦 バージョン＆ローダー互換性マトリクス

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

| Minecraft Target | Mod Version | Build JAR Name | DasikLibrary Version | Compatibility Status |
|---|---|---|---|---|
| **MC 26.3** (Modern Lead) | `1.1.39+26.3` | `better-bats-1.1.39+26.3.jar` | `>=1.8.39` | 🟢 Active Mainline Release |
| **MC 26.2** (Modern Predecessor) | `1.1.28+26.2` | `better-bats-1.1.28+26.2.jar` | `>=1.8.9` | 🟢 Active Mainline Release |
| **MC 26.1.2** (Legacy Anchor) | `1.1.20-26.1.2` | `better-bats-1.1.20-26.1.2.jar` | `>=1.8.0` | 🟡 Maintained Legacy Branch |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 🔒 1 Jar 1 Version 原則と厳格なバージョン境界

Better Bats strictly enforces the **1 Jar 1 Version** architectural mandate:
- **`fabric.mod.json` Bounds**: Each compiled artifact declares strict upper and lower version bounds (`"minecraft": ">=26.2 <26.3"`), preventing illegal multi-version classloading failures.
- **`ModVersionGuard`**: An automatic security check validates the running Minecraft environment on initialization. If loaded on an unsupported minor version, it halts gracefully with descriptive telemetry rather than crashing bytecode pipelines.

---

## 🧭 アーキテクチャ依存関係

- [[MC 26.2 技術導入ガイド|ja_jp-Minecraft-26.2-Guide]]
- [[開発環境構築とビルド|ja_jp-Developer-Setup-and-Building]]
- [[他Mod向け連携ガイド|ja_jp-Consumer-Mods-Integration-Guide]]