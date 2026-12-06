# Guide de compilation Android APK — OUMAR AI

Ce projet est configuré avec **Capacitor** et prêt pour **Android Studio**.
- **Nom de l'application** : `OUMAR AI`
- **Identifiant Android (`applicationId`)** : `com.oumarai.app`
- **Couleurs officielles** : Bleu foncé (`#0A1931`), Blanc (`#FFFFFF`), Or (`#C99A3B`)
- **Plugins intégrés** : `@capacitor/splash-screen`, `@capacitor/status-bar`, `@capacitor-community/admob`

---

## 1. Télécharger le projet complet en ZIP
Deux options pour obtenir l'archive complète (`oumar-ai-android-project.zip`) :
1. **Directement dans OUMAR AI** : cliquez sur **Télécharger le projet Android (.zip)** dans la barre latérale ou dans *Mémoire & Confidentialité*.
2. **Via l'éditeur Google AI Studio** : utilisez le menu **Download / Export** en `.zip`.
3. Décompressez l'archive dans un dossier local sur votre ordinateur (ex. `C:\Projets\oumar-ai` ou `~/Projets/oumar-ai`).

---

## 2. Préparer les dépendances et le serveur backend
L'application Android communique avec le serveur Express (`server.ts`) afin de protéger votre clé API Gemini côté serveur.

1. Déployez votre serveur Express (`server.ts`) en ligne (Cloud Run, VPS, Render, etc.) avec votre variable `GEMINI_API_KEY`.
2. À la racine du projet local, créez un fichier `.env.production` (ou `.env`) à partir de `.env.example` et renseignez l'URL HTTPS de votre serveur déployé :
   ```env
   VITE_API_BASE_URL="https://votre-serveur-oumar-ai.run.app"
   ```
   *(Optionnel, pour activer Google AdMob dans l'APK)* :
   ```env
   VITE_ADMOB_ENABLED="true"
   VITE_ADMOB_APP_ID="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"
   VITE_ADMOB_BANNER_ID="ca-app-pub-xxxxxxxxxxxxxxxx/zzzzzzzzzz"
   VITE_ADMOB_INTERSTITIAL_ID="ca-app-pub-xxxxxxxxxxxxxxxx/wwwwwwwwww"
   ```
   Remplacez également `admob_app_id` dans `android/app/src/main/res/values/strings.xml` par votre ID AdMob de production avant publication sur Google Play.

3. Installez les dépendances Node.js (Node 22+) et synchronisez le dossier Android :
   ```bash
   npm install
   npm run android:sync
   ```

---

## 3. Compiler l'APK dans Android Studio
1. Ouvrez le projet Android :
   ```bash
   npx cap open android
   ```
2. Attendez la fin de la synchronisation **Gradle** dans Android Studio (JDK 21 / JetBrains Runtime intégré dans Android Studio Ladybug+ et Android SDK 36 installés).
3. Pour tester sur votre téléphone Android connecté en USB (débogage USB activé) : cliquez sur **Run ▶**.
4. Pour générer un fichier **`.apk`** installable :
   - Menu **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**.
   - L'APK généré se trouve dans :
     `android/app/build/outputs/apk/debug/app-debug.apk`
5. Pour publier sur le Google Play Store (APK/AAB signé) :
   - Menu **Build** → **Generate Signed Bundle / APK...**.
