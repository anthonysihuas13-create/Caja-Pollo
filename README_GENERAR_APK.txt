================================================================
PolloControl — Proyecto Android Offline (Generar archivo .APK)
================================================================

Todo el código compilado de PolloControl ya viene incluido dentro
de la carpeta "www/". La app funciona 100% sin conexión a internet:
los pedidos, gastos, presas y reportes PDF A4 se guardan directo
en el teléfono Android (IndexedDB / localStorage).

----------------------------------------------------------------
OPCIÓN A (LA MÁS FÁCIL — Sin instalar Android Studio)
Compilar el APK gratis usando GitHub Actions:
----------------------------------------------------------------
1. Crea una cuenta gratuita en https://github.com y crea un
   repositorio nuevo (por ejemplo: pollocontrol-apk).
2. Sube TODO el contenido descomprimido de este ZIP al repositorio
   (asegúrate de que también se suba la carpeta oculta ".github").
3. Entra a la pestaña "Actions" del repositorio en GitHub.
4. Espera ~2 minutos a que termine el flujo
   "Compilar APK PolloControl (Offline)".
5. Al final verás el archivo descargable "PolloControl-offline-APK".
   Descárgalo, descomprímelo y copia "app-debug.apk" a tu celular
   Android para instalarlo.

----------------------------------------------------------------
OPCIÓN B (Local en tu PC con Node.js y Android Studio)
----------------------------------------------------------------
1. Abre una terminal en esta carpeta y ejecuta:
     npm install
     npx cap add android
     npx cap sync android
     npx cap open android
2. En Android Studio, ve a:
     Build -> Build Bundle(s) / APK(s) -> Build APK(s)
3. Tu archivo APK aparecerá en:
     android/app/build/outputs/apk/debug/app-debug.apk

----------------------------------------------------------------
OPCIÓN C (Más rápida, SIN APK)
----------------------------------------------------------------
Abre PolloControl desde Chrome en tu Android, toca el menú (⋮)
y elige "Instalar aplicación". Queda instalada como app en tu
pantalla de inicio y funciona sin conexión a internet.
