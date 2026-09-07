# 🌱 구아노 생산 및 농작물 자동 비료 시비

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

| Parameter | Specification Details |
|---|---|
| **NBT Persistence Tag** | `betterbats:guano_ticks` (Integer) |
| **Default Timer Threshold** | `12000 ticks` ($600\text{ seconds} / 10\text{ minutes}$) |
| **Speed GameRule Key** | `better-bats:bat_guano_threshold` |
| **Item Drop GameRule Key** | `better-bats:bat_drop_guano_item` (Default: `false`) |
| **Crop Target Interface** | `net.minecraft.world.level.block.BonemealableBlock` |
| **Farmland Search Depth** | Up to `20 blocks` vertically below roost position |
| **Fertilizer Particles** | `HAPPY_VILLAGER` (Success) / `MYCELIUM` (Soil drop) |
| **Item Entity Drop** | `minecraft:bone_meal` (When item drop enabled) |

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## ⌛ 구아노 누적 및 시비 메커니즘

While a bat is roosting (`isResting() == true`), each game tick increments its internal `guano_ticks` counter. Once the counter reaches the threshold specified by `better-bats:bat_guano_threshold`:
1. A downward raycast checks up to 20 blocks below the bat's position.
2. If a `BonemealableBlock` (e.g. wheat, carrots, potatoes, beetroots) is detected, bone meal fertilization is applied automatically with green `HAPPY_VILLAGER` sparkles.
3. If `better-bats:bat_drop_guano_item` is `true`, a physical `minecraft:bone_meal` item drops at the ground coordinate.
4. The `guano_ticks` counter resets to `0`.

---

## 🌾 작물 및 토양 반응

$$\text{Fertilization Interval} = \frac{T_{\text{threshold}}}{20.0} \quad (\text{seconds})$$

Setting `bat_guano_threshold` to a lower value increases the frequency of automatic crop fertilization.

---

**Next**: [[동적 게임 규칙(GameRules) 목록|ko_kr-Dynamic-GameRules-Reference]] | [[박쥐 생태 및 낮 휴식|ko_kr-Bat-Ecology-and-Photophobia]]