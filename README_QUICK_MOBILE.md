# NationSimAR — APK جاهز عبر السحابة

## أسرع طريقة من الجوال (GitHub فقط)
1. أنشئ مستودع GitHub جديد وارفَع كل هذا المجلد كما هو.
2. افتح تبويب **Actions** ثم شغّل **Build Debug APK (Flutter)**.
3. بعد انتهاء التشغيل، حمّل **app-debug.apk** من قسم **Artifacts**.

> لا تحتاج تثبيت أي أدوات. إن لم يكن مجلد `android/` موجودًا، سيتم توليده تلقائيًا.

## بديل: Codemagic
- اربط المستودع على https://codemagic.io
- سيقرأ `codemagic.yaml` تلقائيًا ويولّد **app-debug.apk** ضمن Artifacts.

## ملاحظة
- هذا البناء Debug للتجربة. لبناء إصدار Release لاحقًا، استخدم `flutter build apk --release` مع توقيع.
