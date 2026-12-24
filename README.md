# Roblox Master — المهارة الموحدة 🎮

مهارة واحدة مدموجة تجمع **314 مهارة Roblox Studio / Luau** لأدوات الذكاء الاصطناعي
(Claude وغيره)، مع فهرس كامل وقواعد بناء ثابتة للجوال.

One merged agent skill combining **314 Roblox Studio / Luau skills** for AI coding
agents (Claude and others), with a full index and mobile-first build rules.

> العدد الحقيقي الموثّق 314 مهارة فريدة — لا توجد 1000 مهارة Roblox مشهورة
> مميزة على الإنترنت، وعدّ النسخ المكررة سيكون تزويرًا.
> The honest, verified count is 314 unique skills — there are not 1,000 distinct
> famous Roblox skills online, and counting duplicates would be fake.

## المحتويات / Contents

| الملف | الوصف |
|---|---|
| [`SKILL.md`](SKILL.md) | المهارة الرئيسية: قواعد ثابتة + توجيه لأي قسم تقرأه حسب المهمة |
| [`references/INDEX.md`](references/INDEX.md) | فهرس الـ314 مهارة كلها بالوصف والمصدر |
| [`references/all-skills-merged.md`](references/all-skills-merged.md) | النص الكامل المدموج (44,729 سطر، ~3.4MB) |
| [`ATTRIBUTION.md`](ATTRIBUTION.md) | الحزم المصدر وعدد مهارات كل حزمة |
| [`licences/`](licences/) | ملفات الترخيص المتوفرة + ملاحظات إعادة النشر |

## طريقة الاستخدام / How to use

1. انسخ هذا المجلد إلى مجلد مهارات وكيلك (مثال: `~/.claude/skills/roblox-master/`
   أو `~/workspace/custom-skills/roblox-master/`).
2. قبل أي مهمة Roblox: افتح `references/INDEX.md` وحدّد المهارات المطابقة
   (واجهة، بيانات، شبكة، أنيميشن، NPC، أداء، عالم...).
3. اقرأ أقسامها كاملة في `references/all-skills-merged.md`
   (ابحث عن `## [اسم-المجلد]`) وطبّقها.
4. عند التعارض: قواعد `SKILL.md` الثابتة أولًا، ثم الأحدث تاريخًا.

Copy this folder into your agent's skills directory, find the matching skills in
`references/INDEX.md`, read their full sections in
`references/all-skills-merged.md`, and apply them. On conflict, the standing
rules in `SKILL.md` win.

## قواعد ثابتة باختصار / Standing rules (summary)

- أنيميشن R6 عبر `joint.C0 = baseC0 * pose` مع حذف Animator/Animate —
  ينجو من Animator الحقيقي في Roblox الحي.
- تدقيق قبل التسليم: تداخل/أجزاء عائمة = 0، BillboardGui = 0.
- واجهة جوال نظيفة كاملة على الشاشة، لا HUD أثناء مشاهد التحميل.
- سلطة سيرفر وتحقق من كل Remote، DataStore بـpcall/UpdateAsync.
- كل مرحلة/عدو/بوس/قدرة مميز بصريًا بلا تكرار.

## التراخيص / Licences

هذا التجميع يضم نصوصًا من حزم طرف ثالث كثيرة؛ كل قسم منسوب لمصدره.
بعض الحزم بلا ترخيص واضح (مثل flatbedj) وهي **مرجع فقط** — قبل النشر العلني
راجع [`licences/README.md`](licences/README.md) و[`ATTRIBUTION.md`](ATTRIBUTION.md)،
وفكّر في مستودع خاص أو حذف الأقسام غير المرخّصة.

This bundle contains text from many third-party packs, each section attributed
to its source. Some packs have no clear licence (e.g. flatbedj) and are
**reference only** — before publishing publicly, read
[`licences/README.md`](licences/README.md) and consider a private repo or
removing unlicensed sections.

## الحالة / Status

- جُمع ودُمج: 2026-12-24 · 314 مهارة · 44,729 سطرًا
- نصوص فقط — لم يُشغَّل أي سكربت تثبيت من الحزم المصدر.
