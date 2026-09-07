# 📦 마인크래프트 26.2 설치 및 기술 가이드

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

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

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## 📖 핵심 기술 사양 개요

Minecraft 26.2 serves as the primary modern platform anchor for Better Bats. All AI goal stacks, spatial vector physics, and custom GameRules are compiled directly against the updated Mojang mappings and Fabric API toolchain.

---

## 🛠️ 설치 및 설정 절차

1. Place `better-bats-1.1.28+26.2.jar` and `dasik-library-1.8.9.jar` into your server or client `mods/` folder.
2. Ensure **Fabric Loader 0.19.1+** and **Fabric API** are present.
3. Launch Minecraft. On first startup, `better-bats.json` is generated under `.minecraft/config/`.

---

**Links**: [[버전 호환성 매트릭스|ko_kr-Version-Compatibility]] | [[동적 게임 규칙(GameRules) 목록|ko_kr-Dynamic-GameRules-Reference]]