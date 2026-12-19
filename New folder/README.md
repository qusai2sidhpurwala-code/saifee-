# Saifee Hardware Billing – Android app

This is a small Android app that wraps the Saifee Hardware Billing web app
(the same app you've been using at
https://claude.ai/artifact/SobfCrzrru7EgKBj5y76vw) inside a native
Android screen, so it can be built as a real, downloadable `.apk` file.

**Important:** this wrapper does not store any shop data by itself. The
app opens the web page inside it every time, so it still needs:
- an internet connection, and
- a claude.ai sign-in (owner), or the employee ID/password screen
  (employee), exactly as before.

If you later host your own version of the billing app (with its own
login system instead of claude.ai), just change the `APP_URL` constant
in `app/src/main/java/com/saifee/hardwarebilling/MainActivity.kt` to
your new web address and rebuild.

## How to get the APK (no coding needed)

1. Create a free account at https://github.com if you don't have one.
2. Create a new, empty repository (any name, e.g. `saifee-billing-app`).
3. Upload every file and folder from this ZIP into that repository
   (GitHub's web "Add file → Upload files" works for this — select
   everything inside the extracted folder, including the hidden
   `.github` folder).
4. Commit the files. GitHub will automatically start building the app.
5. Click the **Actions** tab at the top of the repository, open the
   latest run, wait for the green checkmark, then open
   **saifee-hardware-billing-debug-apk** under "Artifacts" and
   download it. It downloads as a `.zip` — open it to get `app-debug.apk`.
6. Copy `app-debug.apk` to your phone (via WhatsApp to yourself, email,
   Google Drive, or a USB cable) and tap it to install. Android will
   warn about "unknown sources" the first time — allow it for this
   file only.

This build is a **debug APK**, meant for installing on your own phones.
It is not signed for the Play Store.

## What's inside

- `app/` – the Android project (Kotlin + Jetpack Compose), with a
  full-screen WebView pointed at the billing app's web address.
- `.github/workflows/build-apk.yml` – the GitHub Actions workflow that
  builds the APK automatically whenever files are pushed.
- Camera permission is requested on first launch, so the in-app photo
  search and "Add product photo" buttons can use the phone's camera.
- The back button navigates within the app before exiting it.
- If there's no internet, the app shows a plain message instead of a
  blank screen.

## A real limitation to know about

Some sign-in systems (including Google sign-in) refuse to work inside
an embedded WebView like this one, for security reasons. If signing in
to claude.ai fails inside the app but works fine in Chrome, that is
why. In that case, use "Add to Home Screen" from Chrome instead of this
APK, or ask for the self-hosted version mentioned above, which can use
its own ID/password login that works in a WebView.
