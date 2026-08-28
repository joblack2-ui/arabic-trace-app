# تطبيق الأثر 🌙

تطبيق ويب عربي لحفظ الآثار والذكريات باستخدام Firebase.

## المميزات ✨

- 💾 حفظ الآثار في قاعدة بيانات Firebase
- 📱 تصميم متجاوب (Responsive)
- 🌙 واجهة داكنة أنيقة
- ⏰ عرض تاريخ وتوقيت كل أثر
- 🔄 تحديث فوري للآثار المحفوظة
- 🎯 واجهة سهلة الاستخدام باللغة العربية

## المتطلبات 📋

- حساب Firebase مجاني
- متصفح ويب حديث
- اتصال بالإنترنت

## الخطوات 1️⃣

### 1. إنشاء حساب Firebase

1. اذهب إلى [Firebase Console](https://console.firebase.google.com/)
2. اضغط "Create Project" أو "إنشاء مشروع"
3. أدخل اسم المشروع (مثل: `arabic-trace-app`)
4. اتبع الخطوات حتى ينتهي الإنشاء

### 2. تفعيل Firestore Database

1. في لوحة التحكم، اضغط على **Firestore Database**
2. اضغط **Create Database**
3. اختر:
   - **Location**: اختر المنطقة الأقرب (مثل: Europe أو Asia)
   - **Security Rules**: اختر **Start in test mode** (للبداية)
4. اضغط **Create**

### 3. الحصول على بيانات الاتصال

1. في لوحة التحكم، اضغط على ⚙️ **Settings** (الإعدادات)
2. اختر **Project settings** (إعدادات المشروع)
3. ابحث عن **Firebase SDK snippet**
4. اختر **Config** وانسخ الكود

### 4. تحديث الملف

1. افتح `index.html`
2. ابحث عن هذا القسم:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

3. استبدل القيم بالبيانات التي نسختها من Firebase

### 5. رفع الملف

1. انسخ رابط الملف من GitHub
2. رفعه على استضافتك (مثل Bolt.host أو أي منصة أخرى)

## الاستخدام 🚀

1. افتح الموقع
2. اضغط على **"اترك أثرًا"**
3. اكتب رسالتك
4. اضغط **"حفظ الأثر"**
5. سي��م حفظها تلقائياً وعرض جميع آثارك

## الهيكل 📁

```
arabic-trace-app/
├── index.html          # الملف الرئيسي
└── README.md           # هذا الملف
```

## الأمان 🔐

**ملاحظة مهمة:** بيانات الاتصال الحالية في mode "test" - آمنة فقط للاختبار!

للإنتاج (Production)، قم بـ:
1. تعديل Firestore Security Rules
2. تفعيل Authentication إذا لزم الأمر
3. استخدام API key محدودة

## المراجع 📚

- [Firebase Docs](https://firebase.google.com/docs)
- [Firestore Documentation](https://firebase.google.com/docs/firestore)

## المشكلات الشائعة ❓

### "لا يتم حفظ البيانات"
- تأكد من نسخ بيانات Firebase بشكل صحيح
- تحقق من اتصالك بالإنترنت
- افتح Console (F12) وابحث عن الأخطاء

### "خطأ في الاتصال"
- تحقق من صحة `projectId` و `apiKey`
- تأكد من تفعيل Firestore في Firebase

### "Permission denied"
- ذهب إلى Firestore في Firebase
- تأكد من أن Security Rules تسمح بالقراءة والكتابة

---

**استمتع بحفظ آثارك!** ✨
