# 🔊 Справочник звуковых эффектов и частиц

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Отказ от ответственности относительно исходного кода**: Документация в этой вики отражает **текущее состояние исходного кода в репозитории**, которое может содержать недавние невыпущенные коммиты или разрабатываемые функции, опережающие общедоступные сборки на CurseForge и Modrinth.

## 🎨 Матрица эмиссии частиц

| Particle Type | Trigger Condition | Quantity | Spread / Velocity | Description |
|---|---|---|---|---|
| `ParticleTypes.SCULK_SOUL` | Echolocation click in dark caves (`Sky=0`, `Block<4`) | `2` | `dx:0.08, dy:0.08, dz:0.08`, Speed `0.02` | Echolocation sonic pulse emitted from bat head |
| `ParticleTypes.HAPPY_VILLAGER` | Successful guano crop bonemeal growth | `5` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Green sparkles around fertilized crop |
| `ParticleTypes.MYCELIUM` | Guano accumulation on non-crop soil | `3` | `dx:0.2, dy:0.1, dz:0.2`, Speed `0.01` | Spore particles over soil block |
| `ParticleTypes.CRIT` | Nighttime phototaxis light orbiting (`BatHuntLightGoal`) | `3` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Critical trail particles emitted near light center |

> ☕ *Заметка соло-разработчика*: Если вам нравятся реалистичные 3D-стаи летучих мышей и удобрение посевов гуано, поддержите меня на [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🎵 Звуковые события

- `BAT_TAKEOFF`: Pitch `1.0f`, volume `0.8f`, played upon panic scattering.
- `PHANTOM_FLAP`: Pitch `0.6f`, volume `0.5f`, played during aggressive dive-bomb attacks.
- `BAT_AMBIENT`: Pitch `0.5f`, emitted during light orbiting and hunting.

---

**Related**: [[Эхолокация и паника от шагов|ru_ru-Acoustic-Echolocation-and-Panic]] | [[Гуано и удобрение культур|ru_ru-Guano-Production-and-Crop-Fertilization]]