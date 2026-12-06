# حاسبة أموالي (PWA)

## الرفع إلى GitHub
1. أنشئ مستودعاً جديداً (Public) على github.com.
2. ارفع كل ملفات هذا المجلد إلى جذر المستودع (Add file ← Upload files).
3. من Settings ← Pages ← Source: Deploy from a branch ← Branch: main / (root) ← Save.
4. بعد دقيقة يظهر الرابط: https://USERNAME.github.io/REPO/

## التثبيت على الهاتف
- أندرويد (Chrome): افتح الرابط ← القائمة ⋮ ← "تثبيت التطبيق".
- آيفون (Safari): مشاركة ← "إضافة إلى الشاشة الرئيسية".

## للحصول على ملف APK
ادخل https://www.pwabuilder.com والصق رابط GitHub Pages ثم اختر Android وحمّل الملف.

## بناء APK تلقائياً
بعد رفع الملفات (مع مجلد .github) إلى GitHub: تبويب Actions ← Build APK ← Run workflow.
بعد انتهائه (5-10 دقائق) افتح التشغيل وحمّل `MyMoney-apk` من قسم Artifacts، ثم فك الضغط وثبّت app-debug.apk.
