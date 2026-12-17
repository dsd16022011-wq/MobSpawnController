# Compilar sem instalar Gradle no Windows

Este projeto inclui `.github/workflows/build.yml` para compilar no GitHub Actions usando Java 8 e Gradle 4.10.3.

## Passos
1. Entre em https://github.com e crie uma conta ou faça login.
2. Crie um repositório novo (por exemplo `MobSpawnController`). Pode deixá-lo privado.
3. Extraia este ZIP no computador.
4. Envie **o conteúdo** da pasta `MobSpawnController` para a raiz do repositório. A pasta `.github` também precisa ser enviada; no Windows, habilite a exibição de itens ocultos se necessário.
5. No GitHub, abra a aba **Actions** e selecione **Build Mob Spawn Controller**.
6. Clique em **Run workflow** e confirme.
7. Aguarde o resultado. Se terminar em verde, abra a execução e baixe `MobSpawnController-build` na seção **Artifacts**.
8. Dentro do ZIP baixado, procure `MobSpawnController-1.0.jar` na pasta `build/libs`.

## Se falhar
Abra a execução em Actions e copie o trecho do primeiro erro de compilação (não apenas a última linha `BUILD FAILED`). O workflow também guarda relatórios disponíveis como artefato.

**Importante:** o workflow automatiza a compilação, mas não garante que o código esteja correto. O JAR só deve ser instalado depois de uma execução bem-sucedida e de testes no Minecraft 1.12.2 Forge. Não use um JAR se nenhum artefato compilado tiver sido gerado.
