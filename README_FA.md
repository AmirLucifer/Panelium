<p align="center">
  <img src="docs/media/panelium-login-header.svg" alt="صفحهٔ ورود Panelium با شعار یک پنل برای آزادی همه ی آنها!" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AmirLucifer/Panelium/releases/latest"><img src="https://img.shields.io/github/v/release/AmirLucifer/Panelium?label=release&amp;color=2276d2" alt="آخرین نسخهٔ پنلیوم"></a>
  <img src="https://img.shields.io/badge/backend-Rust-9b4e29?logo=rust" alt="بک‌اند Rust">
  <img src="https://img.shields.io/badge/platform-Ubuntu%2026.04%20amd64-12365e?logo=ubuntu" alt="Ubuntu 26.04 amd64">
  <a href="#نصب-آفلاین"><img src="https://img.shields.io/badge/install-offline-137b72" alt="نصب آفلاین"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-526580" alt="مجوز MIT"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>فارسی</strong> ·
  <a href="#نصب-روی-ubuntu-2604-amd64">نصب</a> ·
  <a href="https://github.com/AmirLucifer/Panelium/releases">نسخه‌ها</a> ·
  <a href="SECURITY.md">امنیت</a> · <a href="ACCESSIBILITY.md">دسترس‌پذیری</a>
</p>

# پنلیوم

## مقدمه

این پروژه به‌دست یکی از فرزندان ایران ساخته شده است. **استفاده از این پروژه برای همگان در هر سطحی آزاد است.**

پنلیوم یک پنل جامع برای مدیریت OpenVPN، WireGuard، V2Ray/Xray، L2TP/IPsec و SSTP است. مدیر می‌تواند از یک رابط، حساب‌ها، سهمیه‌ها، اتصال‌های فعال، مسیریابی و سیاست‌های DNS را مدیریت کند. هر کاربر هم می‌تواند کانفیگ‌های خودش و وضعیت مصرف را از صفحهٔ اشتراک ببیند.

## نصب روی Ubuntu 26.04 amd64

فرمان یک‌خطی زیر به نسخهٔ اصلی خودش اشاره می‌کند. برای نصب نسخهٔ جاری، هر دو فایل را از [آخرین ریلیز](https://github.com/AmirLucifer/Panelium/releases/latest) بگیر.

```sh
curl -fL --retry 3 -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/install.sh -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/panelium && chmod +x install.sh panelium && sudo bash install.sh
```

### نصب آفلاین

1. فایل‌های `install.sh` و `panelium` را از یک ریلیز روی دستگاهی با اینترنت دانلود کنید.
2. هر دو فایل را در یک پوشه روی سرور Ubuntu قرار دهید. فایل اجرایی بستهٔ لازم برای نصب را در خود دارد.
3. از همان پوشه فرمان `chmod +x install.sh panelium && sudo ./install.sh install` را اجرا کنید.

هر ریلیز فایل `SHA256SUMS` را برای بررسی صحت هر دو دانلود ارائه می‌کند. تغییرات هر نسخه را در [یادداشت‌های انتشار](https://github.com/AmirLucifer/Panelium/releases) ببینید.

## سیاست‌های پروژه

- [مجوز MIT](LICENSE) برای کد و مستندات متعلق به پنلیوم
- [اطلاعیه‌های اجزای ثالث](THIRD_PARTY_NOTICES.md)
- [امنیت و گزارش آسیب‌پذیری](SECURITY.md)
- [دسترس‌پذیری و ثبت بازخورد](ACCESSIBILITY.md)
