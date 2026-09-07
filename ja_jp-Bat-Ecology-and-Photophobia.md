# 🦇 コウモリの生態、走光忌避と昼間休息メカニクス

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

| Feature Parameter | Specification Details |
|---|---|
| **Primary AI Goal Class** | `net.vanillaoutsider.betterbats.ai.BatSleepGoal` |
| **Roost Validator Class** | `net.vanillaoutsider.betterbats.ai.BatRoostHelper` |
| **Daytime Sky Light Limit** | `Sky Light == 0` |
| **Daytime Block Light Limit** | `Block Light <= 7` |
| **Roost Search Radius** | `16 blocks` (Horizontal) / `10 blocks` (Vertical) |
| **Cluster Preference** | Prefers roosting within `5x3x5` blocks of existing resting bats |
| **Supported Roost Surfaces** | Solid ceilings, stalactites, lanterns, chains, fences, walls, leaves |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## ☀️ 昼間の走光忌避システム

When the sun rises in the Overworld (`world.isDay()`), bats activate **photophobia**. Bats will refuse to remain in exposed areas where daylight reaches (`Sky Light > 0`). Instead, they search for dark subterranean caverns or dense overhangs (`Sky Light == 0` and `Block Light <= 7`).

---

## 🪨 休息可能な天井・設置面

`BatRoostHelper` dynamically evaluates ceiling blocks suitable for inverted hanging:
- Pointed dripstone tips (`#minecraft:pointed_dripstone`).
- Ceiling-mounted chains (`minecraft:chain`) and iron bars.
- Lantern bases (`minecraft:lantern`, `minecraft:soul_lantern`).
- Leaves in dark forest canopies.
- Any solid opaque block underside with clear air underneath.

---

**Next**: [[3D BOIDs群飛と物理計算|ja_jp-3D-BOIDs-Flocking-and-Steering]] | [[グアノ生成と作物施肥|ja_jp-Guano-Production-and-Crop-Fertilization]]