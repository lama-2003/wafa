مشروع وفا نت - تحويل إلى APK

المحتويات:
- www/index.html            التطبيق (بدون تعديل)
- capacitor.config.json     إعدادات Capacitor
- package.json              الاعتماديات
- .github/workflows/build-apk.yml   بناء الـ APK على GitHub

طريقة البناء:
1) ارفع كل محتويات المجلد (مع مجلد .github المخفي) إلى المستودع lama-2003/wafa على الفرع main
2) افتح تبويب Actions ثم Build APK ثم Run workflow (أو يعمل تلقائياً عند كل push)
3) بعد 3 إلى 5 دقائق افتح التشغيل المكتمل وحمّل WafaNet-APK من قسم Artifacts
4) فك الضغط وثبّت app-debug.apk على الهاتف (فعّل التثبيت من مصادر غير معروفة)

تعديل التطبيق لاحقاً: عدّل www/index.html ثم ارفعه، وسيُبنى APK جديد تلقائياً.
