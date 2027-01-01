<div dir="rtl">

# هادی شایق

**[نسخهٔ انگلیسی (English)](README.md)**

با **پایتون** و **تایپ‌اسکریپت** پلتفرم وب، برنامهٔ تلگرامی و نرم‌افزار دسکتاپ می‌سازم. بخش زیادی از کارهایم برای آزمایشگاه‌های شیمی است (تحلیل طیف، دفتر آزمایشگاه، انبار مواد) و پروژه‌های دیگر برای فروشگاه‌ها و شرکت‌ها. رابط کاربری آن‌ها فارسی و کاملاً راست‌به‌چپ است و چند تا از آن‌ها دوزبانه‌اند.

## پروژه‌ها در یک نگاه

| پروژه | چه کاری می‌کند | فناوری اصلی | کد |
| :--- | :--- | :--- | :--- |
| [استودیوی نمودار متحرک](#chart-studio) | نمودار متحرک و ۱۲ ابزار تحلیل طیف و آنالیز حرارتی | React، TypeScript، FastAPI، PostgreSQL | [متن‌باز](https://github.com/h-shayeg/animated-chart-studio-pro) |
| [دفتر آزمایشگاه ChemLab](#chemlab) | دفتر الکترونیکی آزمایشگاه داخل تلگرام | React، FastAPI، PostgreSQL، Redis، aiogram | [متن‌باز](https://github.com/h-shayeg/chemlab) |
| [ربات فروشگاهی بازارچه](#bazarche) | فروشگاه کامل داخل ربات تلگرام | Python، aiogram 3، PostgreSQL | [متن‌باز](https://github.com/h-shayeg/telegram-shop-bot) |
| [سامانهٔ بلیت TicketHub](#tickethub) | رزرو بلیت بدون فروش بیش از ظرفیت | FastAPI، PostgreSQL | [متن‌باز](https://github.com/h-shayeg/tickethub-api) |
| [وب‌سایت MetrionChem](#metrionchem) | سایت شرکتی، کاتالوگ و فروشگاه آنلاین | Next.js، Django، PostgreSQL | خصوصی |
| [حسابداری مغازه](#accounting) | حسابداری آفلاین، در استفادهٔ روزانهٔ یک مغازهٔ واقعی | Python، Django، SQLite | خصوصی |
| [انبار مواد ChemStock](#chemstock) | موجودی مواد شیمیایی با بررسی خطر | FastAPI، PostgreSQL | خصوصی |

---

## پروژه‌های متن‌باز

<a id="chart-studio"></a>

### استودیوی نمودار متحرک (Animated Chart Studio)

**فناوری‌ها:** React · TypeScript · Vite · Tailwind CSS · FastAPI · PostgreSQL · Docker · Caddy

**کد:** [نسخهٔ ۲](https://github.com/h-shayeg/animated-chart-studio-pro) · [نسخهٔ ۱](https://github.com/h-shayeg/animated-chart-studio)

استودیوی تحت وب که جدول و فایل دستگاه را به نمودار متحرک تبدیل می‌کند و داده‌های شناسایی مواد را تحلیل می‌کند. فارسی و انگلیسی، با تم روشن و تاریک.

- **دوازده ابزار تحلیل:** پراش پرتو ایکس (XRD)، رامان، FTIR، UV-Vis، PL، XPS، EDS، XAS، NMR، طیف‌سنجی جرمی، TGA/DSC و TPD/TPR. از فایل خام تا جواب: نام ماده، گاف انرژی، عنصرها و درصد اتمی، ثابت‌های جفت‌شدگی.
- **پلتفرم کامل:** حساب کاربری با نشست امن، ذخیرهٔ پروژه‌ها، پلن‌های اشتراکی، پرداخت کارت‌به‌کارت و پنل مدیریت با گزارش ممیزی.
- **آمادهٔ بهره‌برداری:** استقرار از GitHub Actions با امکان بازگشت، پشتیبان شبانه و بازیابی، HTTPS با Caddy، محدودیت درخواست و لاگ ساخت‌یافته.
- **مهندسی:** حدود ۱۴۰۰ تست خودکار و [سندهای تصمیم](https://github.com/h-shayeg/animated-chart-studio-pro/tree/main/docs/adr) که روش‌ها و معماری را توضیح می‌دهند.

![نمودارهای متحرک در استودیو](screenshots/chart-studio/demo.gif)

| تحلیل XRD: شناسایی ماده و اندیس قله‌ها | تحلیل UV-Vis: گاف انرژی از نمودار تاوک |
| :---: | :---: |
| ![تحلیل XRD](screenshots/chart-studio/xrd.png) | ![تحلیل UV-Vis](screenshots/chart-studio/uvvis.png) |

| تحلیل رامان: برازش نوارها و تطبیق ماده | تحلیل XPS: مؤلفه‌ها و حالت‌های شیمیایی |
| :---: | :---: |
| ![تحلیل رامان](screenshots/chart-studio/raman.png) | ![تحلیل XPS](screenshots/chart-studio/xps.png) |

*طیف‌های تصویرها نمونهٔ ساختگی‌اند.*

<a id="chemlab"></a>

### دفتر آزمایشگاه ChemLab

**فناوری‌ها:** React · TypeScript · FastAPI · PostgreSQL · Redis · aiogram 3 · S3 · Docker

**کد:** [مخزن ChemLab](https://github.com/h-shayeg/chemlab)

دفتر الکترونیکی آزمایشگاه که داخل تلگرام اجرا می‌شود: یک مینی‌اپ به همراه ربات. کارها به شکل فضای کاری، پروژه، نمونه و آزمون نگه داشته می‌شوند و تکرار هر آزمایش رکورد تازه‌ای می‌سازد که به قبلی وصل است، پس سابقه هیچ‌وقت بازنویسی نمی‌شود.

- فرم برای ۲۱ نوع آزمون، آپلود فایل از برنامه یا با فرستادن به ربات، و نمودار فایل‌های XRD و FTIR.
- برچسب QR برای نمونه‌ها، جستجو، حافظهٔ آفلاین، و گزارش Word و PDF.
- فضای کاری تیمی با نقش‌ها و لینک دعوت یک‌بارمصرف، و پنل مدیریت.
- نزدیک به ۶۰۰ تست خودکار در بک‌اند و فرانت‌اند که روی هر پول‌ریکوئست اجرا می‌شوند.

*وضعیت: کد کامل است و روی کامپیوتر اجرا می‌شود. هنوز سرور عمومی ندارد.*

![پروژه، نمونه و نمودار یک فایل XRD در ChemLab](screenshots/chemlab/app.png)

*داده‌های تصویر نمونه‌اند.*

<a id="bazarche"></a>

### ربات فروشگاهی بازارچه

**فناوری‌ها:** Python 3.13 · aiogram 3 · SQLAlchemy 2 (async) · PostgreSQL · Docker

**کد:** [مخزن بازارچه](https://github.com/h-shayeg/telegram-shop-bot)

فروشگاه کامل داخل تلگرام، به فارسی و انگلیسی. مشتری محصولات را می‌بیند، سبد را پر می‌کند و سفارش می‌دهد؛ صاحب فروشگاه محصولات، سفارش‌ها و فروش را از پنل مدیریت همان ربات اداره می‌کند.

- هنگام ثبت سفارش ردیف محصول قفل می‌شود، پس دو مشتری نمی‌توانند آخرین کالا را با هم بخرند. یک تست دقیقاً همین رقابت را روی PostgreSQL اجرا می‌کند.
- تاریخ شمسی، اعلان سفارش، و گزارش فروش با نمودار روزانه.

<table>
  <tr>
    <td width="36%"><img src="screenshots/bazarche/product.png" alt="صفحهٔ محصول در ربات"></td>
    <td width="64%"><img src="screenshots/bazarche/sales-chart.png" alt="نمودار فروش روزانه با دادهٔ نمونه"></td>
  </tr>
</table>

<a id="tickethub"></a>

### سامانهٔ رزرو بلیت TicketHub

**فناوری‌ها:** FastAPI · PostgreSQL · SQLAlchemy 2 · Alembic · pytest · Docker

**کد:** [مخزن TicketHub](https://github.com/h-shayeg/tickethub-api)

یک API برای رزرو بلیت که حول یک تضمین ساخته شده: هیچ رویدادی بیشتر از ظرفیتش فروخته نمی‌شود.

- بررسی ظرفیت و کم‌کردن بلیت در یک `UPDATE` شرطی انجام می‌شود. یک تست ۱۲ درخواست هم‌زمان برای ۵ بلیت می‌فرستد و انتظار دقیقاً ۵ رزرو دارد.
- رمزها با Argon2، توکن‌های کوتاه‌عمر JWT، و قانون‌هایی که خود پایگاه داده هم اعمال می‌کند.
- تعداد ۱۰۱ تست خودکار روی PostgreSQL واقعی، و [ثبت دلیل همهٔ تصمیم‌ها](https://github.com/h-shayeg/tickethub-api/blob/main/docs/DECISIONS.md).

---

## پروژه‌های خصوصی و تجاری

کد این پروژه‌ها خصوصی است.

<a id="metrionchem"></a>

### وب‌سایت MetrionChem

**فناوری‌ها:** Next.js (TypeScript) · Django REST Framework · PostgreSQL · Docker Compose · Caddy

وب‌سایت شرکتی دوزبانه با کاتالوگ محصولات، درخواست مشاورهٔ فنی، فروشگاه آنلاین، بلاگ و تنظیمات قابل مدیریت.

- صفحه‌ها سمت سرور رندر می‌شوند و داده را از شبکهٔ داخلی Docker می‌گیرند؛ فونت‌ها و فایل‌ها روی خود سایت‌اند.
- قفل هش وابستگی‌ها، بررسی آسیب‌پذیری، اسکن اسرار، و تست روی PostgreSQL برای هر پول‌ریکوئست.

[![صفحهٔ اصلی وب‌سایت متریون](screenshots/metrionchem/hero.png)](screenshots/metrionchem/home.png)

*برای دیدن کل صفحه روی تصویر بزنید.*

<a id="accounting"></a>

### حسابداری و انبارداری مغازهٔ تأسیسات

**فناوری‌ها:** Python · Django · SQLite · نصب‌کنندهٔ ویندوز

نرم‌افزار فارسی و کاملاً آفلاین که هر روز در یک مغازهٔ واقعی تأسیسات استفاده می‌شود.

- خرید، فروش، موجودی انبار، چک‌ها، طلب و بدهی، و گزارش سود.
- مثل هر برنامهٔ ویندوز نصب می‌شود و به اینترنت و سرور نیاز ندارد.

| داشبورد | گزارش سود و فروش |
| :---: | :---: |
| ![داشبورد](screenshots/shop-accounting/dashboard.png) | ![گزارش سود و فروش](screenshots/shop-accounting/report.png) |

*داده‌های تصویر آزمایشی‌اند.*

<a id="chemstock"></a>

### انبار مواد شیمیایی ChemStock

**فناوری‌ها:** FastAPI · SQLAlchemy 2 · PostgreSQL · Docker

موجودی مواد انبار آزمایشگاه: چه چیزی در قفسه هست، چه چیزهایی نباید کنار هم باشند، و هر کس چه اجازه‌ای دارد.

- بررسی ناسازگاری مواد، دسترسی بر اساس نقش، رمزها با Argon2 و محدودیت درخواست.
- بیش از ۶۵۰ تست خودکار روی PostgreSQL واقعی.

---

## ابزارهایی که با آن‌ها کار می‌کنم

| حوزه | ابزارها |
| :--- | :--- |
| بک‌اند | Python، FastAPI، Django، SQLAlchemy، Alembic، Redis، aiogram |
| فرانت‌اند | TypeScript، React، Next.js، Tailwind CSS، Vite |
| داده | PostgreSQL، SQLite، فضای ذخیرهٔ سازگار با S3 |
| کیفیت و استقرار | pytest، Vitest، Docker، GitHub Actions، Caddy |
| نرم‌افزار علمی | پیدا کردن قله، حذف خط پایه، برازش نوارها، فرمت فایل دستگاه‌ها |

## راه‌های ارتباطی

- **ایمیل:** hadishayeg7275@gmail.com
- **تلفن:** 09148323402
- **گیت‌هاب:** [github.com/h-shayeg](https://github.com/h-shayeg)

</div>
