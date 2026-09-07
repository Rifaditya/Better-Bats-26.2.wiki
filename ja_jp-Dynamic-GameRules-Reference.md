# ⚙️ 動的ゲームルール（GameRules）リファレンス表

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

Category Identifier: **`better-bats:better_bats`** (§lBetter Bats)

Better Bats utilizes `DynamicGameRuleManager` from DasikLibrary to register dynamic, per-world GameRules that sync seamlessly with client configuration menus while backing live world gameplay logic.

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 📋 ゲームルール完全一覧表

| GameRule Namespace Key | Type | Default Value | Valid Range | Localization Display Title | Description & Behavior |
|---|---|---|---|---|---|
| `better-bats:bat_spawn_weight` | `Integer` | `30` | `0` - `Integer.MAX_VALUE` | Bat Spawn Weight | Weight modifier for natural bat spawning. Set to `0` to disable bat spawning entirely. |
| `better-bats:bat_guano_threshold` | `Integer` | `12000` | `20` - `Integer.MAX_VALUE` | Guano Timer Threshold | Roosting ticks required before triggering crop bone meal fertilization ($12000\text{ ticks} = 10\text{ min}$). |
| `better-bats:bat_drop_guano_item` | `Boolean` | `false` | `true` / `false` | Drop Physical Guano Item | When enabled, drops physical `bone_meal` items instead of purely applying crop growth. |
| `better-bats:bat_phototaxis` | `Boolean` | `true` | `true` / `false` | Phototaxis Orbiting | Enables bats to be attracted to lanterns, torches, and light sources at night. |
| `better-bats:bat_pest_control` | `Boolean` | `true` | `true` / `false` | Pest Control Dive-Bomb | Enables predatory dive-bombing attacks against silverfish and endermites. |
| `better-bats:bat_panic_vibrations` | `Boolean` | `true` | `true` / `false` | Acoustic Panic Response | Causes bats to scatter when sensing sprinting steps or explosion vibrations. |
| `better-bats:bat_flocking` | `Boolean` | `true` | `true` / `false` | 3D BOIDs Flocking | Governs cohesion, separation, and alignment flight algorithms. |
| `better-bats:bat_altitude_caps` | `Boolean` | `true` | `true` / `false` | Surface Altitude Ceiling | Restricts bats from flying higher than 12 blocks above terrain surface. |
| `better-bats:bat_genetics_enabled` | `Boolean` | `true` | `true` / `false` | Animal Genetics | Governs individual wingspan, speed, and attack attribute genetic variance. |

---

**Related**: [[HUD診断とクライアント設定|ja_jp-HUD-Diagnostics-and-Config-Screens]] | [[コマンドと進捗ガイド|ja_jp-Commands-and-Advancements-Guide]]