# 🔊 Referencia de efectos de sonido y partículas

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes o características en desarrollo no disponibles aún en CurseForge o Modrinth.

## 🎨 Matriz de emisión de partículas

| Particle Type | Trigger Condition | Quantity | Spread / Velocity | Description |
|---|---|---|---|---|
| `ParticleTypes.SCULK_SOUL` | Echolocation click in dark caves (`Sky=0`, `Block<4`) | `2` | `dx:0.08, dy:0.08, dz:0.08`, Speed `0.02` | Echolocation sonic pulse emitted from bat head |
| `ParticleTypes.HAPPY_VILLAGER` | Successful guano crop bonemeal growth | `5` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Green sparkles around fertilized crop |
| `ParticleTypes.MYCELIUM` | Guano accumulation on non-crop soil | `3` | `dx:0.2, dy:0.1, dz:0.2`, Speed `0.01` | Spore particles over soil block |
| `ParticleTypes.CRIT` | Nighttime phototaxis light orbiting (`BatHuntLightGoal`) | `3` | `dx:0.2, dy:0.2, dz:0.2`, Speed `0.05` | Critical trail particles emitted near light center |

> ☕ *Nota del desarrollador*: Si disfrutas de los murciélagos en bandadas 3D realistas y fertilizando cultivos con guano, ¡apoya mi trabajo en [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🎵 Eventos de sonido

- `BAT_TAKEOFF`: Pitch `1.0f`, volume `0.8f`, played upon panic scattering.
- `PHANTOM_FLAP`: Pitch `0.6f`, volume `0.5f`, played during aggressive dive-bomb attacks.
- `BAT_AMBIENT`: Pitch `0.5f`, emitted during light orbiting and hunting.

---

**Related**: [[Ecolocalización y pánico|es_es-Acoustic-Echolocation-and-Panic]] | [[Producción de guano y abono|es_es-Guano-Production-and-Crop-Fertilization]]