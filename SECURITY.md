# امنیت / Security

## اصول / Principles

**فارسی**
- برنامه هیچ حسابی روی سرور ندارد و داده‌های شما محلی روی گوشی می‌ماند.
- کانفیگ‌ها و کلیدها به‌صورت محلی ذخیره می‌شوند و در ترافیک شبکه جایی ارسال نمی‌شوند.
- پشتیبان‌گیری با رمزگذاری انجام می‌شود.
- محافظت IPv6 و DNS، انتخاب برنامه‌ها و بررسی نشتی در برنامه هست.

**English**
- No server-side account. All data stays local on your device.
- Configs and keys are stored locally.
- Backups are encrypted.
- IPv6/DNS guards, per-app VPN and a leak check are built in.

## گزارش آسیب‌پذیری / Reporting a vulnerability
لطفاً مشکل را خصوصی به [@purestrrength](https://t.me/purestrrength) گزارش دهید. جزئیات عمومی نکنید تا اصلاح شود.

Please report privately to [@purestrrength](https://t.me/purestrrength). Do not post details publicly until a fix is released.

## تأیید فایل / Verify the APK
```
sha256sum GhoolGate_3.9.30_arm64-v8a.apk
# 503d1e429934ece129cd347a09ff9cc61e63bd594478a21cbe2763ccfbfa3fb7
```
Signing certificate SHA-256: `d156651c497739ff97175e47090b1f20e042804aba2532f8acc239c8ba2d8301`
