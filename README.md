# GhoolGate

<p align="center">
  <img src="assets/icon.jpg" alt="GhoolGate icon" width="140"/>
  <b>HosseinghoolVPN — کلاینت VPN سریع، امن و بدون حساب کاربری برای اندروید</b><br/>
  <sub>Fast, secure, account-less VPN client for Android</sub>
</p>

---

## 🇮🇷 فارسی

### معرفی
**GhoolGate** کلاینت VPN اختصاصی اندروید برای سرویس **HosseinghoolVPN** است. برنامه کامل روی گوشی شما کار می‌کند، به هیچ حسابی در سرور وابسته نیست و همه داده‌های مسیریابی و امنیتی را همراه خود دارد. نسخه فعلی: **3.9.30**.

### دانلود
دانلود مستقیم: [GhoolGate_3.9.30_arm64-v8a.apk](https://github.com/GhoolGate/GhoolGate/releases/latest)

- فایل: `GhoolGate_3.9.30_arm64-v8a.apk`
- حجم: ۳۲٬۵۰۰٬۶۲۰ بایت
- SHA-256: `503d1e429934ece129cd347a09ff9cc61e63bd594478a21cbe2763ccfbfa3fb7`
- بسته: `com.hosseinghool.hoolgate`
- سازگار با: اندروید ۸ به بالا (arm64-v8a)

### امکانات
- **پروتکل‌ها:** Xray (VLESS، VMess، Trojan، Shadowsocks)، WireGuard، IKEv2/IPsec
- **REALITY و TLS:** پشتیبانی از REALITY با اثر انگشت TLS و اعتبارسنجی پروفایل
- **انتخاب هوشمند سرور:** تست واقعی پینگ و انتخاب سریع‌ترین سرور
- **اتصال سریع و بازگشت خودکار:** تشخیص قطعی شبکه، تلاش مجدد با فاصله گذاری و وصل مجدد خودکار
- **محافظت از نشتی:** محافظت IPv6، DNS امن، انتخاب برنامه‌ها (per-app VPN) و بررسی نشتی
- **مسیریابی هوشمند:** مسیر ایران/خارج با قواعد geo
- **پشتیبان رمزگذاری‌شده:** فایل پشتیبان یک‌تکه رمزنگاری‌شده
- **رابط فارسی:** تم تاریک، پیش‌تنظیم‌های آماده، مدیریت سرورها، گزارش تشخیص و لاگ هسته
- **مستقل و کامل:** فایل‌های `geoip.dat` و `geosite.dat` داخل برنامه‌اند و در نصب تازه هم خودکار ساخته می‌شوند

### رفع خطای نصب تازه
در نسخه **3.9.30** مشکل نصب از اول (`geoip:private`) حل شد. برنامه فایل‌های geo را از داخل APK بیرون می‌کشد و اگر در دسترس نباشند، مسیریابی را بدون آن‌ها می‌سازد تا اتصال برقرار شود.

### پشتیبانی
- تلگرام: [@purestrrength](https://t.me/purestrrength)
- کانال: [@hosseinghool](https://t.me/hosseinghool)

---

## 🇬🇧 English

### About
**GhoolGate** is the dedicated Android VPN client for **HosseinghoolVPN**. It runs fully on your device, needs no server-side account, and ships with everything it needs. Current version: **3.9.30**.

### Download
Direct download: [GhoolGate_3.9.30_arm64-v8a.apk](https://github.com/GhoolGate/GhoolGate/releases/latest)

- File: `GhoolGate_3.9.30_arm64-v8a.apk`
- Size: 32,500,620 bytes
- SHA-256: `503d1e429934ece129cd347a09ff9cc61e63bd594478a21cbe2763ccfbfa3fb7`
- Package: `com.hosseinghool.hoolgate`
- Supports: Android 8+ (arm64-v8a)

### Features
- **Protocols:** Xray (VLESS, VMess, Trojan, Shadowsocks), WireGuard, IKEv2/IPsec
- **REALITY & TLS:** REALITY support, TLS fingerprint and profile validation
- **Smart server picking:** real latency probes and fastest-server selection
- **Fast connect & auto-reconnect:** network drop detection, retry with backoff and automatic recovery
- **Leak protection:** IPv6 guard, secure DNS, per-app VPN and a built-in leak check
- **Smart routing:** local/remote routing with geo rules
- **Encrypted backup:** single-file encrypted backup and restore
- **Persian UI:** dark theme, ready-made presets, server management, diagnostics report and core log
- **Self-contained:** `geoip.dat` and `geosite.dat` are bundled in the APK and extracted on a fresh install

### Fresh-install fix
Version **3.9.30** fixes the fresh-install `geoip:private` error. The app extracts bundled geo data on first run, and builds a valid config without geo rules if the data is unavailable.

### Support
- Telegram: [@purestrrength](https://t.me/purestrrength)
- Channel: [@hosseinghool](https://t.me/hosseinghool)

---

## License
This project is based on open-source VPN client code under GPL-3.0. See [LICENSE](LICENSE).
