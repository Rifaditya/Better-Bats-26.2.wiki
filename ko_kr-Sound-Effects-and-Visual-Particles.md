# 🔊 음향 효과 및 시각 입자 레퍼런스

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

## 🎨 파티클 방출 매트릭스

| Particle Type | Trigger Condition | Quantity | Spread / Velocity | Description |
|---|---|---|---|---|
| `ParticleTypes.SCULK_SOUL` | Echolocation click in dark caves (`Sky=0`, `Block<4`) | `2` | `dx:0.08, dy:0.08, dz:0.08`, Speed `0.02` | Echolocation sonic pulse emitted from bat head |
| `ParticleTypes.HAPPY_VILLAGER` | Successful guano crop bonemeal growth | `5` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Green sparkles around fertilized crop |
| `ParticleTypes.MYCELIUM` | Guano accumulation on non-crop soil | `3` | `dx:0.2, dy:0.1, dz:0.2`, Speed `0.01` | Spore particles over soil block |
| `ParticleTypes.CRIT` | Nighttime phototaxis light orbiting (`BatHuntLightGoal`) | `3` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Critical trail particles emitted near light center |

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## 🎵 음향 이벤트 트리거

- `BAT_TAKEOFF`: Pitch `1.0f`, volume `0.8f`, played upon panic scattering.
- `PHANTOM_FLAP`: Pitch `0.6f`, volume `0.5f`, played during aggressive dive-bomb attacks.
- `BAT_AMBIENT`: Pitch `0.5f`, emitted during light orbiting and hunting.

---

**Related**: [[음향 반향정위 및 진동 패닉|ko_kr-Acoustic-Echolocation-and-Panic]] | [[구아노 생성 및 작물 비료|ko_kr-Guano-Production-and-Crop-Fertilization]]