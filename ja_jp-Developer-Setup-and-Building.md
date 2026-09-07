# 💻 開発環境のセットアップとソースコードビルド

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **リポジトリソースコードに関する免責事項**: 本Wikiドキュメントは**リポジトリの最新ソースコード状態**を反映しており、CurseForgeやModrinthで公開されているリリース版に含まれない開発中機能を含む場合があります。

| Requirement | Environment Specification |
|---|---|
| **JDK Version** | Java 25 (`Adoptium HotSpot jdk-25.0.3.9-hotspot`) |
| **Gradle Engine** | Gradle 9.3+ (`--no-daemon` mandatory) |
| **Fabric Loom Plugin** | Loom 1.15+ |
| **Build Command** | `./gradlew build --no-daemon` |
| **Test Command** | `./gradlew test --no-daemon` |
| **Output Jar Location** | `build/libs/better-bats-1.1.28+26.2.jar` |

> ☕ *個人開発者ノート*: 3D BOIDsによるコウモリのリアルな群飛やグアノによる作物施肥を気に入っていただけたら、ぜひ [Ko-fi](https://ko-fi.com/dasikigaijin) でのご支援をお願いします！

---

## 🛠️ 開発環境の要件と前提条件

Building Better Bats from source requires JDK 25 and Loom. Suppress unsupported JVM version warnings by running with `--no-daemon`.

```bash
# Clone repository
git clone https://github.com/Rifaditya/Better-Bats-26.2.git
cd Better-Bats-26.2

# Build universal JAR
./gradlew build --no-daemon
```

---

## 🔨 Gradle ビルドコマンド

- Run tests: `./gradlew test --no-daemon`
- Launch test client: `./gradlew runClient`
- Launch test dedicated server: `./gradlew runServer`

---

**Reference**: [[アーキテクチャとパッケージ|ja_jp-Architecture-and-Package-Layout]] | [[Mixin リファレンスと注入点|ja_jp-Mixin-Reference-and-Hooks]]