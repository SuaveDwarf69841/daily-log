# Daily Log: Android build

1. Make a free account at github.com and create a new repository (any name, set it to Private).
2. Upload everything in this folder to it. If dragging the hidden `.github` folder does not work, choose "Add file > Create new file", type `.github/workflows/android.yml` as the name and paste in the contents of that file.
3. Open the repository's "Actions" tab. The build starts by itself and takes about 5 minutes. A green tick means it worked.
4. Open the finished run, scroll to "Artifacts" and download `daily-log-apk`. Unzip it to get `app-debug.apk`.
5. Send the APK to your phone, tap it and allow "install unknown apps" when asked.

If a step fails, open it in the run log and send me the red error text.

To update the app later, replace `www/index.html` (and `www/sw.js`) in the repository and commit. A new APK builds automatically.
Installing a new APK over the old one keeps your data. Export a backup first anyway (Settings > Export backup).
