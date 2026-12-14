# El Reto del Polvito — Android

Proyecto Android nativo que muestra el juego HTML original dentro de un WebView.

## Compatibilidad
- Android 6.0 (API 23) o superior.
- Arquitecturas habituales Android (ARM/ARM64/x86), gestionadas por Android/WebView.
- No requiere servidor propio.

## Dependencia de Internet
El HTML original carga Tailwind CSS y la fuente Inter desde servicios externos (CDN de Tailwind y Google Fonts). Por tanto, el juego abre desde el APK, pero para conservar exactamente su presentación necesita conexión a Internet al cargar esos recursos. Las preguntas y la lógica del juego están incluidas localmente en `app/src/main/assets/index.html`.

## Generar el APK con Android Studio
1. Abre Android Studio.
2. Selecciona **Open** y elige esta carpeta.
3. Espera a que Gradle sincronice el proyecto.
4. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. El APK de prueba aparecerá en `app/build/outputs/apk/debug/app-debug.apk`.

## Generarlo en GitHub sin instalar Android Studio
1. Sube el contenido de este proyecto a un repositorio GitHub.
2. Abre la pestaña **Actions** y ejecuta **Build Android APK** (o haz push a `main`).
3. Descarga el artefacto `El-Reto-del-Polvito-APK`; dentro estará `app-debug.apk`.

El APK debug se puede instalar y compartir para pruebas. Para publicar una versión de distribución con firma propia, hay que generar y custodiar una clave de firma release.

## Nota
El proyecto conserva el HTML original sin reescribir sus reglas, preguntas ni mecánicas.
