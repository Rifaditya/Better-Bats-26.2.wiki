# 💻 Pengaturan Lingkungan Pengembang & Build dari Sumber

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Pernyataan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber terkini di repositori**, yang mungkin memuat komit atau fitur pengembangan yang belum dirilis di CurseForge atau Modrinth.

| Requirement | Environment Specification |
|---|---|
| **JDK Version** | Java 25 (`Adoptium HotSpot jdk-25.0.3.9-hotspot`) |
| **Gradle Engine** | Gradle 9.3+ (`--no-daemon` mandatory) |
| **Fabric Loom Plugin** | Loom 1.15+ |
| **Build Command** | `./gradlew build --no-daemon` |
| **Test Command** | `./gradlew test --no-daemon` |
| **Output Jar Location** | `build/libs/better-bats-1.1.28+26.2.jar` |

> ☕ *Catatan Pengembang Solo*: Jika Anda menyukai kawanan kelelawar 3D BOIDs yang realistis dan pemupukan tanaman otomatis dengan guano, dukung karya saya di [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🛠️ Prasyarat Lingkungan Build

Building Better Bats from source requires JDK 25 and Loom. Suppress unsupported JVM version warnings by running with `--no-daemon`.

```bash
# Clone repository
git clone https://github.com/Rifaditya/Better-Bats-26.2.git
cd Better-Bats-26.2

# Build universal JAR
./gradlew build --no-daemon
```

---

## 🔨 Perintah Build Gradle

- Run tests: `./gradlew test --no-daemon`
- Launch test client: `./gradlew runClient`
- Launch test dedicated server: `./gradlew runServer`

---

**Reference**: [[Arsitektur & Struktur Paket|id_id-Architecture-and-Package-Layout]] | [[Referensi Mixin & Injeksi|id_id-Mixin-Reference-and-Hooks]]