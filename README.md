# Sweet Focus

Sweet Focus é um aplicativo Android para organizar sessões de estudo e acompanhar seu ritmo ao longo da semana. Você pode alternar blocos de foco e pausa com um timer ou usar o cronômetro para registrar uma sessão aberta. O histórico fica salvo no dispositivo e pode ser consultado no modo convidado.

## Recursos

- **Timer de foco** — escolha a duração dos blocos de foco e das pausas, defina o número de ciclos ou comece com uma configuração rápida.
- **Cronômetro** — registre quanto tempo você estudou e encerre a sessão quando quiser.
- **Histórico e progresso** — consulte sessões anteriores, veja o tempo de foco por matéria e acompanhe seu progresso semanal e sua sequência de dias de estudo.
- **Lembretes e sons** — programe um lembrete diário e ajuste os sons das sessões.

O app está disponível em português (Brasil), inglês (EUA) e espanhol (Espanha).

## Como rodar

Você precisa do Android Studio, do JDK 21 e do Android SDK 36. O app roda em dispositivos e emuladores com Android 8.0 (API 26) ou superior.

1. Abra a raiz do repositório no Android Studio.
2. Selecione o JDK 21 como JDK do Gradle e sincronize o projeto.
3. Escolha um emulador ou dispositivo e execute o módulo `app`.

Para gerar o APK de debug no Windows, rode o comando abaixo na raiz do projeto.

```powershell
.\gradlew.bat assembleDebug
```

O APK é gerado em `app/build/outputs/apk/debug/app-debug.apk`. No Linux e no macOS, use `./gradlew` no lugar de `.\gradlew.bat` nos comandos deste README.

## Estrutura do código

O módulo `app` usa Kotlin, Jetpack Compose com Material 3 e Room. Os pacotes abaixo ficam sob [`app/src/main/java/com/xiloapps/sweetfocus/`](app/src/main/java/com/xiloapps/sweetfocus/).

- `ui/screens/` reúne as telas e os componentes específicos de cada uma.
- `ui/components/` reúne componentes compartilhados entre telas.
- `domain/` contém os modelos e as regras de cálculo de estatísticas e progresso.
- `data/` contém os repositórios e a persistência local das sessões e preferências.

As [diretrizes do projeto](docs/agent-guidelines.md) descrevem o fluxo de trabalho com os designs no Pencil e as convenções de interface e localização.

## Testes

Os [testes unitários](app/src/test/) cobrem regras como a contagem de dias consecutivos e o cálculo do progresso semanal. Os [testes instrumentados](app/src/androidTest/) verificam interações nas telas e fluxos de navegação e precisam de um emulador ou dispositivo conectado.

```powershell
.\gradlew.bat testDebugUnitTest
.\gradlew.bat connectedDebugAndroidTest
```
