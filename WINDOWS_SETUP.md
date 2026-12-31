# FairPlayed على Windows 11 مع iOS 27.3.1 (بدون Jailbreak / بدون VMware)

## 1. فحص البناء على GitHub Actions
- ارفع المجلد إلى مستودع GitHub عام (Public) لتكون دقائق `macos-26` مجانية تماماً.
- التدفق `.github/workflows/build.yml` يبني `FairPlayed.app` غير موقّع (Unsigned) ثم يحزمه كملف `FairPlayed-unsigned.ipa`.
- ملاحظة: `macos-26` يتضمن Xcode 26 رسمياً، والسكربت يختار `Xcode 27` تلقائياً إن وجد (`Xcode_27*.app`). إذا لم يتوفر Xcode 27 في مشغّل GitHub وقت التشغيل، يبني بـ Xcode 26 (ويُفترض أن مشروع FairPlayed البسيط بـ `IPHONEOS_DEPLOYMENT_TARGET = 16.0` يبنى دون مشاكل على Xcode 26، والتوقيع/التثبيت يتمان عبر Sideloadly على iOS 27.3.1).

## 2. تثبيت التطبيق على الآيفون من Windows
1. نزّل **Sideloadly** الرسمي: https://sideloadly.io/ (مع **iTunes** أو **Apple Devices** من Microsoft Store لتوفير تعريفات USB).
2. وصّل الآيفون، افتح Sideloadly، اختر `FairPlayed-unsigned.ipa`، أدخل Apple ID المجاني الذي يملك ترخيص التطبيق المستهدف، ثم اضغط Start.
3. بعد التثبيت، من الآيفون: `Settings → General → VPN & Device Management → Developer App` ثم اضغط Trust.
4. فعّل `Developer Mode` من `Settings → Privacy & Security → Developer Mode`.

## 3. سبب عدم بناء الـ IPA الهدف داخل GitHub Actions
`FairPlayed` يتطلب وجود `.ipa` المستهدف **مدمجاً داخل حزمة `EmbeddedPayload` وقت البناء** (لأن `fairplayd` يرفض القراءة من Data Container). يمكنك توفير الـ `.ipa` كملف `payload/<App>/` قبل البناء في GitHub Actions أو استخدام مشغّل macOS محلي/Apple Silicon، ثم توقيعه وتثبيته بـ Sideloadly، وفتح التطبيق للتصدير وسحب النتيجة عبر Finder / Apple Devices / `pymobiledevice3`.

## 4. التعديلات التي أُجريت على المستودع
- `FairPlayed/FairPlayed/main.m`: تشغيل `export` تلقائياً عند إقلاع التطبيق إذا وجد الملف `PAYLOAD_EMBEDDED`.
- `embed_ipa.sh` و `project.pbxproj`: إنشاء Marker `PAYLOAD_EMBEDDED` عند تضمين الحمولة.
- `Info.plist`: تفعيل `UIFileSharingEnabled = true` و `LSSupportsOpeningDocumentsInPlace = true` لتظهر `Documents/Decrypted/*.ipa` في تطبيق Files / Finder.
- `.github/workflows/build.yml`: بناء Unsigned IPA تلقائياً.
