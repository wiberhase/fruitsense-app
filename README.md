# <img src="docs/logo.webp" alt="" height="36"> FruitSense · App Android

![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

App Android del medidor de maduración de jitomate **FruitSense**, construida con **Capacitor**. Usa la misma interfaz que la versión web y consulta la API de FruitSense por Wi-Fi en la red local para mostrar las mediciones del ESP32, calibrar el sensor y ver la etapa de maduración de cada jitomate.

> El código de la interfaz web y la API en PHP está en [fruitsense-web](https://github.com/wiberhase/fruitsense-web).

<p align="center">
  <img src="docs/fruitsense-app.webp" alt="Dos pantallas de la app FruitSense: medición en curso y cámara lista para el siguiente jitomate" width="440">
</p>
<p align="center"><sub>Pantalla principal durante una medición (izquierda) y esperando el siguiente jitomate (derecha).</sub></p>

## Cómo funciona

```mermaid
flowchart LR
  W["Interfaz de fruitsense-web"] -->|"copiar-web.js"| WWW["www/"]
  WWW --> CAP["Capacitor"] --> APK["App Android (APK)"]
  GA["GitHub Actions"] -->|"compila en cada push"| APK
  APK <-->|"Wi-Fi local"| API["API FruitSense + ESP32"]
```

## Tecnologías

- Capacitor (Android)
- HTML, CSS y JavaScript
- GitHub Actions para compilar el APK automáticamente

## Estructura

```
www/                      Interfaz de la app (copiada de la versión web)
android/                  Proyecto nativo de Android
copiar-web.js             Copia la interfaz web a www/ para que la app y la página sean iguales
capacitor.config.json     Configuración de Capacitor
.github/workflows/        Workflow que compila el APK en cada push a main
```

## Cómo compilarla

```bash
npm install
node copiar-web.js        # actualiza www/ con la interfaz web
npx cap sync android
npx cap open android      # abre el proyecto en Android Studio
```

También puedes descargar el APK generado por GitHub Actions en la pestaña **Actions** del repositorio.

## Autor

**José Francisco Torres Blanquel** · Estudiante de Ingeniería en TI (UPVT) · [Portafolio](https://wiberhase.github.io) · [LinkedIn](https://www.linkedin.com/in/josefranciscotorresblanquel/)
