# Clinic Site — إصدار v2 بلا صورة العقال

استبدلت صورة الأسنان القديمة التي يظهر فيها الرجل بغطاء الرأس في `card.html` و`معاينة-البطاقة.html` و`lite-dental.html` بصورة تشريح الأسنان الجديدة بلا غطاء. أبقيت تدفق Telegram والحفظ كما هما، وأضفت `?v=2` لتجاوز النسخة المخبأة. ملف الصورة المصدر `assets/dental-face-cutaway.jpg`؛ النسخ المستخدمة في HTML مضمّنة داخله.

## رفع موقع GitHub Pages
1. احفظ نسخة/Commit من المستودع أولاً.
2. فك ضغط `clinic-site-no-agal-v2.zip`، ثم ارفع **محتوياته مباشرةً** إلى جذر المستودع `clinic-site` مع استبدال الملفات القديمة ذات الأسماء نفسها؛ لا ترفع المجلد الحاوي ولا ملف ZIP وحده.
3. أبقِ GitHub Pages على `main` و`/(root)`. رابط الموقع: `https://clinickhyat.github.io/clinic-site/`.
4. بعد اكتمال النشر اختبر `https://clinickhyat.github.io/clinic-site/lite-dental.html?v=2` و`https://clinickhyat.github.io/clinic-site/card.html?v=2`.

لا يتضمن هذا الأرشيف SQL ولا مفاتيح أو أسراراً ولا `index.ts`.

## نشر `index.ts` منفصلاً في Supabase
الملف المنفصل موجود في `clinic-site-release/index.ts`. انشره كـ Edge Function باسم `telegram-bot` (في مشروع Supabase، لا في جذر GitHub Pages). اترك أسرار الخادم `SUPABASE_URL` و`SUPABASE_SERVICE_ROLE_KEY` و`PAGES_BASE_URL` في إعدادات Supabase، مع `PAGES_BASE_URL=https://clinickhyat.github.io/clinic-site`. لا تحذف إعدادات Supabase أو الأسرار عند تنظيف ملفات GitHub.

إذا كان زر Telegram محفوظاً كرابط مباشر قديم وليس عبر الدالة، أغلق الـMini App ثم أعد فتحه من زر البوت بعد نشر الموقع والدالة.
