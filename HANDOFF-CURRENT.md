# راهنمای تحویل — وضعیت فعلی

آخرین بهروزرسانی: ۲۵ آذر ۱۴۰۵ · کامیت `94cc2d9` · سایت زنده: https://temakar-site.vercel.app

## چیزهایی که مالک باید بداند

### ۱) ویرایش متن خدمات (با عکس)
پنل → **خدمات** → **ویرایش** هر خدمت. متن فارسی و انگلیسی هرکدام یک ویرایشگر Quill دارند.
برای گذاشتن عکس وسط متن: کلیک در جای موردنظر → دکمهٔ عکس در نوار ابزار → انتخاب فایل → ذخیره.
عکس دقیقاً همانجا که گذاشته Eisدر صفحهٔ خدمت نمایش داده میشود. شمارهای وجود ندارد.

### ۲) عکسهای صفحهٔ «ما کی هستیم»
پنل → **تصاویر سایت**:
- `سرصفحهٔ معرفی شرکت` — عکس بنر بالای صفحه.
- `عکس چشمانداز` — عکس بخش چشمانداز (جداگانه).
- `نوار دربارهٔ ما (صفحهٔ اصلی)` — عکس قسمت معرفی صفحهٔ خانه.

### ۳) عکس همکاران
پنل → **همکاران** — آپلود لوگو. لوگوهای قدیمی حذف نشدهاند.

### ۴) تم و زبان
پیشفرض: انگلیسی + تم روشن. تغییر از هدر (آیکون کره و.toggle تم). انتخاب در localStorage ذخیره میشود.

## وضعیت ممیزی سهمرحلهای

| مرحله | نتیجه |
| --- | --- |
| ۱ — دیباگ کامل | تمامScans پاس: ۱۱۰ صفحه ۲۰۰، صفر سرریز، صفر خطای JS. اصلاحات: اندازه اهداف لمس، فونت ۱۳px، migration محلی. |
| ۲ — امنیت | CSP سختگیرانه، HSTS، کوکیهای Secure/HttpOnly، سانیتایزر XSS، SQL ایمن. اصلاح: فایل جعلی تصویر ۴۰۰ میشود، کلید مخفی اجباری. |
| ۳ — عملکرد و سئو | title/description/canonical/3 hreflang/OG تمام صفحات. robots.txt پنل `/manage/` را هم میبندد. |

## دستورهای مفید

```powershell
& .\scripts\dev-db.ps1 start          # دیتابیس محلی (پورت 5439)
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000 --noreload
.\.venv\Scripts\python.exe -m pytest -q --color=no
npx tailwindcss -i ./assets/css/main.css -o ./static/css/app.css --minify
```

دستورهای کامل در [README.md](README.md)، استقرار در [docs/DEPLOY-VERCEL.md](docs/DEPLOY-VERCEL.md)، معماری در [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## نکتهٔ استقرار

استقرار از کپی موقتی `%TEMP%\temakar-deploy` بدون `.git`، `.venv` و `.env` انجام میشود.
Migration ابری قبل از دیپلوی اعمال شده است (`core.0008_alter_siteimage_key` و `services.0004_serviceimage`).
