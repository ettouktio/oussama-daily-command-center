# مركز اليومية · Daily Command Center

> **نظام يومي واحد للعبادات، العادات، المهام، التركيز، والأهداف** — يعمل دون اتصال، ويحفظ بياناتك على جهازك فقط.
> A single daily operating system for worship, habits, tasks, focus and goals — offline-first, local-only data.

[![Live](https://img.shields.io/badge/%D8%A7%D9%84%D9%85%D9%88%D9%82%D8%B9-%D9%85%D8%A8%D8%A7%D8%B4%D8%B1-E5484D?style=flat-square)](https://ettouktio.github.io/oussama-daily-command-center/)
[![CI](https://github.com/ettouktio/oussama-daily-command-center/actions/workflows/ci.yml/badge.svg)](https://github.com/ettouktio/oussama-daily-command-center/actions/workflows/ci.yml)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-E5484D?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-26262B?style=flat-square)

**[🕌 افتح التطبيق مباشرة](https://ettouktio.github.io/oussama-daily-command-center/)** · **[📦 المستودع](https://github.com/ettouktio/oussama-daily-command-center)**

![Preview](assets/icons/og-image.png)

---

## ✨ نظرة عامة

**مركز اليومية** لوحة قيادة شخصية مبنية على مبادئ إنتاجية مثبتة: حظر الوقت، تقنية بومودورو، مصفوفة أيزنهاور، العادات المتسلسلة، والمراجعة الأسبوعية. كل شيء في صفحة واحدة سريعة، بواجهة عربية (RTL) افتراضياً مع تبديل كامل بين العربية والإنجليزية والفرنسية (RTL/LTR).

لا حسابات، لا سيرفرات، لا تتبّع — بياناتك تُخزَّن في `localStorage` على جهازك، ويمكنك تصديرها واستيرادها في أي وقت.

## 🚀 المزايا

| القسم | ما يفعله |
| --- | --- |
| **لوحة اليوم** | نتيجة يومية مركّبة (عبادات 40٪ · عادات 30٪ · مهام 20٪ · تركيز 10٪)، سلاسل الاستمرار، خريطة اليوم الزمنية، وأهم 3 مهام |
| **العبادات والمعتادات** | تتبّع الصلوات الخمس، أذكار، صدقة، رياضة، دراسة، نوم مبكر، وعدد صفحات القرآن |
| **المهام** | مصفوفة أيزنهاور بأربعة أرباع، تواريخ، ونجمة «أهم 3 مهام» |
| **الوقت والتركيز** | مؤقت بومودورو قابل للضبط (تركيز/استراحة قصيرة/طويلة/عدد الوحدات)، تسجيل الجلسات، وحظر الوقت اليومي |
| **الأهداف** | أهداف 90 يوماً لكل مجال مع 3 نتائج قابلة للقياس لكل هدف |
| **المراجعة** | مراجعة يومية (ما نجح/ما لم ينجح/أولويات الغد) + مراجعة أسبوعية مستقلة لكل أسبوع |
| **الإحصائيات** | رسم بياني لآخر 7 أيام + جدول تفصيلي + تصدير/استيراد JSON مشفّر |
| **اللغة** | تبديل كامل بين العربية والإنجليزية والفرنسية، مع حفظ الاختيار واحترام اتجاه النص |

## 🧱 التقنيات

- **HTML5 / CSS3 / JavaScript (ES2020)** — بلا أطر عمل، بلا أدوات بناء، ملف واحد.
- **CSS Variables + Grid/Flexbox** — نظام تصميم متسق يستجيب لكل المقاسات.
- **LocalStorage** — حفظ محلي كامل مع تصدير/استيراد احتياطي.
- **PWA** — `manifest.webmanifest` + Service Worker للعمل دون اتصال.
- **إتاحة** — تنقّل بلوحة المفاتيح، `aria-*`، احترام `prefers-reduced-motion`، ودعم كامل لاتجاهي RTL/LTR.

## 📁 هيكل المشروع

```text
oussama-daily-command-center/
├── index.html                # التطبيق كامل (تصميم + منطق)
├── 404.html                  # صفحة خطأ مخصصة
├── manifest.webmanifest      # بيانات PWA
├── sw.js                     # Service Worker (offline)
├── favicon.svg               # الأيقونة
├── assets/icons/             # أيقونات PNG + صورة OG
├── robots.txt · sitemap.xml  # تحسين محركات البحث
├── LICENSE · .gitignore      # MIT + إعدادات
└── .github/workflows/ci.yml  # التحقق التلقائي
```

## 🏁 التشغيل محلياً

لا يحتاج أي تثبيت:

```bash
git clone https://github.com/ettouktio/oussama-daily-command-center.git
cd oussama-daily-command-center
# افتح index.html في المتصفح مباشرة
```

أو شغّل خادماً محلياً بسيطاً (مستحسن لتفعيل Service Worker):

```bash
python3 -m http.server 8080
# ثم افتح http://localhost:8080
```

## 🔒 الخصوصية والأمان

- لا يوجد أي إرسال للبيانات إلى أي خادم — لا حسابات ولا تتبّع.
- **حماية بكلمة سر:** عند أول فتح تضبط كلمة سر، وتُشفَّر بياناتك بخوارزمية **AES-GCM-256** (مع اشتقاق المفتاح عبر **PBKDF2-SHA256**) داخل `localStorage` تحت المفتاح `dcc_v2` — لا تُخزَّن أي بيانات نصية مقروءة.
- يُطلب كلمة السر مع كل فتح للصفحة، مع زر **🔒 قفل** لإغلاق فوري.
- **نسخ احتياطي مشفّر:** زر **تصدير البيانات** ينزّل ملف `.enc.json` مشفّراً، يمكن استعادته على أي جهاز بنفس كلمة السر من شاشة القفل (ويقبل أيضاً النسخ القديمة غير المشفرة).
- صدّر نسخة احتياطية دورية واحتفظ بها في مكان آمن — فقدان كلمة السر يعني فقدان البيانات.

## 🤝 المساهمة

المساهمات مرحّب بها. اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) و[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) قبل فتح Pull Request.

## 🛡️ الأمان

للإبلاغ عن ثغرة، راجع [SECURITY.md](SECURITY.md).

## 📄 الترخيص

[MIT](LICENSE) © 2026 Oussama Ettoukti

🌐 [الموقع الشخصي للمطوّر](https://ettouktio.github.io/)

---

<p align="center"><sub>صُمِّم وبُني بعناية — <a href="https://github.com/ettouktio">@ettouktio</a></sub></p>
