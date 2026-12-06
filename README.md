# Sweet Focus

Sweet Focus é um aplicativo Android para organizar sessões de estudo e acompanhar o tempo de foco. O app foi desenvolvido com Kotlin e Jetpack Compose e usa Room para armazenar as sessões no dispositivo.

## Recursos

- Timer com ciclos de foco e pausa configuráveis.
- Cronômetro para sessões sem duração predefinida.
- Histórico de sessões, estatísticas e acompanhamento do progresso semanal.
- Lembretes diários e sons ambientes durante as sessões.

## Como rodar

Abra o projeto no Android Studio com JDK 21 e Android SDK 36. Sincronize o Gradle e execute o módulo `app` em um emulador ou dispositivo com Android 8.0 (API 26) ou superior.

Para gerar o APK de debug pelo terminal no Windows, execute na raiz do projeto.

```powershell
.\gradlew.bat assembleDebug
```

No Linux ou macOS, use `./gradlew assembleDebug`.
