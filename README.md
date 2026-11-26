# JARVIS — etapa 1 (projeto base)

## Como gerar o APK
1. Instale o Android Studio (versão atual) e abra a pasta `jarvis`.
2. Aceite o download do Gradle 8.9 e do SDK 35 quando ele pedir. Espere o Sync.
3. Conecte o Redmi 13C por USB (Depuração USB ligada em Opções do desenvolvedor) e clique em Run,
   ou use Build > Build APK(s) e copie `app/build/outputs/apk/debug/app-debug.apk` para o celular.
4. Ao instalar o APK, permita "instalar apps desconhecidos".

## O que funciona nesta etapa
- Interface holográfica com 5 estados, relógio, data, bateria e conexão.
- Botão de microfone: escuta (es-UY) só quando você toca; responde por voz (TTS, tom grave).
- Comandos locais: bateria e hora. Outras frases: aviso de que o cérebro não está configurado.

## Ainda não existe (próximas etapas)
AIEngine real (chave de API no Keystore), MemoryEngine, DeviceController (apps, lanterna, volume, alarmes),
WhatsApp, "Hola, Jarvis" por serviço em primeiro plano, histórico e configurações.
