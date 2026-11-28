# یادداشت ساخت نسخه ۷٫۷٫۲

این بسته برای GitHub Actions و تولید Debug APK بدون Secrets آماده شده است. Workflow با `npm run validate` شروع می‌شود و پس از موفقیت، پروژه Capacitor/Android را آماده و `assembleDebug` را اجرا می‌کند.

خروجی مورد انتظار: `nobitex-v7.7.2-android-debug-apk`.

ساخت APK واقعی باید در GitHub Actions اجرا شود؛ این بسته سورس و Workflow است، نه APK از پیش ساخته‌شده.
