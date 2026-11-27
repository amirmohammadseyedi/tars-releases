<div dir="rtl">

# راهنمای اتصال اپ Claude به تارس

این راهنما اپ **Claude** ویندوز (و بخش Code آن) را به تارس وصل می‌کند.
برای Claude Code در ترمینال لازم نیست این مراحل را انجام دهی؛ کافی است اتصال را در خود تارس روشن کنی.

**پیش از شروع:** کلید API تارس را آماده داشته باش (در تارس، با دکمهٔ چشم کنار کادر کلید می‌توانی آن را ببینی و کپی کنی).

---

## ۱. منوی اپ را باز کن

در گوشهٔ بالای اپ Claude روی منوی سه‌خط (☰) بزن و به **Help** برو.

<p align="center"><img src="images/menu-1.jpg" width="260"></p>

## ۲. وارد Troubleshooting شو

در منوی Help روی **Troubleshooting** برو.

<p align="center"><img src="images/menu-2.jpg" width="320"></p>

## ۳. حالت توسعه‌دهنده را روشن کن

**Enable Developer Mode** را بزن و تأیید کن. بعد از آن، منوی **Developer** به منوی اپ اضافه می‌شود.

<p align="center"><img src="images/menu-3.jpg" width="380"></p>

## ۴. تنظیم اتصال را باز کن

از منوی ☰ به **Developer** برو و **Configure Third-Party Inference…** را بزن.

<p align="center"><img src="images/developer.jpg" width="380"></p>

## ۵. نوع اتصال را Gateway بگذار

در بخش **Connection**، از کادر بالا گزینهٔ **Gateway** را انتخاب کن.

<p align="center"><img src="images/gateway.jpg" width="640"></p>

## ۶. آدرس و کلید را وارد کن

| فیلد | مقدار |
|---|---|
| **Credential kind** | `Static API key` |
| **Gateway base URL** | `https://api.tars.chat` (بدون `/v1` در انتها) |
| **API key** | کلید API تارس |

<p align="center"><img src="images/credentials.jpg" width="640"></p>

## ۷. ذخیره و اجرای دوباره

**Apply Changes** را بزن. بعد اپ Claude را **کامل** ببند: روی آیکن Claude کنار ساعت راست‌کلیک کن و **Quit** را بزن
(بستن پنجره با ضربدر کافی نیست). دوباره بازش کن و در تب **Code** یک مدل Claude انتخاب کن.

<p align="center"><img src="images/apply.jpg" width="640"></p>

---

### مشکل داری؟

- **مدلی نمایش داده نمی‌شود:** آدرس را دقیقاً `https://api.tars.chat` بنویس، بدون `/v1` و بدون `/` در انتها.
- **خطای احراز هویت:** کلید را دوباره از تارس کپی کن؛ فاصلهٔ اضافه در ابتدا یا انتها نباید باشد.
- **تغییری اعمال نشد:** اپ را از کنار ساعت با Quit ببند و دوباره باز کن.
- مستندات رسمی: [tars.chat/docs/api](https://tars.chat/docs/api#claude-app)

</div>
