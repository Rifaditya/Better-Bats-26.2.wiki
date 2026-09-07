# 🔊 効果音とビジュアルパーティクル一覧

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

## 🎨 パーティクル放出マトリクス

| Particle Type | Trigger Condition | Quantity | Spread / Velocity | Description |
|---|---|---|---|---|
| `ParticleTypes.SCULK_SOUL` | Echolocation click in dark caves (`Sky=0`, `Block<4`) | `2` | `dx:0.08, dy:0.08, dz:0.08`, Speed `0.02` | Echolocation sonic pulse emitted from bat head |
| `ParticleTypes.HAPPY_VILLAGER` | Successful guano crop bonemeal growth | `5` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Green sparkles around fertilized crop |
| `ParticleTypes.MYCELIUM` | Guano accumulation on non-crop soil | `3` | `dx:0.2, dy:0.1, dz:0.2`, Speed `0.01` | Spore particles over soil block |
| `ParticleTypes.CRIT` | Nighttime phototaxis light orbiting (`BatHuntLightGoal`) | `3` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Critical trail particles emitted near light center |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 🎵 サウンドイベント一覧

- `BAT_TAKEOFF`: Pitch `1.0f`, volume `0.8f`, played upon panic scattering.
- `PHANTOM_FLAP`: Pitch `0.6f`, volume `0.5f`, played during aggressive dive-bomb attacks.
- `BAT_AMBIENT`: Pitch `0.5f`, emitted during light orbiting and hunting.

---

**Related**: [[音響エコーと振動パニック|ja_jp-Acoustic-Echolocation-and-Panic]] | [[グアノ生成と作物施肥|ja_jp-Guano-Production-and-Crop-Fertilization]]