<div align="center">

# 🗳️ اللمة (Al-Lamma)

### لعبة الصراحة والأسئلة للصحاب والقعدة

396 كرت في 5 مراحل: كسر الجليد، صراحة ومواقف، مين فينا؟، لو خيروك، وتحديات وأحكام.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)

**🎮 [العب أونلاين / Play Online](https://mrxalc0h0lic.github.io/Al-Lamma-Game/)**

**📱 [تحميل تطبيق الأندرويد (APK) / Download Android APK](https://github.com/MRxAlc0h0lic/Al-Lamma-Game/raw/main/releases/Al-Lamma.apk)**

</div>

---

## 📖 عن اللعبة

**اللمة** لعبة كروت للقعدة بين الأصحاب. اختاروا المرحلة (أو ابدأوا "رحلة القعدة" وتتدرجوا من الخفيف للجريء)، ضيفوا أسماء الشلة، واقلبوا الكرت. الدور بيتنقل بين الكل تلقائيًا، وفيه قعدة سريعة من غير أسماء.

**Al-Lamma** is a card game for hanging out with friends. Pick a stage (or go through the full "Journey" from light to bold), add your friends' names so turns rotate automatically, and flip the card. Or jump straight in with Quick Play.

> ⚠️ المحتوى كله للصحاب والقعدة بس — مفيش أي أسئلة رومانسية أو عن الجواز.
> All content is for friends and game nights. No romantic or relationship questions.

## ✨ المميزات / Features

- 🌙 **وضع ليلي افتراضي** مع إمكانية الوضع الفاتح، واللون بيتحفظ بين الزيارات
- 🃏 كروت بتتقلب بأنيميشن 3D، وسحب يمين/شمال للتنقل
- 👥 **أسماء الأصحاب** والدور بيتنقل بينهم تلقائيًا
- ⚡ **قعدة سريعة** من غير أسماء
- 🗳️ **مين فينا؟** تصويت حي على الشلة وترتيب "الأكتر اتاخد عليه" في الآخر
- ⚖️ **لو خيروك** اختيارات أ/ب بتفتح النقاش
- 🔥 **تحديات وأحكام** مع زرار "حكم بديل"
- 🔊 مؤثرات صوتية بسيطة (تقدر توقفها)، وكونفيتي في نهاية القعدة
- 📚 تصفح كل الأسئلة قبل ما تلعبوا
- 📱 نسخة أندرويد (APK) بتشتغل أوفلاين

## 🗂️ المراحل / Stages

| # | المرحلة | الوصف | عدد الكروت |
|:-:|---|---|:-:|
| 1 | 🧊 كسر الجليد | خفيف ومضحك | 83 |
| 2 | 🎭 صراحة ومواقف | جاوب بصراحة | 78 |
| 3 | 🗳️ مين فينا؟ | تصويت القعدة | 78 |
| 4 | ⚖️ لو خيروك | قرارات صعبة | 79 |
| 5 | 🔥 تحديات وأحكام | جرأة وتنفيذ | 78 |
| | **الإجمالي** | | **396** |

## 🚀 التشغيل المحلي / Local Development

اللعبة ملف واحد `index.html` من غير أي تثبيت:

```bash
git clone https://github.com/MRxAlc0h0lic/Al-Lamma-Game.git
cd Al-Lamma-Game
# افتح index.html في أي متصفح، أو شغّل سيرفر بسيط:
python -m http.server 8000
```

## 📱 بناء تطبيق الأندرويد / Building the Android APK

المشروع في مجلد `android/` وبيعمل نسخة من `index.html` جوا الـ WebView أثناء البناء (زي ما بيحصل في مشروع مشاعر).

**المتطلبات / Requirements:** JDK 17، Android SDK (platform `android-35`, build-tools `35.0.0`).

```bash
cd android
# (اختياري) انسخ ملف الإعدادات وضيف بيانات مفتاح التوقيع
# keystore.properties: storeFile, storePassword, keyAlias, keyPassword
./gradlew assembleRelease
# الناتج / Output: android/app/build/outputs/apk/release/app-release.apk
```

- `applicationId`: `com.mrxalc0h0lic.allamma`
- اسم التطبيق / App name: **اللمة**
- الحد الأدنى / Min SDK: 23 (Android 6.0)

> لتحديثات تتثبت فوق النسخة السابقة، لازم تستخدموا نفس مفتاح التوقيع دايمًا. مفتاح الإصدار الحالي مش متضمن في الريبو.
> For updates to install over an existing version, always sign with the same key. The release key is not included in the repo.

## 📂 هيكل المشروع / Project Structure

```
Al-Lamma-Game/
├── index.html            # الواجهة والمنطق (HTML + CSS + JS)
├── questions.js          # بنك الكروت (396 كرت، سهل الإضافة والتعديل)
├── releases/
│   └── Al-Lamma.apk      # نسخة الأندرويد
└── android/              # مشروع Gradle / Capacitor-less WebView wrapper
    ├── app/src/main/java/com/mrxalc0h0lic/allamma/MainActivity.java
    └── app/src/main/res/ # الأيقونة والألوان والأسماء
```

## 🤝 المساهمة / Contributing

أضيفوا أسئلة جديدة للمراحل المناسبة في `BANK` داخل `questions.js`، واتأكدوا إنها مش مكررة وإنها للصحاب والقعدة بس. Add new cards to the `BANK` object in `questions.js`, make sure they are not duplicates and fit the friends theme.

## 👤 صاحب المشروع / Author

**MRxAlc0h0lic** — [@MRxAlc0h0lic](https://github.com/MRxAlc0h0lic)

---

<div align="center">

صُنعت بـ 💜 للقعدة الحلوة مع الصحاب · Made with 💜 for good times with friends

**⭐ لو عجبتك اللعبة، متنساش تدي Star للريبو**

</div>
