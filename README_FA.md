<p align="center">
  <img src="docs/media/panelium-login.webp" alt="صفحهٔ ورود Panelium با شعار یک پنل برای آزادی همه ی آنها!" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>فارسی</strong> ·
  <a href="https://github.com/AmirLucifer/Panelium/releases">نسخه‌ها</a> ·
  <a href="SECURITY.md">امنیت</a> · <a href="ACCESSIBILITY.md">دسترس‌پذیری</a>
</p>

# پنلیوم

**یک پنل برای آزادی همه ی آنها!**

## مقدمه

این پروژه به‌دست یکی از فرزندان ایران ساخته شده است. **استفاده از این پروژه برای همگان در هر سطحی آزاد است.**

پنلیوم یک پنل جامع برای مدیریت OpenVPN، WireGuard، V2Ray/Xray، L2TP/IPsec و SSTP است. مدیر می‌تواند از یک رابط، حساب‌ها، سهمیه‌ها، اتصال‌های فعال، مسیریابی و سیاست‌های DNS را مدیریت کند. هر کاربر هم می‌تواند کانفیگ‌های خودش و وضعیت مصرف را از صفحهٔ اشتراک ببیند.

## نصب روی Ubuntu 26.04 amd64

فرمان یک‌خطی زیر به نسخهٔ اصلی خودش اشاره می‌کند. برای نصب نسخهٔ جاری، هر دو فایل را از [آخرین ریلیز](https://github.com/AmirLucifer/Panelium/releases/latest) بگیر.

```sh
curl -fL --retry 3 -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/install.sh -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/panelium && chmod +x install.sh panelium && sudo bash install.sh
```

برای نصب آفلاین، `install.sh` و `panelium` را از یک ریلیز دانلود کن و کنار هم روی سرور بگذار. سپس در همان پوشه `chmod +x install.sh panelium && sudo ./install.sh install` را اجرا کن. فایل `SHA256SUMS` برای تطبیق هش فایل‌های دانلودی است.

## سیاست‌های پروژه

- [مجوز MIT](LICENSE) برای کد و مستندات متعلق به پنلیوم
- [اطلاعیه‌های اجزای ثالث](THIRD_PARTY_NOTICES.md)
- [امنیت و گزارش آسیب‌پذیری](SECURITY.md)
- [دسترس‌پذیری و ثبت بازخورد](ACCESSIBILITY.md)
