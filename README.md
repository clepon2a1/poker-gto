# Poker GTO Overlay - Android App

App Android simples para fornecer recomendações GTO de poker em tempo real.

## Requisitos

- Android 7.0+ (API 24)
- 2GB RAM mínimo
- Android Studio

## Como Compilar

1. **Abra o Android Studio**
2. **File → Open → Selecione esta pasta**
3. **Aguarde sincronização Gradle**
4. **Build → Build APK(s)**
5. **Localize o APK em:** `app/build/outputs/apk/debug/app-debug.apk`

## Como Instalar

### Via USB
1. Conecte seu celular via USB
2. Ative "Depuração USB" nas configurações
3. **Run → Run 'app'**
4. Selecione seu celular

### Via Arquivo
1. Copie `app-debug.apk` para seu celular
2. Abra o arquivo
3. Clique em "Instalar"

## Funcionalidades

- ✅ Interface simples e rápida
- ✅ Recomendações GTO para 9 posições
- ✅ Suporte a diferentes profundidades de stack
- ✅ Lógica otimizada

## Troubleshooting

**Erro: "Unable to start the daemon process"**
- Edite `gradle.properties`
- Mude: `org.gradle.jvmargs=-Xmx256m`

**Erro: "Gradle sync failed"**
- **File → Invalidate Caches / Restart → Invalidate and Restart**

## Versão

v1.0.0
