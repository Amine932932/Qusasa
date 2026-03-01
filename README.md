# قصاصة - تطبيق Android
## تطبيق ترتيب الصور وتصديرها للطباعة

---

## كيفية بناء APK (خطوتين فقط!)

### المتطلبات
- جهاز كمبيوتر (Windows / Mac / Linux)
- اتصال بالإنترنت

---

### الطريقة الأسهل: استخدام FlutLab (مجاني - بدون تثبيت أي شيء!)

1. اذهب إلى: **https://flutlab.io**
2. أنشئ حساباً مجانياً
3. أنشئ مشروع جديد واختر "Blank"
4. احذف الملفات الموجودة وارفع ملفات هذا المجلد
5. اضغط **Build APK** ← حمّل الـ APK!

---

### الطريقة الرسمية: تثبيت Flutter

#### Windows:
```
1. حمّل Flutter من: https://flutter.dev/docs/get-started/install/windows
2. فك الضغط في C:\flutter
3. أضف C:\flutter\bin لـ PATH
4. افتح cmd في مجلد المشروع:
   flutter pub get
   flutter build apk --release
5. الـ APK موجود في: build\app\outputs\flutter-apk\app-release.apk
```

#### Mac/Linux:
```bash
# تثبيت Flutter
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:`pwd`/flutter/bin"

# بناء التطبيق
cd qusasa_flutter
flutter pub get
flutter build apk --release

# الـ APK موجود في:
# build/app/outputs/flutter-apk/app-release.apk
```

---

## مميزات التطبيق
- ✅ اختيار مجلد صور أو صورة واحدة للتكرار
- ✅ ضبط عدد الصفوف والأعمدة
- ✅ ضبط الهوامش والفراغات بالـ mm
- ✅ تحجيم تلقائي أو يدوي
- ✅ معاينة حية قبل التصدير
- ✅ تصدير PDF جاهز للطباعة مع خطوط القص
- ✅ مشاركة الـ PDF مباشرة أو حفظه

---

## هيكل الملفات
```
qusasa_flutter/
├── lib/
│   └── main.dart          ← الكود الرئيسي
├── android/
│   └── app/src/main/
│       ├── AndroidManifest.xml
│       └── res/xml/file_paths.xml
└── pubspec.yaml           ← التبعيات
```
