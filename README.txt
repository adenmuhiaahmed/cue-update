Cue Control - Android project (WebView wrapper around the game)

BUILD THE APK ON GITHUB (no Android Studio needed):
 1. Create a new repository on github.com and upload everything in this folder
    (keep the .github folder). Push to the main branch.
 2. Open the repo's Actions tab. "Build Android APK" runs on every push, or click
    "Run workflow" to start it by hand.
 3. When it turns green (about 3-5 minutes), open the run and download the
    "CueControl-debug-apk" artifact at the bottom. Unzip it to get app-debug.apk.
 4. Copy the APK to your phone and open it (allow "install unknown apps" when asked).

The game file is app/src/main/assets/index.html. Replace it, push, and a new APK builds.
The game loads three.js from cdnjs, so the phone needs internet on first launch.
