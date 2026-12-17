# Mob Spawn Controller 1.0

Mod para Minecraft Java 1.12.2 / Forge 14.23.5.2860. Projeto Gradle/ForgeGradle 2.3, Java 8.

## Recursos implementados

- Tecla F8 configurável nas opções de controles.
- Lista automática de `EntityEntry` do Forge, filtrando o namespace `minecraft` e o próprio mod.
- IDs completos (`modid:entity_name`) e identificação do namespace de origem.
- Pesquisa, tela de entidade, ativação/desativação, raridade 1–100 e seleção individual de biomas registrados.
- Inclui biomas registrados por outros mods.
- Persistência por mundo com `WorldSavedData` e sincronização cliente/servidor por SimpleImpl.
- Integração com listas de spawn naturais de biomas e filtro em `LivingSpawnEvent.CheckSpawn`.
- Não usa comandos summon, timers ou geração artificial por tick.
- Mantém entidades vanilla fora da lista e deixa entidades não configuradas sob controle do mod de origem.

## Limitações técnicas honestas

1. O Forge 1.12.2 não oferece um mecanismo universal que transforme qualquer entidade registrada em uma criatura spawnável. O sistema de spawn padrão instancia `EntityLiving` usando o construtor `Entity(World)`. Entidades que não são `EntityLiving`, são abstratas ou não têm esse construtor são omitidas ou recusadas com aviso no log. Algumas entidades podem exigir inicialização especial do mod original e não serão compatíveis sem integração específica.
2. A categoria é inferida pela hierarquia Java: `IMob` → MONSTER, `EntityWaterMob` → WATER_CREATURE, `EntityAmbientCreature` → AMBIENT, demais `EntityLiving` → CREATURE. Mods com classificação própria podem precisar de ajuste.
3. O peso da entrada controla a chance relativa dentro da categoria e do bioma; não é uma probabilidade absoluta. A fórmula usada é `max(1, round(rarity² / 25))`. Os limites globais e verificações naturais do Minecraft continuam em vigor.
4. A lista de spawn dos objetos `Biome` é compartilhada pelo registro do servidor, não é uma estrutura independente por mundo. As preferências são persistidas por mundo e o filtro de spawn consulta o mundo atual, mas servidores com múltiplos mundos simultâneos e configurações divergentes podem exigir uma camada adicional de coordenação das listas compartilhadas.
5. Chefes, entidades voadoras especiais, criaturas de eventos, entidades que dependem de estruturas/altitude/horário ou que executam inicialização exclusiva não podem ser garantidas como compatíveis genericamente.
6. Para multiplayer, o mod deve estar instalado no servidor e no cliente. O servidor é autoritativo para as configurações.

## Compilação

**Requisitos:** JDK 8 (não JDK 17/21), acesso à internet para baixar ForgeGradle/Forge e Gradle Wrapper.

1. Instale JDK 8 e configure `JAVA_HOME` para ele.
2. Abra um terminal nesta pasta.
3. Instale Gradle 4.10.3 e, nesta pasta, execute `gradle wrapper --gradle-version 4.10.3` para gerar `gradlew`/`gradlew.bat`. Alternativamente, importe o projeto em uma IDE com suporte ao ForgeGradle 2.3.
4. No Windows execute `gradlew.bat setupDecompWorkspace` e depois `gradlew.bat build`. No Linux/macOS execute `./gradlew setupDecompWorkspace` e depois `./gradlew build`.
5. O JAR deverá ser criado em `build/libs/MobSpawnController-1.0.jar`.

Versão alvo: Forge `1.12.2-14.23.5.2860`, mappings `stable_39`.
