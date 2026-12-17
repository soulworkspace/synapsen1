# سينابس · Synapse (senapsen1)

منصة حاضنة ومسرّعة المشاريع المبتكرة — الأغواط (75 كم من حاسي الرمل).
Laravel 12 · Inertia v2 · React 19 · TypeScript · Tailwind v4 · Lucide.

## التشغيل

```bash
composer install
npm install
cp .env.example .env        # APP_LOCALE=ar, APP_TIMEZONE=Africa/Algiers
php artisan key:generate
php artisan migrate --seed  # SQLite افتراضياً
npm run build               # أو npm run dev أثناء التطوير
php artisan serve
```

## حسابات تجريبية (البذور)

| الدور | البريد |
|---|---|
| مدير | admin@senapsen1.dz |
| مرشد | mentor@senapsen1.dz |
| مشارك | participant@senapsen1.dz |

كلمة المرور معرّفة في `database/seeders/DatabaseSeeder.php`. تظهر أزرار الدخول السريع في صفحة الدخول في البيئة المحلية فقط (`APP_ENV=local`).

## البنية

- **الأدوار (RBAC):** وسيط `role:admin|mentor|participant` + `ProjectPolicy` (المشارك مالك مشروعه، المرشد للمشاريع المسندة إليه فقط، المدير على الكل).
- **الملفات:** على قرص `local` الخاص وتُنزّل عبر `FileController` بعد التحقق من الصلاحية.
- **الإشعارات:** قاعدة البيانات + بريد عند تغيّر حالة الطلب (`MAIL_MAILER=log` افتراضياً — اضبط SMTP للإنتاج).
- **اللغات:** عربي (RTL) / فرنسي / إنجليزي — القاموس في `resources/js/lib/i18n.ts`، والنصوص القانونية في `resources/js/lib/legal.ts`.
- **التصدير:** CSV (UTF-8 مع BOM لـ Excel)، وتقرير قابل للطباعة يُحفظ PDF من نافذة الطباعة في المتصفح (بلا مكتبات ثقيلة).
- **المرجعية القانونية:** المرسوم التنفيذي 20-254 (العلامات)، القرار 1275 (طلبة جامعة عمار ثليجي)، القانون 22-23، INAPI، CNRC، ASF/NESDA.

## الاختبارات

```bash
php artisan test
```

## الذكاء الاصطناعي (Google Gemini)

1. ادخل كمدير ← **إعدادات Gemini** (`/admin/ai/settings`) والصق مفتاح Gemini API (من Google AI Studio)، ثم «اختبار الاتصال».
2. فعّل/عطّل كل مساعد على حدة وحدّد السقف اليومي لكل مستخدم.

| المساعد | المكان | الوظيفة |
|---|---|---|
| مساعد حامل المشروع | `/participant/assistant` | محادثة متدفقة (SSE) تعرف ملف المشروع تلقائياً، ذاكرة بالتلخيص المتدحرج بعد 15 رسالة، تحويل الرد إلى مهام في خارطة الطريق |
| مساعد التقييم | صفحة المشروع لدى المرشد/المدير | SWOT، درجات مقترحة مبررة، 5 أسئلة مقابلة، يقرأ ملف العرض إن كان PDF |
| رادار المستجدات | `/admin/ai/radar` | محادثة مع Google Search grounding ومصادر، حفظ الرد كتقرير |
| استوديو المحتوى | `/admin/ai/studio` | توليد تدوينة (مع SEO) أو فعالية كاملة، ترجمة، تعديل، ثم نشر كخبر أو إنشاء ورشة |

- **الأمان:** المفتاح مشفّر بـ `APP_KEY` في جدول `ai_settings` ولا يُرسل إلى المتصفح؛ كل الطلبات عبر `app/Services/Gemini/GeminiService.php`.
- **الجداول المستقلة:** `ai_settings`، `ai_conversations`، `ai_messages`، `ai_generated_drafts`.
- **تنبيه:** أي تغيير لـ `APP_KEY` يجعل المفتاح المحفوظ غير قابل للقراءة؛ تعتبره المنصة «غير مُعدّ» (دون أعطال) فأعد إدخاله.
- عند استعمال `php artisan serve` تأكد أن الخادم يسمح بالاستجابة المتدفقة (يعمل افتراضياً)؛ خلف Nginx الترويسة `X-Accel-Buffering: no` مضافة.
# synapsen1
# synapsen1
