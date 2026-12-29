# 3x-ui SG

[![SG v3.11.0-sg1](https://img.shields.io/badge/SG-v3.11.0--sg1-168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

[简体中文](./README.md) · [English](./PINNED-MIRROR.md) · [Español](./README.es_ES.md) · [Русский](./README.ru_RU.md) · [العربية](./README.ar_EG.md) · [فارسی](./README.fa_IR.md)

**3x-ui SG** لوحة ويب لإدارة خوادم Xray والعملاء والتوجيه والاشتراكات. يستند الإصدار المستقر [v3.11.0-sg1](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) إلى [3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0). يزيل إصدار SG الإعلانات من صفحتي تسجيل الدخول وحالة النظام ويتيح الوصول إلى الإعدادات المتقدمة من القائمة الجانبية.

[التنزيلات](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) · [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) · [الشيفرة المصدرية](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [دليل الترقية والرجوع إلى الإصدار السابق باللغة الصينية](./RELEASE-SG311.md)

> [!IMPORTANT]
> هذا المشروع مخصص للاستخدام الشخصي والاتصال فقط، يرجى عدم استخدامه لأغراض غير قانونية، يرجى عدم استخدامه في بيئة الإنتاج.

## التثبيت على خادم Linux جديد

نفّذ الأمر التالي بصلاحيات `root`. اختر SQLite أو PostgreSQL واحتفظ بعنوان اللوحة الكامل وبيانات تسجيل الدخول.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

## ترقية لوحة SG على Linux

إذا ثبّتّ آخر حزمة تجريبية وكانت مطابقة لحزمة الإصدار المستقر، فلا حاجة إلى إعادة التثبيت. قبل ترقية إصدار أقدم يعمل تحت إدارة systemd أو OpenRC، احفظ نسخة احتياطية من قاعدة البيانات والشهادات الخارجية والإعدادات المخصصة. يتطلب PostgreSQL أداتي `pg_dump` و`pg_restore`. نفّذ الأمر بصلاحيات `root` وأبقِ الجلسة مفتوحة حتى تكتمل الترقية.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

تحتفظ الترقية بنواة Xray الحالية. احفظ مسار النسخة الاحتياطية. للرجوع إلى الإصدار السابق، استعد البرنامج وقاعدة البيانات معًا من النسخة نفسها.

## شكر خاص إلى

- [alireza0](https://github.com/alireza0/)

## الاعتراف

- [Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules) (الترخيص: **GPL-3.0**): _قواعد توجيه v2ray/xray و v2ray/xray-clients المحسنة مع النطاقات الإيرانية المدمجة وتركيز على الأمان وحظر الإعلانات._
- [Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat) (الترخيص: **GPL-3.0**): _يحتوي هذا المستودع على قواعد توجيه V2Ray محدثة تلقائيًا بناءً على بيانات النطاقات والعناوين المحظورة في روسيا._

## أدوات المجتمع

أدوات وتكاملات بناها المجتمع حول 3x-ui.

- [terraform-provider-3x-ui](https://github.com/batonogov/terraform-provider-threexui) (الترخيص: **MIT**): _إدارة الاتصالات الواردة والعملاء وإعدادات اللوحة وتكوين Xray كرمز باستخدام Terraform / OpenTofu._

## دعم المشروع الأصلي MHSanaei/3x-ui

**إذا كان هذا المشروع مفيدًا لك، فقد ترغب في إعطائه**:star2:

<a href="https://www.buymeacoffee.com/MHSanaei" target="_blank">
<img src="./media/default-yellow.png" alt="Buy Me A Coffee" style="height: 70px !important;width: 277px !important;" >
</a>
<br>
<a href="https://nowpayments.io/donation/hsanaei" target="_blank" rel="noreferrer noopener">
   <img src="./media/donation-button-black.svg" alt="Crypto donation button by NOWPayments">
</a>

## نجوم المشروع الأصلي عبر الزمن

[![Stargazers over time](https://starchart.cc/MHSanaei/3x-ui.svg?variant=adaptive)](https://starchart.cc/MHSanaei/3x-ui)
