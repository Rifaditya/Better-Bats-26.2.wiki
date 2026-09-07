# 📦 Minecraft 26.2 技術導入＆セットアップガイド

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

| Parameter | Specification Details |
|---|---|
| **Target Version** | Minecraft 26.2 (Stable) / 26.3 |
| **Java JDK** | Java 25 (Adoptium HotSpot `jdk-25.0.3.9-hotspot`) |
| **Fabric Loader** | `>=0.19.1` |
| **Fabric API** | `0.150.1+26.2` |
| **DasikLibrary Dependency** | `>=1.8.9` |
| **Mod Version** | `1.1.28+26.2` |
| **Jar File Naming** | `better-bats-1.1.28+26.2.jar` |
| **Main Entrypoint** | `net.vanillaoutsider.betterbats.BetterBatsFabric` |
| **Client Entrypoint** | `net.vanillaoutsider.betterbats.BetterBatsFabricClient` |
| **ModMenu Entrypoint** | `net.vanillaoutsider.betterbats.config.ModMenuIntegration` |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 📖 主要技術仕様の概要

Minecraft 26.2 serves as the primary modern platform anchor for Better Bats. All AI goal stacks, spatial vector physics, and custom GameRules are compiled directly against the updated Mojang mappings and Fabric API toolchain.

---

## 🛠️ インストールと初期設定

1. Place `better-bats-1.1.28+26.2.jar` and `dasik-library-1.8.9.jar` into your server or client `mods/` folder.
2. Ensure **Fabric Loader 0.19.1+** and **Fabric API** are present.
3. Launch Minecraft. On first startup, `better-bats.json` is generated under `.minecraft/config/`.

---

**Links**: [[バージョン互換性|ja_jp-Version-Compatibility]] | [[動的ゲームルール一覧表|ja_jp-Dynamic-GameRules-Reference]]