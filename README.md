# موقع NRG — nrg-egypt.com

موقع NRG (New Rising Generation): شركة تطبيقات وتكنولوجيا وذكاء اصطناعي.
موقع ثابت (HTML + CSS + JS خفيف) لـ GitHub Pages، عربي RTL مع نسخة إنجليزي.

> قبل أي تعديل اقرا **`CLAUDE.md`** (القواعد) و**`docs/CONTENT-TODO.md`** (اللي ناقص).

## الهيكل
| المسار | إيه هو |
|---|---|
| `index.html` | الصفحة الرئيسية بالعربي |
| `en/index.html` | الصفحة الرئيسية بالإنجليزي |
| `privacy/` · `en/privacy/` | سياسة الخصوصية |
| `emaratna/` · `shoghlana/` | عناوين قصيرة بتحوّل لتطبيقَي عمارتنا وشغلانة |
| `404.html` | صفحة «غير موجودة» |
| `assets/css/tokens.css` | ألوان وخطوط ومسافات الهوية — **أي لون لازم يكون هنا** |
| `assets/css/main.css` | التصميم (موبايل الأول، خصائص منطقية) |
| `assets/js/main.js` | قايمة الموبايل + الظهور الناعم + فورم التواصل |
| `assets/img/brand/` | ملفات لوجو NRG الأصلية (ما تتعدّلش) |
| `assets/img/badalak/` | شعار وصور شاشات بَدَالَك |
| `assets/img/og.png` | صورة المشاركة 1200×630 |
| `docs/` | البريف والمقترح والناقص وقايمة سهولة الاستخدام |

## تشغيله على جهازك
```bash
python3 -m http.server 8000
```
وافتح `http://localhost:8000`. (فورم التواصل مش هيبعت من localhost؛ السيرفر بيقبل من `nrg1c3.github.io` و`nrg-egypt.com` بس.)

## الفورم
بيبعت لـ `https://api.nrg-egypt.com/webhook/site-contact` (workflow «Sites - فورم التواصل (NRG وC3)» على n8n).
الطلبات بتتحفظ سنة، وworkflow «Sites - حذف طلبات NRG بعد سنة» بيمسح الأقدم وبينبّه الفريق قبلها بـ 30 يوم.

## النشر
خطوات GitHub Pages والـ DNS في `docs/PROPOSAL.md` (قسم الاستضافة).
