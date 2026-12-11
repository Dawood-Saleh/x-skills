# x-fxembed

[English](README.en.md)

مهارة لـ Claude Code تقرأ محتوى منصة X (تويتر سابقًا) عبر واجهة FxEmbed المجانية، وتجهّز روابط تظهر معاينتها بشكل صحيح في ديسكورد وتيليجرام. تعمل للقراءة فقط، ولا تحتاج تسجيل دخول ولا مفتاح API.

## ماذا تقدّم

- قراءة تغريدة واحدة من رابطها، مع الاقتباسات والردود والاستطلاعات وملاحظات المجتمع.
- فك سلاسل التغريدات (الثريد) كاملة، وجلب الردود عليها.
- استخراج روابط الصور والفيديو والصور المتحركة مباشرة من أي تغريدة.
- عرض الملف الشخصي لأي حساب وآخر منشوراته ووسائطه ومقالاته.
- البحث في المنشورات والحسابات، وعرض الترندات.
- ترجمة التغريدة إلى لغة أخرى.
- بناء روابط معدّلة (fxtwitter.com و fixupx.com) لتظهر المعاينة كاملة عند مشاركتها في ديسكورد وتيليجرام، ومنها رابط العرض الفوري (Instant View) في تيليجرام.
- خلاصات RSS و Atom لأي حساب على X أو Bluesky.

## التثبيت

داخل Claude Code:

```
/plugin marketplace add EngDawood/x-fxembed
/plugin install dawood-skills@dawood-skills
```

أو انسخ المجلد `skills/x-fxembed` إلى مجلد المهارات لديك (`~/.claude/skills/`).

## الاستخدام

بعد التثبيت يكفي أن ترسل لـ Claude رابطًا من x.com أو twitter.com وتطلب ما تريد، مثل:

- "ماذا تقول هذه التغريدة؟"
- "افرد لي هذا الثريد كاملًا"
- "أعطني روابط الفيديو في هذا المنشور"
- "حوّل الرابط ليظهر بشكل صحيح في ديسكورد"

ويمكن أيضًا تشغيل السكربت المرفق مباشرة (Python 3، دون أي مكتبات إضافية):

```bash
S=skills/x-fxembed/scripts/fx.py
python3 -I $S status https://x.com/jack/status/20     # تغريدة واحدة
python3 -I $S thread 20                               # التغريدة مع الثريد
python3 -I $S conversation 20 --ranking recency       # الثريد مع الردود
python3 -I $S links https://x.com/user/status/123     # روابط الوسائط فقط
python3 -I $S profile @jack --about                   # الملف الشخصي
python3 -I $S statuses id:12 --count 20               # آخر المنشورات
python3 -I $S search "from:jack cloudflare" --feed top
python3 -I $S trends --count 10
```

الأوامر الأخرى: `media` و `followers` و `following` و `articles` و `reposts` و `quotes` و `search-users` و `typeahead`. للترجمة أضف `--lang ar`، وللصفحة التالية مرّر قيمة `cursor.bottom` من الرد السابق إلى `--cursor`.

## روابط المعاينة في ديسكورد وتيليجرام

غيّر النطاق فقط:

| الهدف | التعديل |
|---|---|
| رابط من twitter.com | `fxtwitter.com` |
| رابط من x.com | `fixupx.com` |
| ملف الصورة أو الفيديو مباشرة | البادئة `d.` |
| ترجمة التغريدة | أضف `/ar` أو `/en` في آخر الرابط |
| النص فقط | البادئة `t.` |
| العرض الفوري في تيليجرام | البادئة `i.` |

مثال: `https://x.com/u/status/1` يصبح `https://d.fixupx.com/u/status/1/photo/2`.

الجدول الكامل في [SKILL.md](skills/x-fxembed/SKILL.md).

## خلاصات RSS

```
https://fxtwitter.com/{handle}/feed.xml        # RSS
https://fxtwitter.com/{handle}/feed.atom.xml   # Atom
https://fxtwitter.com/{handle}/media.xml       # الوسائط فقط
```

## حدود المهارة

- للقراءة فقط: لا تنشر ولا تُعجب ولا ترسل رسائل، ولا ترى الحسابات المحمية.
- البحث غير مستقر في الواجهة، وقد يرجع نتيجة فارغة رغم وجود نتائج.
- الخدمة مجتمعية ولا علاقة لها بشركة X، وقد تتوقف إذا غيّرت X شيئًا من جهتها. حالة الخدمة: [status.fxtwitter.com](https://status.fxtwitter.com/).
- الحد الأقصى 1000 طلب في الدقيقة لكل عنوان IP.

## هيكل المستودع

```
.claude-plugin/          ملفات الإضافة والسوق
skills/x-fxembed/
  SKILL.md               تعليمات المهارة
  references/api.md      مرجع نقاط الواجهة وحقولها
  scripts/fx.py          أداة سطر أوامر للقراءة
```

## شكر

المهارة مبنية على مشروع [FxEmbed](https://github.com/FxEmbed/FxEmbed) ووثائقه في [docs.fxembed.com](https://docs.fxembed.com).
