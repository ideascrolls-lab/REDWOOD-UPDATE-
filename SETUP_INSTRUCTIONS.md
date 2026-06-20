# دليل الإعداد — Redwood Books (بنية Novalus + بيانات الكتب)

هذا المشروع هو نتيجة دمج: **هيكل/كود Novalus** (الذي تأكدت أنه يعمل وتمت الموافقة عليه)
+ **بيانات ومحتوى Redwood Books** (16 كتابًا بكل تفاصيلها).

⚠️ **مهم جدًا:** هذا المشروع لا يستخدم قاعدة بيانات Novalus الحقيقية ولا قاعدة بيانات
Redwood Books القديمة. يجب إنشاء مشروع Supabase **جديد ومنفصل** خاص بهذا المتجر،
لتجنّب خلط بيانات المتجرين في قاعدة واحدة.

---

## الخطوة 1: إنشاء مشروع Supabase جديد

1. اذهب إلى https://supabase.com/dashboard
2. اضغط **New Project**
3. اختر اسمًا واضحًا، مثل: `redwoodbooks-store`
4. اختر كلمة مرور قاعدة بيانات قوية واحفظها في مكان آمن
5. اختر منطقة قريبة من Wichita, KS (مثلاً `us-east-1` أو الأقرب جغرافيًا)
6. انتظر حتى يكتمل إنشاء المشروع (يأخذ 1-2 دقيقة)

---

## الخطوة 2: جلب بيانات الاتصال (API Keys)

من داخل لوحة تحكم مشروعك الجديد:

1. اذهب إلى **Project Settings → API**
2. ستجد:
   - **Project URL** → مثل `https://xxxxxxxxxxxxx.supabase.co`
   - **Project ID** → الجزء `xxxxxxxxxxxxx` من الرابط أعلاه
   - **anon / publishable key** → مفتاح طويل يبدأ بـ `eyJ...`
   - **service_role key** (تحت "Project API keys"، قد تحتاج الضغط على "Reveal") —
     ⚠️ هذا مفتاح سري بصلاحيات كاملة، لا تشاركه أو تضعه في كود الواجهة (frontend)

---

## الخطوة 3: تعديل ملف `.env`

افتح ملف `.env` في جذر المشروع، واستبدل القيم النائبة بالقيم الحقيقية من الخطوة 2:

```env
SUPABASE_PROJECT_ID=xxxxxxxxxxxxx
SUPABASE_PUBLISHABLE_KEY=eyJ...المفتاح_العام...
SUPABASE_URL=https://xxxxxxxxxxxxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...المفتاح_السري_الكامل...

VITE_SUPABASE_PROJECT_ID=xxxxxxxxxxxxx
VITE_SUPABASE_PUBLISHABLE_KEY=eyJ...المفتاح_العام...
VITE_SUPABASE_URL=https://xxxxxxxxxxxxx.supabase.co
```

(لاحظ: `SUPABASE_SERVICE_ROLE_KEY` ليس له نسخة بادئة `VITE_` عمدًا — لأنه يُستخدم
فقط في كود الخادم (server functions) ويجب ألا يصل إلى المتصفح أبدًا.)

---

## الخطوة 4: تطبيق ملفات Migration (بناء الجداول وتعبئة البيانات)

ملفات الـmigration موجودة في `supabase/migrations/` بالترتيب الصحيح:

| الترتيب | الملف | الوظيفة |
|---|---|---|
| 1 | `20260523150456_...sql` | الجداول الأساسية لـNovalus (products, orders, إلخ) — من القالب الأصلي |
| 2 | (ملفات لاحقة من القالب الأصلي) | باقي إعدادات novalus الأساسية |
| 3 | `20260620000001_add_book_fields_to_products.sql` | **يضيف حقول الكتب** (isbn, author, pages, binding...) |
| 4 | `20260620000002_seed_redwood_products.sql` | **يُدخل 16 كتابًا** بكل تفاصيلها وصورها |
| 5 | `20260620000003_fix_country_currency_defaults.sql` | يصحح بلد/عملة الطلبات الافتراضية لأمريكا |

### طريقة التطبيق (اختر واحدة):

**الطريقة أ — عبر Supabase CLI (إن كانت مثبتة لديك):**
```bash
supabase link --project-ref xxxxxxxxxxxxx
supabase db push
```

**الطريقة ب — عبر SQL Editor في لوحة Supabase (أسهل، لا تحتاج CLI):**
1. اذهب إلى **SQL Editor** في لوحة تحكم مشروعك
2. افتح كل ملف من ملفات `supabase/migrations/*.sql` بالترتيب أعلاه
3. انسخ محتواه بالكامل، الصقه في SQL Editor، واضغط **Run**
4. كرر لكل ملف بالترتيب (1 ثم 2 ثم 3 ثم 4 ثم 5)

⚠️ **يجب تطبيق الملفات بالترتيب الزمني لاسمها** (الجزء الرقمي في بداية اسم الملف)
لأن كل ملف لاحق يعتمد على وجود الجداول/الأعمدة من الملفات السابقة.

---

## الخطوة 5: التحقق من نجاح التطبيق

في SQL Editor، نفّذ:
```sql
SELECT handle, title, author, isbn, price FROM products LIMIT 20;
```
يجب أن تظهر 16 صفًا (16 كتابًا) ببياناتهم الصحيحة.

```sql
SELECT COUNT(*) FROM product_images;
```
يجب أن تظهر القيمة `73` (إجمالي عدد الصور لكل الكتب).

---

## الخطوة 6: استبدال الصور الوهمية (مهم جدًا قبل النشر)

في `src/routes/__root.tsx`، يوجد تعليق `// TODO:` فوق سطرين (`og:image` و `twitter:image`)
يشيران حاليًا لصورة معاينة خاصة بمتجر Novalus. يجب استبدالهما بلقطة شاشة حقيقية
من متجر Redwood Books قبل النشر النهائي.

---

## الخطوة 7: التشغيل المحلي للتأكد

```bash
bun install
bun run dev
```

افتح المتصفح على الرابط المعروض، وتحقق من:
- ظهور المنتجات في `/shop`
- فتح صفحة منتج فردي مثل `/products/asada-...` بدون أخطاء
- عمل `/sitemap.xml` ويعرض كل 16 منتجًا
- عمل `/api/public/feed.csv` ويعرض كل الحقول المطلوبة لـ Google Merchant Center

---

## ملخص أهم الإصلاحات التي تمت في هذا الدمج

1. **إصلاح خلل `www.`** — الموقع القديم كان يبني روابطه بـ`www.redwoodbooks.store`
   بينما النطاق الفعلي بدون `www.` — هذا التناقض كان يسبب رفض روابط GMC (404).
2. **إصلاح تناقض بلد الشحن** — JSON-LD كان يحتوي `addressCountry: "GB"` (بريطانيا)
   بينما المتجر أمريكي بعملة USD — تناقض يرفضه GMC فورًا.
3. **إصلاح حقل `g:author`** — كان يحتوي اسم الناشر بدل اسم المؤلف الحقيقي في كل
   الكتب الـ16 على الموقع الحي القديم.
4. **توسيع قاعدة البيانات** لتشمل: isbn, gtin, author, binding, pages, language,
   publisher, category, collection, product_type, google_category, shipping_policy,
   return_policy, seo_title/description, short_description.
5. **توحيد العملة والبلد** في كل الموقع (USD / United States) بدل المزيج
   السابق (بعض الصفحات GBP/UK، أخرى USD/US).
