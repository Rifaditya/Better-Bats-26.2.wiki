# 🦇 Естественный спавн и модификаторы веса

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Отказ от ответственности относительно исходного кода**: Документация в этой вики отражает **текущее состояние исходного кода в репозитории**, которое может содержать недавние невыпущенные коммиты или разрабатываемые функции, опережающие общедоступные сборки на CurseForge и Modrinth.

| Parameter | Specification Details |
|---|---|
| **Spawn Injector Mixin** | `net.vanillaoutsider.betterbats.mixin.NaturalSpawnerMixin` |
| **Surface Spawn Mixin** | `net.vanillaoutsider.betterbats.mixin.BatMixin.betterbats$onCheckBatSpawnRules` |
| **Mob Category** | `MobCategory.AMBIENT` |
| **Vanilla Base Spawn Weight** | `10` |
| **Mod Default Weight** | `30` (`better-bats:bat_spawn_weight`) |
| **Valid Surface Spawn Block Tag** | `#minecraft:bats_spawnable_on` |
| **Surface Spawn Sky Light** | `Sky Light <= 7` (Nighttime or dark forest cover) |

> ☕ *Заметка соло-разработчика*: Если вам нравятся реалистичные 3D-стаи летучих мышей и удобрение посевов гуано, поддержите меня на [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🌲 Ночной спавн на поверхности

In vanilla Minecraft, bats are restricted almost exclusively to dark underground depths. Better Bats extends spawning to the surface world during nighttime hours (`Sky Light <= 7`) over natural surface blocks (grass, leaves, stone), introducing twilight swarms outside caves.

---

## 🕳️ Динамическая замена веса в пещерах

The ambient spawner weight dynamically scales via `better-bats:bat_spawn_weight`:

$$P_{\text{spawn}} = \frac{W_{\text{bat}}}{\sum W_{\text{ambient}}}$$

Where $W_{\text{bat}}$ defaults to `30` (3x vanilla density), configurable without restarting the server.

---

**Next**: [[Таблица правил GameRules|ru_ru-Dynamic-GameRules-Reference]] | [[Экология и дневной насест|ru_ru-Bat-Ecology-and-Photophobia]]