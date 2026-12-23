# تغییرات / Changelog

## 3.9.30
**فارسی**
- `geoip.dat` و `geosite.dat` داخل APK قرار گرفتند و در اجرای اول استخراج و بررسی می‌شوند.
- رفع خطای نصب تازه: `illegal ip rule: geoip:private`.
- حذف خودکار قواعد geo وقتی داده geo در دسترس نیست.
- پیام‌های خطای فارسی واضح‌تر برای خطاهای رایج.
- محافظت در برابر تپ‌های پیاپی دکمه اتصال.
- تست جدید برای بررسی asset و fallback قواعد geo.

**English**
- Bundled `geoip.dat` and `geosite.dat`; extracted and validated on first run.
- Fixed the fresh-install error `illegal ip rule: geoip:private`.
- Automatically drops geo routing rules when geo data is missing.
- Clearer Persian messages for common failures.
- Repeated-tap protection on the connect button.
- New unit tests for asset validation and geo rule fallback.

## 3.9.29 و قبل‌تر
- پیش‌تنظیم‌های pure، وضعیت REALITY، دکمه بازگشت و بهبود رابط فارسی.
- انتخاب پروتکل با بررسی سازگاری در لحظه.
- پشتیبانی از Xray، WireGuard و IKEv2/IPsec؛ حذف OpenVPN.
- محافظت IPv6 و DNS، per-app VPN، تست نشتی، پشتیبان رمزگذاری‌شده.
