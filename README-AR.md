# تطبيق "اطلب دواك" (أندرويد) - خطوات البناء

## المطلوب على جهازك
1. Node.js (النسخة LTS): https://nodejs.org
2. Android Studio: https://developer.android.com/studio

## الخطوات
افتحي الـ Terminal داخل فولدر المشروع ونفّذي:

    npm install
    npx cap add android
    npx cap sync
    npx cap open android

سيفتح Android Studio. استني لحد ما يخلّص Gradle Sync، وبعدين:

- **لتجربة التطبيق:** وصّلي موبايلك (USB debugging) أو شغّلي Emulator واضغطي زر Run ▶
- **لعمل APK:** من القائمة  Build > Build Bundle(s) / APK(s) > Build APK(s)
  الملف هيظهر في: android/app/build/outputs/apk/debug/
- **للنشر على Google Play:** Build > Generate Signed Bundle (AAB)

## ملاحظات
- التطبيق بيفتح رابط الموقع مباشرة، فأي تعديل على الموقع بيظهر في التطبيق من غير إعادة بناء.
- لازم إنترنت عشان يشتغل.
- لتغيير الأيقونة: من Android Studio > File > New > Image Asset.
- لتغيير الاسم أو الـ appId عدّلي ملف capacitor.config.json قبل أمر add android.

## آيفون
محتاج جهاز Mac و Xcode: نفّذي npm i @capacitor/ios ثم npx cap add ios ثم npx cap open ios
