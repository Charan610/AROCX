# AROCX for Android

[Download the signed APK](https://github.com/Charan610/AROCX/releases/latest/download/AROCX.apk) · [Release details and checksum](https://github.com/Charan610/AROCX/releases/latest)

Android 8 or newer. This is a client for a private AROCX server. The APK includes its Android libraries. It does not include access to a hosted assistant, an owner token, an API key or a local AI model.

Install the APK on your phone. Use your server’s HTTPS URL and owner token. If you already installed a debug build, Android may require uninstalling that build first. Save local drafts before uninstalling. Server data remains on your server.

For local use with a trusted computer running AROCX, connect via USB and run `adb reverse tcp:4173 tcp:4173` using Android platform tools. Enter `http://127.0.0.1:4173` in the app. Remove the forwarding and disable USB debugging after use.

Only connect to a server you trust. Do not post access tokens, logs or private conversations in public.
