# 🦇 3D-BOIDs-Schwarmverhalten, Höhenbegrenzung & Flugmathematik

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Quellcode-Hinweis**: Die Dokumentation in diesem Wiki gibt den **aktuellen Stand des Quellcodes im Repository** wieder, einschließlich unfertiger Commits und Entwicklungsfunktionen vor der offiziellen Veröffentlichung auf CurseForge und Modrinth.

| Math Parameter | Symbol | Value / Formula | Description |
|---|---|---|---|
| **Separation Radius** | $r_{\text{sep}}$ | `1.5 blocks` | Minimum distance before repulsion force triggers |
| **Neighbor Radius** | $r_{\text{nbr}}$ | `8.0 blocks` | Bounding sphere for cohesion and alignment |
| **Cohesion Weight** | $W_{\text{coh}}$ | `0.02` | Force pulling towards average flock centroid |
| **Alignment Weight** | $W_{\text{ali}}$ | `0.05` | Force matching average velocity vector of neighbors |
| **Separation Weight** | $W_{\text{sep}}$ | `0.08` | Force pushing away from overlapping bats |
| **Max Acceleration** | $a_{\text{max}}$ | `0.05 blocks/tick²` | Maximum steering delta applied per tick |

---

## 🧮 Mathematische Formulierung des 3D-BOIDs-Algorithmus

The composite steering force applied to each bat per tick is governed by the classic Reynolds BOIDs vector equation:

$$\vec{F}_{\text{steer}} = W_{\text{coh}}\vec{F}_{\text{cohesion}} + W_{\text{ali}}\vec{F}_{\text{alignment}} + W_{\text{sep}}\vec{F}_{\text{separation}}$$

Where each component vector is evaluated against the set of $N$ visible flock neighbors:

$$\vec{F}_{\text{cohesion}} = \frac{1}{N}\sum_{i=1}^N (\vec{P}_i - \vec{P}_{\text{self}})$$
$$\vec{F}_{\text{alignment}} = \frac{1}{N}\sum_{i=1}^N \vec{V}_i - \vec{V}_{\text{self}}$$
$$\vec{F}_{\text{separation}} = \sum_{j=1}^M \frac{\vec{P}_{\text{self}} - \vec{P}_j}{\|\vec{P}_{\text{self}} - \vec{P}_j\|^2}$$

> ☕ *Solo-Entwickler-Notiz*: Wenn dir die realistischen 3D-Fledermausschwärme und die Guano-Düngung deiner Felder gefallen, unterstütze mich gerne auf [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 📈 Höhenbegrenzung über dem Boden

To prevent bats from soaring into upper atmospheric void or despawn ceilings, `BatFlightHelper` samples the terrain height $Y_{\text{surface}}$ directly below the bat and applies a downward restoration force when $Y > Y_{\text{surface}} + 12$:

$$F_y = -0.04 \times \frac{Y - (Y_{\text{surface}} + 12)}{4.0}$$

---

**Next**: [[Phototaxis & Licht-Kreisen|de_de-Phototaxis-and-Light-Orbiting]] | [[Schädlingsjagd & Sturzflug|de_de-Pest-Control-and-Predatory-Combat]]