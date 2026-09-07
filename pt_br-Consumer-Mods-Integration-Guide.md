# 🔌 Guia de integração para mods de terceiros

🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

> 📌 **Aviso sobre o Código-Fonte do Repositório**: A documentação desta Wiki reflete o **estado atual do código-fonte no repositório**, podendo incluir commits recentes ou recursos em desenvolvimento não lançados no CurseForge ou Modrinth.

## 📦 Configuração de dependências Gradle

Add DasikLibrary and Better Bats to your `build.gradle`:
```groovy
repositories {
    maven { url = 'https://api.modrinth.com/maven' }
}

dependencies {
    modImplementation 'maven.modrinth:dasik-library:1.8.9'
    modImplementation 'maven.modrinth:vo-better-bats:1.1.28+26.2'
}
```

> ☕ *Nota do desenvolvedor*: Se você gosta dos morcegos em revoadas 3D realistas e fertilizando plantações com guano, apoie meu trabalho solo no [Ko-fi](https://ko-fi.com/dasikigaijin)!

---

## 🧬 Leitura da genética

Query individual bat genetics using `DasikAnimalGeneticsAPI`:
```java
import net.dasik.api.genetics.DasikAnimalGeneticsAPI;
import net.minecraft.world.entity.ambient.Bat;

public class MyBatAddon {
    public static void inspectBat(Bat bat) {
        float wingspan = DasikAnimalGeneticsAPI.getTrait(bat, "scale", 1.0f);
        float speedBonus = DasikAnimalGeneticsAPI.getTrait(bat, "movement_speed", 0.0f);
        float attackDamage = DasikAnimalGeneticsAPI.getTrait(bat, "attack_damage", 1.0f);
    }
}
```

---

**Next**: [[Genética e características|pt_br-Animal-Genetics-and-Trait-Inheritance]] | [[Arquitetura e pacotes|pt_br-Architecture-and-Package-Layout]]