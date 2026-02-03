# Good Kids VIP — حل نهائي بدون Network Error ✅

## كيف يشتغل؟
- الموقع يقرأ `products.json` من GitHub Pages
- Apps Script يحدث `products.json` تلقائياً من فولدر صور Drive

## 1) ارفع Frontend
ارفع ملفات `web/` على الريبو `Moaeydsede/Joodkids-model`

## 2) Apps Script (Sync)
ضع ملف `gas/SyncToGitHub.gs` داخل Apps Script ثم:
- Project Settings → Script Properties:
  - GITHUB_TOKEN = (التوكن)
- شغّل:
  - setupTriggers()
  - syncNow()

بعدها يتحدث الملف تلقائياً كل 10 دقائق.
