# Sanjeevni Waters — APK downloads

This repo **only hosts the Android APK** via GitHub Releases. App source is [sanjeevni-mobile](https://github.com/mpunch1/sanjeevni-mobile). Backend is [sanjeevni-web](https://github.com/mpunch1/sanjeevni-web).

**Install link (keep this URL forever):**  
https://github.com/mpunch1/sanjeevni-downloads/releases/latest/download/app-release.apk

Older releases used the asset name `sanjeevni-waters.apk`. New uploads should use **`app-release.apk`** (upload both names if you want old links to keep working).

## New laptop / Cursor

- GitHub: personal account **mpunch1**. Cursor is work email — **do not connect GitHub to Cursor**. Use `gh` CLI.
- Full project setup: clone `sanjeevni-web` and read its README.

## Publish a new APK

On a machine that has Flutter, Android SDK, and the **release keystore**:

```bash
cd ~/Workspace/Learnings/sanjeevni-mobile
# android/key.properties + the .jks must exist (gitignored — copy from old laptop)
flutter build apk --release
cp build/app/outputs/flutter-apk/app-release.apk /tmp/app-release.apk
gh release upload latest /tmp/app-release.apk --repo mpunch1/sanjeevni-downloads --clobber
# keep the historical name too:
cp /tmp/app-release.apk /tmp/sanjeevni-waters.apk
gh release upload latest /tmp/sanjeevni-waters.apk --repo mpunch1/sanjeevni-downloads --clobber
```

Without `key.properties`, Gradle signs with the debug key and phones already on a production APK **cannot install the update**.
