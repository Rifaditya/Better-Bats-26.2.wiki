# 🦇 자연 스폰 및 가중치 조정 메커니즘

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

| Parameter | Specification Details |
|---|---|
| **Spawn Injector Mixin** | `net.vanillaoutsider.betterbats.mixin.NaturalSpawnerMixin` |
| **Surface Spawn Mixin** | `net.vanillaoutsider.betterbats.mixin.BatMixin.betterbats$onCheckBatSpawnRules` |
| **Mob Category** | `MobCategory.AMBIENT` |
| **Vanilla Base Spawn Weight** | `10` |
| **Mod Default Weight** | `30` (`better-bats:bat_spawn_weight`) |
| **Valid Surface Spawn Block Tag** | `#minecraft:bats_spawnable_on` |
| **Surface Spawn Sky Light** | `Sky Light <= 7` (Nighttime or dark forest cover) |

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## 🌲 야간 지표면 스폰 메커니즘

In vanilla Minecraft, bats are restricted almost exclusively to dark underground depths. Better Bats extends spawning to the surface world during nighttime hours (`Sky Light <= 7`) over natural surface blocks (grass, leaves, stone), introducing twilight swarms outside caves.

---

## 🕳️ 동굴 스폰 가중치 동적 교체

The ambient spawner weight dynamically scales via `better-bats:bat_spawn_weight`:

$$P_{\text{spawn}} = \frac{W_{\text{bat}}}{\sum W_{\text{ambient}}}$$

Where $W_{\text{bat}}$ defaults to `30` (3x vanilla density), configurable without restarting the server.

---

**Next**: [[동적 게임 규칙(GameRules) 목록|ko_kr-Dynamic-GameRules-Reference]] | [[박쥐 생태 및 낮 휴식|ko_kr-Bat-Ecology-and-Photophobia]]