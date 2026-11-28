# Nobitex Scanner Android Repository · v7.7.2

نسخه اندرویدی سامانه هوشمند نوسان‌گیری نوبیتکس، مبتنی بر Capacitor و آماده ساخت APK آزمایشی با GitHub Actions.

**راهنمای فارسی:** [REPOSITORY-SETUP-FA.md](REPOSITORY-SETUP-FA.md)  
**یادداشت تغییرات:** [CHANGELOG-FA.md](CHANGELOG-FA.md)

## Build Android APK

1. Upload the contents of this repository to the root of a GitHub repository.
2. Keep `.github/workflows/build-android.yml` at exactly this path.
3. Open **Actions** → **Build Nobitex Android APK**.
4. Select **Run workflow** (or let the workflow run after pushing to `main` / `master`).
5. Download the `nobitex-v7.7.2-android-debug-apk` artifact from the successful run.

The workflow builds a **debug APK**. It does not require signing secrets. The APK is created by GitHub Actions; this source repository does not contain a prebuilt APK.

## Local checks

Requires Node.js 22:

```bash
npm run validate
```

To build the Android project locally, install dependencies first:

```bash
npm install
npm run android:prepare
cd android
./gradlew assembleDebug
```

## Security

- Do not commit Nobitex API keys, private keys, passwords, keystores, or signing credentials.
- Use a dedicated Nobitex API key with **READ-only** permission in the app.
- No order placement, trading, or withdrawal automation is included.
- Read [SECURITY.md](SECURITY.md) before publishing changes.
