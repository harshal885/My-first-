GestureType APK (no Android Studio needed)
1. Create a free GitHub account and a new empty repository.
2. Upload ALL files in this folder (keep the .github folder) to the repository.
3. Open the Actions tab, run "Build APK" (it also runs on upload). Takes ~5-8 minutes.
4. Open the finished run, download the "GestureType-apk" artifact, unzip it to get app-debug.apk.
5. Copy to your Android phone, allow "install unknown apps", install, and allow Camera and Microphone.
Alternative with Android Studio: npm install; npx cap add android; add CAMERA, RECORD_AUDIO and MODIFY_AUDIO_SETTINGS permissions to AndroidManifest.xml; npx cap sync; build.
