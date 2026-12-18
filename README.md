# BlumAdjust – APK Android

## Metodo A: GitHub (nessuna installazione)
1. Crea un repository su github.com e carica tutto il contenuto di questa cartella
   (nel browser: "Add file" > "Upload files"; la cartella .github deve essere inclusa).
2. Vai nella scheda **Actions** > "Build APK" > **Run workflow**.
3. A fine build (3-5 min) scarica l'artefatto **BlumAdjust-apk**: dentro c'è `app-debug.apk`.
4. Copialo sul telefono e installalo (consenti "installa da origini sconosciute").

## Metodo B: sul PC con Android Studio
    npm install
    npm run build:css
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK in: android/app/build/outputs/apk/debug/app-debug.apk

## Modificare l'app
Il codice è in `www/index.html`. Dopo ogni modifica: `npm run build:css` e `npx cap sync android`.

## Chiave API Gemini
Al primo uso dell'analisi foto l'app chiede la chiave e la salva solo sul dispositivo.
Non va scritta nel file HTML.
