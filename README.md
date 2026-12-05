# Fit Coach — تطبيق اللياقة والمتابعة

**العربية** | [English](#english)

Fit Coach تطبيق لتنظيم التمرين والتغذية والمتابعة بين المدرب والمتدرب، بالعربي والإنجليزي، على الموبايل (أندرويد) والويب.

## إيه اللي بيعمله التطبيق

- **التمرين:** مكتبة 300+ تمرين بشرح خطوة بخطوة والعضلات المستهدفة، وبناء برامج وقوالب، وتسجيل الجلسة (أوزان، تكرارات، راحة) وسجل وتقدّم.
- **التغذية:** قاعدة أكل بقيم غذائية، وحساب السعرات والبروتين والكارب والدهون، وبناء وجبات وحفظها، وأكلك الخاص بيفضل ليك أنت بس.
- **المتابعة:** قياسات الجسم وصور التقدّم والسلسلة الأسبوعية (Streak).
- **المدرب والمتدرب:** المدرب بيدير عملاءه ويكتب لهم خطط تمرين ودايت ويتابع التزامهم. كل متدرب بيشوف بياناته بس، والمدرب بيشوف عملاءه المرتبطين بس.
- **بدون إنترنت:** التطبيق بيشتغل أوفلاين وبيزامن لما النت يرجع.
- **ويدجت على الشاشة الرئيسية:** التقدّم اليومي، النشاط الأسبوعي، ونبض المدرب (للمدربين). ممكن تشوف شكل كل ويدجت قبل ما تضيفه، من قائمة الويدجت أو من الإعدادات.
- **الخصوصية:** كل حساب معزول ببيانات خاصة، والتطبيق مش للأقل من 14 سنة، والمستخدمين تحت 18 بياخدوا سعرات صيانة بس بدون عجز.

## تثبيت التطبيق على أندرويد

1. نزّل **FitCoach.apk** من [آخر إصدار](../../releases/latest/download/FitCoach.apk).
2. افتح الملف، ولو أندرويد طلب، اسمح للمتصفح (أو مدير الملفات) بتثبيت التطبيقات من مصادر غير معروفة.
3. دوس **تثبيت**.

## التحديث

- التطبيق بيفحص لوحده لو فيه إصدار أحدث، وبيظهر رسالة **تحديث / تخطي**.
- لو وافقت، بينزّل ملف التحديث داخل التطبيق، وبعدها أندرويد بيطلب موافقتك على التثبيت (ده من أندرويد ومينفعش يتخطّاه التطبيق).
- بياناتك بتفضل زي ما هي لأن التحديث بيتثبّت فوق النسخة الحالية.
- نسخة الويب بتعرض بانر لتحميل الـ APK، وزر التحميل بينزّل الملف على طول.

## إضافة الويدجت

اضغط مطوّلاً على فراغ في الشاشة الرئيسية ← **الويدجت** ← **Fit Coach** ← اختار الويدجت (هتشوف معاينتها) ← اسحبها لمكانها. لو الويدجت فاضي افتح التطبيق مرة.

---

<a id="english"></a>
# Fit Coach

Fit Coach is a workout, nutrition and coach-client tracking app in Arabic and English, for Android and the web.

## Features

- **Training:** 300+ exercises with step-by-step guides and target muscles, programs and templates, session logging (weight, reps, rest), history and progress.
- **Nutrition:** a food database with macros, calorie/protein/carb/fat targets, saved meals; foods you add stay private to you.
- **Tracking:** body measurements, progress photos and a weekly streak.
- **Coach & client:** coaches manage clients and write training and diet plans; every client sees only their own data and a coach sees only linked clients.
- **Offline first:** works without internet and syncs when you are back online.
- **Home-screen widgets:** Daily Progress, Weekly Activity and Coach Pulse (for coaches), each with a preview before you add it.
- **Privacy:** accounts are isolated; the app is not for under-14s, and users under 18 get maintenance calories only.

## Install on Android

1. Download **FitCoach.apk** from the [latest release](../../releases/latest/download/FitCoach.apk).
2. Open it; if Android asks, allow installs from this source.
3. Tap **Install**.

## Updates

The app checks for newer versions and shows **Update / Skip**. If you accept, it downloads the update inside the app and Android asks you to confirm the install (the app cannot skip that confirmation). Your data stays, because the update installs over the current app. The web version shows an APK download banner that downloads the file directly.

## Add a widget

Long-press an empty spot on the home screen → **Widgets** → **Fit Coach** → pick a widget (you will see its preview) → drag it into place.

---

### For maintainers: publishing a release

1. Build the APK in Expo (EAS `preview` profile) and copy the direct `.apk` link.
2. **Actions → Publish APK → Run workflow**: enter the link, the app version and the Android versionCode.
3. The workflow checks the file, creates the Release with `FitCoach.apk`, and then updates `app-release.json` (with an MD5). The versionCode must be higher than the previous release, and the app ID and signing key must stay the same.
