# 🍉 فال حافظ آنلاین

صفحهٔ وب ساده برای فال‌گیری تصادفی از ۴۸۰ غزل حافظ (همراه با تعبیر).
بدون سرور، بدون نصب، بدون هزینه.

داده‌ها از پروژهٔ [Hafez-Fortune-Generator](https://github.com/ElnazTJ/Hafez-Fortune-Generator) (فایل `ghazal.json`) و منبع اصلی [HafezPoems](https://github.com/iamomiid/HafezPoems) گرفته شده است.

## ساختار

```
index.html      صفحهٔ اصلی
fortunes.js     همهٔ ۴۸۰ فال (ساخته‌شده از ghazal.json)
fonts/Mehr.ttf  فونت نستعلیق
tools/          اسکریپت ساخت داده (فقط برای وقتی که فال‌ها را ویرایش کنید)
```

## انتشار روی GitHub Pages

1. در گیت‌هاب یک مخزن جدید بسازید (مثلاً `hafez-fal-web`) و Public باشد.
2. همهٔ فایل‌های همین پوشه را در ریشهٔ مخزن آپلود کنید (Add file ← Upload files).
3. Settings ← Pages ← Source: `Deploy from a branch` ← Branch: `main` و پوشهٔ `/ (root)` ← Save.
4. بعد از یکی دو دقیقه آدرس شما این می‌شود:
   `https://USERNAME.github.io/hafez-fal-web/`
5. این آدرس را در کانال بگذارید.

## راه سریع‌تر (بدون گیت): Netlify Drop

برو به https://app.netlify.com/drop و کل این پوشه را بکش و رها کن. آدرس همان لحظه آماده است.

## ویرایش فال‌ها

`tools/ghazal.json` را عوض کنید و بعد:

```
python tools/build_data.py
```

فایل `fortunes.js` دوباره ساخته می‌شود.
