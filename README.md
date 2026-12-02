# Galope Infinito — Android

Este repositório empacota o jogo HTML original em um aplicativo Android usando uma WebView. O jogo continua sendo executado pelo próprio HTML/JavaScript; não foi reescrito.

## Como gerar o APK pelo GitHub

1. Crie um repositório no GitHub.
2. Envie **todos os arquivos e pastas** deste projeto para a raiz do repositório.
3. Abra a aba **Actions** e aguarde o workflow **Gerar APK Android** terminar.
4. Abra a execução concluída e baixe o artefato **Galope-Infinito-APK**.
5. Dentro do ZIP baixado estará `app-debug.apk`, pronto para instalação em um Android.

Também é possível iniciar a compilação manualmente em **Actions → Gerar APK Android → Run workflow**.

## Observações

- O projeto usa Java 17, Gradle 8.9 e Android Gradle Plugin 8.7.3.
- O APK gerado é de depuração (`debug`), adequado para testes e instalação manual.
- O jogo usa `localStorage` para guardar progresso e recordes.
- A fonte Fredoka é carregada da internet; sem conexão, o navegador poderá usar a fonte alternativa.
- O APK ainda não está assinado para publicação na Google Play.
