# 3x-ui SG

[![SG v3.11.0-sg1](https://img.shields.io/badge/SG-v3.11.0--sg1-168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

[简体中文](./README.md) · [English](./PINNED-MIRROR.md) · [Español](./README.es_ES.md) · [Русский](./README.ru_RU.md) · [العربية](./README.ar_EG.md) · [فارسی](./README.fa_IR.md)

**3x-ui SG** یک پنل وب برای مدیریت سرورهای Xray، کاربران، مسیریابی و اشتراک‌هاست. نسخهٔ پایدار [v3.11.0-sg1](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) بر پایهٔ [3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0) ساخته شده است. در نسخهٔ SG تبلیغات صفحهٔ ورود و وضعیت سیستم حذف شده‌اند و تنظیمات پیشرفته از منوی کناری در دسترس است.

[دانلود](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) · [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) · [کد منبع](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [راهنمای ارتقا و بازگشت به نسخهٔ قبلی به زبان چینی](./RELEASE-SG311.md)

> [!IMPORTANT]
> این پروژه فقط برای استفاده شخصی و ارتباطات است، لطفاً از آن برای اهداف غیرقانونی استفاده نکنید، لطفاً از آن در محیط تولید استفاده نکنید.

## نصب روی سرور لینوکسی جدید

دستور زیر را با دسترسی `root` اجرا کنید. بین SQLite و PostgreSQL یکی را انتخاب کنید و نشانی کامل پنل و اطلاعات ورود را نگه دارید.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

## ارتقای پنل SG در لینوکس

اگر آخرین بستهٔ آزمایشی را نصب کرده‌اید و با بستهٔ نسخهٔ پایدار یکسان است، نیازی به نصب مجدد ندارید. برای ارتقای نسخه‌های قدیمی‌تر که با systemd یا OpenRC اجرا می‌شوند، ابتدا از پایگاه داده، گواهی‌های خارج از پوشهٔ نصب و تنظیمات سفارشی نسخهٔ پشتیبان تهیه کنید. برای PostgreSQL به `pg_dump` و `pg_restore` نیاز دارید. دستور زیر را با دسترسی `root` اجرا کنید و تا پایان کار ترمینال را باز نگه دارید.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

هستهٔ فعلی Xray هنگام ارتقا حفظ می‌شود. مسیر نسخهٔ پشتیبان را یادداشت کنید. برای بازگشت به نسخهٔ قبلی، برنامه و پایگاه داده را با هم از همان نسخهٔ پشتیبان بازیابی کنید.

## تشکر ویژه از

- [alireza0](https://github.com/alireza0/)

## قدردانی

- [Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules) (مجوز: **GPL-3.0**): _قوانین مسیریابی بهبود یافته v2ray/xray و v2ray/xray-clients با دامنه‌های ایرانی داخلی و تمرکز بر امنیت و مسدود کردن تبلیغات._
- [Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat) (مجوز: **GPL-3.0**): _این مخزن شامل قوانین مسیریابی V2Ray به‌روزرسانی شده خودکار بر اساس داده‌های دامنه‌ها و آدرس‌های مسدود شده در روسیه است._

## ابزارهای جامعه

ابزارها و یکپارچه‌سازی‌هایی که توسط جامعه پیرامون 3x-ui ساخته شده‌اند.

- [terraform-provider-3x-ui](https://github.com/batonogov/terraform-provider-threexui) (مجوز: **MIT**): _مدیریت اینباندها، کلاینت‌ها، تنظیمات پنل و پیکربندی Xray به‌صورت کد با Terraform / OpenTofu._

## پشتیبانی از پروژهٔ اصلی MHSanaei/3x-ui

**اگر این پروژه برای شما مفید است، می‌توانید به آن یک**:star2: بدهید

<a href="https://www.buymeacoffee.com/MHSanaei" target="_blank">
<img src="./media/default-yellow.png" alt="Buy Me A Coffee" style="height: 70px !important;width: 277px !important;" >
</a>

<br>
<a href="https://nowpayments.io/donation/hsanaei" target="_blank" rel="noreferrer noopener">
   <img src="./media/donation-button-black.svg" alt="Crypto donation button by NOWPayments">
</a>

## ستاره‌های پروژهٔ اصلی در گذر زمان

[![Stargazers over time](https://starchart.cc/MHSanaei/3x-ui.svg?variant=adaptive)](https://starchart.cc/MHSanaei/3x-ui)
