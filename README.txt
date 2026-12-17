MUSIC PLAYER - Projeto Android inicial

O que já está incluído:
- Interface escura com detalhes roxos.
- Leitura da biblioteca de músicas do celular (com permissão).
- Reprodução e controles básicos.
- Reprodução em segundo plano usando Media3 MediaSessionService.
- Botão para escolher um vídeo da galeria usando o seletor do Android.
- Botão para abrir o equalizador disponível no aparelho.

Observações importantes:
- Este é o código-fonte de um projeto Android, ainda não é um APK compilado.
- A capa/arte do CD, animação giratória, favoritos persistentes, equalizador próprio e reprodução de vídeo dentro do app ainda precisam de acabamento.
- O seletor de vídeo abre a escolha de vídeo; esta primeira versão ainda não implementa uma tela interna de vídeo.
- O Android pode mostrar permissões diferentes conforme a versão do sistema.
- Para compilar, abra a pasta MusicPlayer no MobileStudio/Android Studio e execute Build > Assemble Debug (ou o comando Gradle :app:assembleDebug).
- APK esperado: app/build/outputs/apk/debug/app-debug.apk
