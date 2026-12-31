<div dir="rtl" align="center">

# تعريب Little Problems — المشاكل الصغيرة

تعريب عربي كامل لِـ **Little Problems** (Steam AppID 2653470): القوائم والإعدادات والقصة والحوارات والرسائل بالعربية، مع تشكيل عربي وترتيب بصري (RTL) داخل واجهة اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Little-Problems-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.0**](https://github.com/yumorgan34-netizen/Little-Problems-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Little-Problems-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Little-Problems-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**Little Problems** رواية بصرية/لعبة قصصية على محرك Unity 6 (IL2CPP). يعرّب هذا المشروع 4,276 نصًا قابلاً للترجمة بنسبة 100% إلى العربية الفصحى: القوائم والإعدادات والقصة والحوارات وملفات CSV والرسائل.

| | |
|---|---|
| **اللعبة** | Little Problems |
| **المعرّف على Steam** | [2653470](https://store.steampowered.com/app/2653470) |
| **المنصة** | Steam · Windows |
| **المحرك** | Unity 6000.0.25f1 (IL2CPP) |
| **الإصدار** | v1.0.0 — 2026-12-31 |
| **"نصوص معرّبة"** | 4,276 من 4,276 نصًا قابلاً للترجمة (4,376 إجمالي الوحدات؛ CSV 1,300 · حوارات 165 · مكوّنات 2,811) |
| **حجم حزمة ZIP** | 40.6 م.ب (42,617,701 بايت) |
| **صيغة التوزيع** | لانشر مستقل `LittleProblemsArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات وشاشات التحميل والحوارات والقصة ورسائل اللعب.
- **جداول الترجمة الرسمية:** تعريب 1,300 مدخل CSV مضمّن و1,298 مدخل `TranslationSystemSO` داخل `resources.assets` إضافة إلى 165 حوارًا و2,811 نصًا في مكوّنات MonoBehaviour/TextAsset.
- **تشكيل عربي وترتيب بصري (RTL) داخل المحرك:** ملحق `TMLArabicIL2CPP.dll` (40,448 بايت) مع BepInEx 5 وHarmonyX يلفّ النص ويشكّله ويعيد ترتيبه بصريًا، وخط **Tahoma** المرفق (`tml_arabic.ttf` 919,260 بايت) مع خريطة TSV (1,988 مدخلًا).
- **إصلاح تقدّم اللغز:** نصوص كائنات `Socket*` (كلمة الفراغ وخياراتها) تبقى كما هي لأن اللعبة تستعمل نصها كقيمة منطقية، فلا يتجمد التقدم.
- **لانشر عربي مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت التعريب، ويزيله بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## قبل التثبيت

- نسخة أصلية من **Little Problems** على Steam (رقم اللعبة 2653470) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `Little_Problems_ar_v1.0.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `LittleProblemsArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
LittleProblemsArabic.exe --check     --game "مسار مجلد اللعبة"
LittleProblemsArabic.exe --install   --game "مسار مجلد اللعبة"
LittleProblemsArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية من النسخة الاحتياطية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile Little_Problems_ar_v1.0.0.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `55bcb40b9cdc6903a140e013e4b51790a2641372af079fe79546c252c1083b40`

## ملاحظات

- أغلق اللعبة تمامًا قبل التثبيت أو الإزالة.
- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- كلمات لغز الـSocket (مثل start/Sara/keep/None) تبقى بالإنجليزية لأن ترجمتها توقف تقدم اللعبة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.

## الحقوق

- **اللعبة:** Little Problems — جميع الحقوق لأصحابها ومطوّريها وناشريها.
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Little Problems** (Steam AppID 2653470, Windows, Unity 6000.0.25f1 IL2CPP): menus, settings, loading screens, dialogue and story — 4,276 of 4,276 translatable strings (100%: 1,300 embedded-CSV entries, 165 dialogue entries, 2,811 MonoBehaviour/TextAsset entries) plus 1,298 `TranslationSystemSO` rows. The patch updates 5 Unity asset files and ships 233 added files: BepInEx 5, the Unity 6 runtime plugin `TMLArabicIL2CPP.dll` (40,448 bytes) with a TSV map (1,988 entries), and the bundled Tahoma font (`tml_arabic.ttf`, 919,260 bytes) for Arabic shaping, RTL visual ordering and wrapping. Socket puzzle words are intentionally left untranslated because the game uses their text as logic values. A standalone Arabic launcher (`LittleProblemsArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
