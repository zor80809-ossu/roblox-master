---
name: roblox-master
description: Master merged Roblox Studio skill — router over 314 merged Roblox/Luau agent skills (brain, RoDesigner, Sypho, scenario, flatbedj, suite, mcppro, StudUI, roblox-ai and more). Use for EVERY Roblox map/game/UI/animation/VFX task; read the matching section in references/all-skills-merged.md via references/INDEX.md before building.
---

# Roblox Master — المهارة الموحدة

ملف واحد يجمع **314 مهارة Roblox فريدة** مدموجة نصيًا بالكامل في
`references/all-skills-merged.md` (3.4MB) مع فهرس `references/INDEX.md`.
لا توجد 1000 مهارة Roblox مشهورة مميزة على الإنترنت — العدد الحقيقي الموثق هنا 314
(134 أصلية + 180 من 15 حزمة مرخصة إضافية وافق تميم على دمجها 2026-12-24
رغم تحذير الأمان، نصوص فقط دون تشغيل أي سكربت، وحُذفت 14 مكررة).

## طريقة الاستخدام (إلزامية)
1. قبل أي ماب/لعبة/UI/HUD/أيقونة/VFX/أنيميشن: استخدم مهارة `roblox-ai`
   (مراجع بصرية، تصميم أصلي لا نسخ 1:1) وقل لتميم: «استخدمت هاذي المهاره يا تميم».
2. افتح `references/INDEX.md`، حدّد المهارات المطابقة للمهمة (UI→rodesigner-ui-mobile
   + brain-roblox-ui + studui، بيانات→brain-roblox-data + suite-datastores،
   شبكة/أمان→brain-networking/security، أنيميشن→character-motion + brain-animation-vfx،
   NPC→bots-npcs + npc-ai، أداء→brain-performance، عالم→brain-building + scenario-environment).
3. اقرأ أقسامها كاملة في `references/all-skills-merged.md` (ابحث عن `## [اسم-المجلد]`)
   وطبّقها؛ عند التعارض قدّم قواعد تميم الثابتة تحت، ثم الأحدث تاريخًا.
4. التراخيص/النسبة: كل قسم منسوب لمجلد مصدره (انظر `ATTRIBUTION.md`)،
   وملفات الترخيص المتوفرة في `licences/`. flatbedj بدون ترخيص واضح — مرجع فقط.

## قواعد تميم الثابتة (فوق كل المهارات)
- أنيميشن R6: pose عبر `joint.C0 = baseC0 * pose` وTransform identity، وحذف
  Animator + Animate من كل الريغات (bind + ChildAdded + prune دوري) — ينجو من
  Animator الحقيقي في Roblox، واختبار المحرر وحده لا يثبت اللايف.
- تدقيق قبل التسليم: overlapping/intertwined/floating/misplaced = 0، BillboardGui = 0
  (لا نصوص عائمة فوق الرؤوس)، أبواب غير مسدودة.
- UI جوال صغير نظيف كامل على الشاشة، بعيد عن زر القفز، أزرار لمس كبيرة،
  لا أزرار جوال على PC ولا تلميحات كيبورد على الجوال، ولا HUD أثناء مشاهد التحميل.
- كل مرحلة/عدو/بوس/قدرة/عالم مميز بصريًا بلا تكرار، موديلات مفصلة لا بسيطة،
  كل NPC/عدو/بوس له أنيميشنه الخاص، NPCs في أماكن مقصودة منظمة.
- كود: سلطة سيرفر وتحقق من كل Remote + حد سرعة، DataStore بـpcall/UpdateAsync،
  عدّ locals الكلاينت والبقاء بعيدًا عن حد Luau 200 (تجميع الحالة في tables).
- أداء جوال: StreamingEnabled للعوالم الكبيرة، زخرفة بلا collision/query/shadow،
  قياس قبل التحسين، سقف VFX/جسيمات.
- سير العمل: فحص session_info، تحرير في edit mode فقط، إيقاف Play قبل التحرير،
  حفظ مصدر كامل خارج المكان، Play-test وقراءة Output قبل ادعاء النجاح،
  التصريح بما هو غير محفوظ/غير منشور، وعدم النشر عن تميم إلا بطلبه.
- لا تطلب/تستخدم توكن أو مفتاح أو رابط MCP من الشات أبدًا — بطاقة Connect الآمنة فقط.

## الحزم المصدر المدمجة (314)
brain-roblox (TabooHarmony، 23) · rodesigner (27) · sypho (18) · suite/nonlooped (17) ·
scenario-labs (14) · flatbedj (19، مرجع فقط) · agent/m4bwav (5) · mcppro (4) ·
bestpractices (1) · studui (1) · roblox-ai (1) · ro-engineer (1) ·
rustudio_roblox_building (1) · roblox-in-this-town (1) · video-to-roblox-mocap (1)

## حزم إضافية دُمجت 2026-12-24 بموافقة تميم (180)
EL4CTEO (23) · AshExplained (40) · Bloxills (29) · mortvyyded (16) ·
xSymbiose (13) · flupod (11) · luumenlabs (9) · gamedev-skills Roblox (8) ·
zriptic (6) · Intelfy (4) · pilatreanakin (3) · MSayib (1) · AZ-sort (1) ·
Roblox الرسمية (1) · roblox-optimum (15 بعد حذف 14 مكررة من 29).
Tinchisop بلا ترخيص وأغلبه نسخ مكررة — لم يُنسخ. أي رقم ألف سيكون تزويرًا.
