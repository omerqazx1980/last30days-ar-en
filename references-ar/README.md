<!--
المؤلف الأصلي: Matt Van Horn (mvanhorn)
المستودع الأصلي: https://github.com/mvanhorn/last30days-skill
الرخصة: MIT
هذه ترجمة مجتمعية غير تابعة للمؤلف ولا معتمدة منه.
-->

# فهرس المراجع — مهارة last30days

المراجع الأصلية كلها في `skills/last30days/references/` في المستودع الأصلي: https://github.com/mvanhorn/last30days-skill/tree/main/skills/last30days/references

ترجمنا ثلاثة منها كاملة في هذا المجلد (`references-ar/`)، والباقي تجد أدناه وصف كل ملف منها مع رابط أصله.

## المترجمة كاملة في هذا المستودع

| الملف المترجم | الأصل | ماذا يحتوي |
|---|---|---|
| `setup-wizard.md` | [setup-wizard.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/setup-wizard.md) | معالج إعداد التشغيل الأول: التدفق النمطي (Claude Code) وتدفق النثر غير النمطي وتدفق Grok Bot، وعرض ScrapeCreators، ودليل الإعداد اليدوي الكامل، ومدخل إصلاح المصادر. |
| `research-runbook.md` | [research-runbook.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/research-runbook.md) | دليل تشغيل بحث الموضوع: تحليل النية، وفحص فخاخ الكلمات المفتاحية (الخطوة 0.45)، وحل المعرّفات والمجتمعات (الخطوتان 0.5 و0.55)، وخطة الاستعلام JSON (الخطوة 0.75)، وتنفيذ المحرك، ومكملات WebSearch، وملحق النتائج. |
| `runtime.md` | [runtime.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/runtime.md) | التشغيل والإعدادات: فحص النسخة القديمة، وتمهيد Python 3.12+، وبوابة الإصدار، وحل دليل الحفظ، وإعدادات الخلفية المستضافة والوكيل. |

## باقي المراجع (غير مترجمة — الوصف + رابط الأصل)

| الملف | ماذا يحتوي | رابط الأصل |
|---|---|---|
| `agent-mode.md` | وضع الوكيل (`--agent`) وJSON القابل للقراءة آلياً: تخطي الأسئلة والانتظار، وتنسيق تقرير الوكيل، وملفات JSON (`agent` و`raw`). | [agent-mode.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/agent-mode.md) |
| `category-peers.md` | توسيع أقران الفئة: جدول الفئات المعياري (توليد صور/فيديو/موسيقى بالذكاء الاصطناعي، وكلاء برمجة، SaaS، أسواق تنبؤ، كريبتو...) مع subreddits النظيرة وقاعدة الدمج وسقف 10. | [category-peers.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/category-peers.md) |
| `comparison.md` | بحث المقارنة وتوليفها ("X vs Y"): تنفيذ المحرك المتوازي لكل كيان، وخطة المنافسين، وقالب المخرجات (Quick Verdict وHead-to-Head وThe Bottom Line). | [comparison.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/comparison.md) |
| `competitors.md` | بحث المنافسين (`--competitors`): اكتشاف الأقران تلقائياً (افتراضياً 2)، وبروتوكول الأربع خطوات مع WebSearch، والبديل دون بحث ويب. | [competitors.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/competitors.md) |
| `discovery.md` | الاكتشاف والرائج: بروتوكول المضيف ثلاثي الأوامر (nominate ثم judgments ثم finalize)، والرائج العام مقابل رائج النطاق، وكتابة الزوايا. | [discovery.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/discovery.md) |
| `followups.md` | المتابعات وكتابة الموجهات: الرد على أسئلة حول بحث موجود، والتعمق، وكتابة موجه واحد مثالي، وضبط مستوى المرح (FUN_LEVEL). | [followups.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/followups.md) |
| `grok-bot-x.md` | مسارات X في Grok Bot: أدوات X المدمجة مقابل موصّل X، واستدعاءات topic/from/mention/related، وصيغة ظرف المنشورات وحدوده. | [grok-bot-x.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/grok-bot-x.md) |
| `hiring-signals.md` | إشارات التوظيف: قراءة `## Jobs Digest` و`## Hiring Signals`، وقسم "Jobs Page Secret Signals" ومتى يُكتب ومتى يُحذف. | [hiring-signals.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/hiring-signals.md) |
| `library-queue.md` | المكتبة والخلاصة وقائمة المواضيع: المسارات السريعة دون اتصال لبحث المكتبة (FTS5) وتوليد الخلاصة (index.html وfeed.xml) وإدارة القائمة. | [library-queue.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/library-queue.md) |
| `opencode-browse-lane.md` | مسار تصفح OpenCode: جمع منشورات X وسلاسل Reddit عبر متصفح المستخدم المتصل (browse MCP) بأسلوب قراءة فقط، وقواعد الخصوصية. | [opencode-browse-lane.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/opencode-browse-lane.md) |
| `patent-signals.md` | إشارات البراءات: قراءة `## Patent Digest` من USPTO — أعداد التقديمات والمنح، وأسماء "filed as"، والمنشورات الأمريكية الأولى، وتفاصيل الإدخالات. | [patent-signals.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/patent-signals.md) |
| `recommendations.md` | التوصيات: الترتيب بأوزان الإشارة (شهادة ممارس 5، وتحول خبير 4، وادعاء قابل للقياس 4...) بدلاً من عدّ الذكر، وفصل "ما يوجد" عن "ما يُوصى به". | [recommendations.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/recommendations.md) |
| `reddit-session.md` | عرض جلسة Reddit: سؤال الموافقة المنفصل لقراءة كوكيز `reddit_session`، ونص السؤال الحرفي، وتشغيل الإجابة بنعم/لا. | [reddit-session.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/reddit-session.md) |
| `save-html-brief.md` | حفظ موجز HTML قابل للمشاركة: وضعا HTML كقطعة رئيسية أو نسخة إضافية، وتوليد الملف المحلي والتسليم الموجز، وقواعد النشر الصريح. | [save-html-brief.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/save-html-brief.md) |
| `synthesis.md` | توليف البحث: استراتيجية المجموعات أولاً (cluster-first)، وتوجيه سجل الجمهور، وقواعد إزالة الغموض والاقتباس والتعامل مع الأدلة الرفيعة. | [synthesis.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/synthesis.md) |

**ملاحظة:** القاعدة الأساسية للمهارة (SKILL.md) وتوجيه المراجع فيها هي المرجع المعياري؛ وعند تعارض أي وصف هنا مع الملف الأصلي، فالأصل هو الحكم.
