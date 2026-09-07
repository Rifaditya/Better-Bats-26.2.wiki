# 💻 개발자 환경 설정 및 소스 빌드 가이드

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **저장소 소스 코드 면책 조항**: 본 위키 문서는 **저장소의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능을 포함할 수 있습니다.

| Requirement | Environment Specification |
|---|---|
| **JDK Version** | Java 25 (`Adoptium HotSpot jdk-25.0.3.9-hotspot`) |
| **Gradle Engine** | Gradle 9.3+ (`--no-daemon` mandatory) |
| **Fabric Loom Plugin** | Loom 1.15+ |
| **Build Command** | `./gradlew build --no-daemon` |
| **Test Command** | `./gradlew test --no-daemon` |
| **Output Jar Location** | `build/libs/better-bats-1.1.28+26.2.jar` |

> ☕ *1인 개발자 노트*: 사실적인 3D BOIDs 군집 비행과 농작물을 비옥하게 만드는 구아노 시비 시스템이 마음에 드셨다면, [Ko-fi](https://ko-fi.com/dasikigaijin)에서 개발자를 후원해 주세요!

---

## 🛠️ 개발 환경 요구사항

Building Better Bats from source requires JDK 25 and Loom. Suppress unsupported JVM version warnings by running with `--no-daemon`.

```bash
# Clone repository
git clone https://github.com/Rifaditya/Better-Bats-26.2.git
cd Better-Bats-26.2

# Build universal JAR
./gradlew build --no-daemon
```

---

## 🔨 Gradle 빌드 명령어

- Run tests: `./gradlew test --no-daemon`
- Launch test client: `./gradlew runClient`
- Launch test dedicated server: `./gradlew runServer`

---

**Reference**: [[아키텍처 및 패키지 구조|ko_kr-Architecture-and-Package-Layout]] | [[Mixin 레퍼런스 및 주입점|ko_kr-Mixin-Reference-and-Hooks]]