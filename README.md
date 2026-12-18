# CDCE

تطبيق ويب (PWA) عربي RTL لفريق CDCE: صفحة واحدة `index.html` بتشتغل من GitHub Pages،
وservice worker بيخليها تفتح من غير نت، ونسخة أندرويد بتتبني بـCapacitor.

**English:** [README.en.md](README.en.md)

- رابط التشغيل: https://mohamed2820.github.io/CDCE/
- الـAPK: من تبويب **Actions** ← تشغيل **Build APK** (يدوي) ← الـartifact.

## إيه اللي جواه

| الملف | وظيفته |
|---|---|
| `index.html` | التطبيق كله: الواجهة والمنطق والستايل |
| `sw.js` | service worker: الصفحة نت-أولاً ونسخة محفوظة بدون نت، والمكتبات/الخطوط/الصور تتخزن وتتحدّث في الخلفية |
| `manifest.webmanifest` | بيانات التثبيت (اسم، أيقونات، ألوان) |
| `icon-192.png`, `icon-512.png` | الأيقونات |
| `.github/workflows/build-apk.yml` | يبني APK بـCapacitor (أندرويد) ويطلعه كـartifact |

## المتطلبات

- متصفح حديث على التليفون أو الكمبيوتر — مفيش بناء مطلوب للتشغيل على الويب
- لبناء الـAPK: Node 20 + JDK 17 (والتشغيل على GitHub Actions أسهل)

## التشغيل محليًا

```bash
python3 -m http.server 8080     # من جوه مجلد المشروع
# افتح http://localhost:8080
```

الـservice worker بيشتغل على https أو على localhost بس.

## بناء الـAPK

من GitHub: تبويب Actions ← **Build APK** ← Run workflow ← نزّل الـartifact.
الـworkflow بيعمل مشروع Capacitor، بيضيف أندرويد، وبيبني `app-debug.apk` اللي بيفتح
الرابط المستضاف.

## البيانات

التطبيق بيتكلم مع Supabase مباشرة من المتصفح بمفتاح **publishable** (ده مفتاح عام بطبيعته).
الأمان الحقيقي بيعتمد على سياسات RLS في مشروع Supabase نفسه — راجعها قبل أي استخدام حقيقي.

## الأمان والترخيص

- **مفيش أي مفتاح سري في الريبو.** المفتاح الموجود publishable ومقصود يكون عام. مفتاح
  `service_role` ممنوع يتحط هنا أو في أي ملف فرونت.
- **ملفات طُعم:** `.env.decoy` و`config/backup/*.decoy` فيها مفاتيح مزيفة من canarytokens.org،
  وأي حد يستخدمها بيوصل إنذار بالـIP والوقت.
- **فحص أسرار تلقائي** بـgitleaks على كل push، وDependabot بيتابع الـactions.
- **2FA على حساب جيت هاب لازم يفضل شغال** — الصفحة منشورة على GitHub Pages باسم الحساب.
- **الترخيص:** ملكي، كل الحقوق محفوظة — [LICENSE](LICENSE).
