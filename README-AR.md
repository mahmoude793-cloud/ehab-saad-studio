# 📱 استوديو إيهاب سعد الدين — حزمة التطبيق (Android APK + PWA)

دي حزمة مشروع التطبيق الكاملة المبنية على الأداة بتاعتك بكل الـ **28 قالب**، والخطوط واللوجوهات المدمجة، وأدوات التغبيش والكاروسيل وبصمة فيسبوك، **بالإضافة لميزة إضافة صفحات/عملاء جدد بلوجوهاتهم وألوانهم** عشان تقدر تبيعه لأي صفحة أو وكالة.

## محتويات الحزمة
- `www/index.html` — التطبيق الكامل (واجهة موبايل + 28 قالب + إدارة صفحات العملاء).
- `www/manifest.json` و `www/sw.js` و `www/icon.svg` — ملفات التثبيت كـ PWA وأوفلاين.
- `package.json` و `capacitor.config.json` — إعدادات مشروع Android عبر **Capacitor**.
- `.github/workflows/build-apk.yml` — ملف بناء **APK تلقائي على السحابة** (من غير ما تثبّت Android Studio!).

---

## أسهل طريقة تطلّع بيها ملف **APK** وتثبته على شاومي (بدون Android Studio)
1. فك الضغط عن الملف **`Ehab-Saad-Studio-App.zip`**.
2. اعمل حساب مجاني على [GitHub](https://github.com) واعمل **Repository جديد**.
3. ارفع كل الملفات والمجلدات (تأكد إن مجلد `.github/workflows/build-apk.yml` مرفوع).
4. ادخل على تبويب **Actions** في الـ Repo — هتلاقي عملية البناء بدأت تلقائياً وبعد ~3 دقايق هتلاقي ملف **`Ehab-Saad-Studio-APK`** جاهز للتحميل.
5. نزّل الـ `app-debug.apk` على شاومي وثبّته مباشرة زي أي تطبيق!

---

## طريقة البناء على الكمبيوتر (Android Studio)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
وبعدين من Android Studio اضغط: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

---

## طريقة النشر كـ رابط تثبيت فوري (PWA) على أندرويد وآيفون
اسحب مجلد **`www`** فقط وارميه على [Netlify Drop](https://app.netlify.com/drop).
هيديك رابط `https://...` — أول ما تفتحه في **Brave / Chrome / Safari** هتظهر لك علامة **«تثبيت التطبيق / إضافة إلى الشاشة الرئيسية»**.
