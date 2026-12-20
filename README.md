# Clinic Site — حزمة GitHub Pages

إصدار النشر v2: أُزيلت صورة الأسنان القديمة ذات غطاء الرأس من المعاينة واستُبدلت بصورة التشريح الجديدة.

هذه الحزمة جاهزة لاستضافة الصفحات الثابتة لمستودع `clinic-site`. ملفات HTML تستخدم UTF-8. ملف Edge Function `index.ts` يُسلَّم منفصلاً ولا يوضع في GitHub Pages.

## محتويات الرفع

- `index.html` — صفحة البدء والفهرس، وتوضح رابط المشروع الصحيح.
- `miniapp.html`, `card.html` — واجهات Telegram المحمية؛ فتحها خارج Telegram لا يكشف بيانات مريض.
- `doctor.html` — غلاف لوحة الطبيب الثابت؛ يتطلب تسجيل الدخول قبل قراءة أي سجل، ويجلب البيانات من Supabase عبر API. وضعناه على Pages لأن رابط Edge كان يُرجع HTML بنوع `text/plain`.
- `p3d-*.html` — النماذج الثلاثية الأبعاد العشرة.
- `lite-*.html` — المعاينات الخفيفة العشر.
- `demo.html`, `diagnostics.html` — عرض صناعي وفاحص تقني.
- صفحات المعاينة، بينها `معاينة-التقرير-الاحترافي.html` — نموذج تصميم فقط ببيانات اصطناعية.
- `robots.txt` وملفا القراءة.

لا تتضمن الحزمة قاعدة SQL ولا مفاتيح أو أسراراً. لا ترفع أي ملف `.sql` أو مفاتيح Supabase أو توكن Telegram إلى المستودع العام.

## الرفع إلى المستودع

1. فك ضغط `clinic-site-no-agal-v2.zip`.
2. ارفع **محتويات الأرشيف نفسها** إلى جذر المستودع `clinic-site` (لا ترفع المجلد الحاوي ولا ملف ZIP فقط). اقبل استبدال الملفات التي تحمل الأسماء نفسها.
3. أنشئ Commit. لا تحذف الملفات القديمة قبل حفظ نسخة/Commit للرجوع؛ لا حاجة إلى حذف أي ملف قبل أن تصبح هذه الحزمة كاملة.
4. في GitHub: **Settings → Pages → Deploy from a branch → main → /(root)**.
5. افتح الرابط الصحيح للمستودع: `https://clinickhyat.github.io/clinic-site/`.

`https://clinickhyat.github.io/` وحده ليس رابط هذا المستودع؛ هو جذر حساب GitHub Pages وقد يعيد 404. تأكد من وجود `/clinic-site/`.

## الربط مع Supabase

اضبط سر Pages على:

```text
PAGES_BASE_URL=https://clinickhyat.github.io/clinic-site
```

بلا شرطة أخيرة، ثم انشر Edge Function من الملف المنفصل `index.ts` على اسم الدالة `telegram-bot`. لا ترفع `index.ts` إلى GitHub Pages.

في المصدر الجديد، صفحة الطبيب تُرسل برأس `Content-Type: text/html; charset=utf-8` و`X-Content-Type-Options: nosniff`؛ نشر هذا التحديث هو إصلاح عرض HTML الخام والعربية غير المقروءة في رابط Supabase. تعديل GitHub وحده لا يغير Edge Function المنشورة.

## اختبار بعد النشر

- `https://clinickhyat.github.io/clinic-site/` — فهرس الصفحات.
- `https://clinickhyat.github.io/clinic-site/معاينة-التقرير-الاحترافي.html` — تصميم التقرير التجريبي (لا بيانات حقيقية، ولا إرسال).
- `https://clinickhyat.github.io/clinic-site/p3d-heart.html` — فحص النموذج في المتصفح.
- `https://clinickhyat.github.io/clinic-site/diagnostics.html?model=heart` — فحص الصفحة وWebGL؛ تفويض Telegram لا يُختبر إلا بفتح زر التشخيص من Telegram.
- `https://clinickhyat.github.io/clinic-site/miniapp.html` خارج Telegram — يجب أن تعرض بوابة تطلب فتح Mini App من البوت.
- بعد رفع `doctor.html` ونشر `index.ts`، زر التقرير في Telegram يفتح لوحة تسجيل الدخول على Pages. وبعد الدخول يُعرض التقرير الاحترافي للمعاينة المطلوبة؛ يمكن إغلاقه والعودة للقائمة، وطباعة/تنزيل HTML محلياً. طلب `?page=doctor` القديم يعيد توجيهاً إلى `doctor.html`. لا يُرسل التقرير أو الفرضيات للمريض.

الفحوص الآلية والمحلية لا تثبت عمل Telegram الحقيقي أو تسجيل الدخول أو إرسال الرسائل. يلزم اختبار أخير من حساب الطبيب والمريض التجريبيين داخل Telegram بعد النشر، دون بيانات مرضى حقيقية.
