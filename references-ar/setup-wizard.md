<!--
المؤلف الأصلي: Matt Van Horn (mvanhorn)
المستودع الأصلي: https://github.com/mvanhorn/last30days-skill
الرخصة: MIT
هذه ترجمة مجتمعية غير تابعة للمؤلف ولا معتمدة منه.
الملف الأصلي: skills/last30days/references/setup-wizard.md
ملاحظة: نصوص الأسئلة الإنجليزية الواردة بين علامتي اقتباس هي النصوص الحرفية المطلوبة في الأصل؛ الترجمة العربية بجانبها للفهم فقط.
-->

# الإعداد للتشغيل الأول وإصلاح المصادر

اقرأ هذا الملف عندما ينطبق إما بوابة الإعداد الجذرية أو بوابة الإصلاح. وبالنسبة لإعداد التشغيل الأول، اتبع الخطوة 0 أدناه. وبعد التأهيل، استأنف مسار الطلب الأصلي، بما فيه الاكتشاف؛ ولا تستبدله ببحث موضوع عادي.

**مدخل الإصلاح (بما فيه عندما يكون `SETUP_COMPLETE=true`):** بالنسبة لإصلاح مطلوب أو لوصفة طبيب (doctor) خاصة بالمضيف، اذهب مباشرة إلى القسم الفرعي المعمول به في **دليل الإعداد اليدوي** أدناه. وتخطَّ الخطوة 0 وترحيبها وعروضها وموجهات مستويات المصادر ومنتقي الموضوع. وينطبق ذيل الإكمال في دليل الإعداد اليدوي على التأهيل فقط: وأثناء الإصلاح، لا تكتب `SETUP_COMPLETE=true`، ولا تبدأ البحث ما لم يُطلب. وارجع إلى الطلب الأصلي بعد الإصلاح المصرّح به أو إرشاد الإصلاح.

ونفّذ فقط الإصلاح المصرّح به. وقراءة هذا الدليل أو وصفة طبيب لا تصرّح بالتثبيت أو إطلاق المتصفح أو قراءة الكوكيز أو كتابة الإعدادات. ويتطلب الوصول إلى المتصفح موافقة صريحة على كوكيز المتصفح. والتفويض الحالي يبقى سارياً؛ والرفض أو التخطي أو عدم الإجابة ليس موافقة. وفي مضيف `LAST30DAYS_HOST=grok-bot`، استخدم فقط **X في Grok Bot (إصلاح)** لـ X؛ ولا تقرأ أبداً جلسة متصفح ولا تستخدم إصلاح Linux / Mac mini. وحافظ على استثناء MacBook، وتسليم تسجيل الدخول البشري، وقواعد التوقف عند الحظر/التحدي/تقييد المعدل في القسم الفرعي المعمول به.

## الخطوة 0: معالج إعداد التشغيل الأول

**حرج: نفّذ الخطوة 0 دائماً قبل الخطوة 1 (بحث الموضوع في دليل تشغيل البحث)، حتى عندما يوفّر المستخدم موضوعاً.** فإذا كتب المستخدم `/last30days Mercer Island`، فاحتفظ بذلك الموضوع أثناء التعامل مع اختيار التشغيل الأول. وقد يسأل المعالج عن موافقة كوكيز المتصفح، لكن رفض X أو تخطيه يجب ألا يوقف البحث المطلوب أبداً.

**تجاوز استمرار البحث (يسود على كل خطوة تأهيل اختيارية أدناه):** عندما يتضمن الاستدعاء موضوعاً أصلاً ويرفض المستخدم الوصول إلى X/كوكيز المتصفح داخل الإعداد التلقائي، شغّل مسار الإعداد الخالي من الكوكيز، ثم ابحث فوراً في ذلك الموضوع بالمصادر المتاحة. وعندما يختار المستخدم التخطي مؤقتاً، ضع علامة اكتمال الإعداد وابحث فوراً دون تشغيل الإعداد. وفي كلتا الحالتين، تخطَّ عرض ScrapeCreators وموجه مستوى المصدر وموجه إعادة المحاولة ومنتقي الموضوع الأول حتى بعد الرد البحثي المفيد. ولا تسأل سؤال X آخر في التشغيل نفسه. وبعد النتائج، أبلغ عن X مرة واحدة كمصدر محذوف اختياري دون خطاب فتح، **ثم استأنف التأهيل المؤجل في التشغيل نفسه: اعرض عرض ScrapeCreators في الخطوة 4، وإدخال المصدر في الخطوة 5 إذا حُفظ مفتاح.** فالمؤجل ليس ملغياً — إذ كُتب `SETUP_COMPLETE=true` أصلاً، لذا يتخطى استدعاء لاحق الخطوة 0 تماماً، وهذا التشغيل هو الفرصة الوحيدة لتقديم العرض. ويبقى منتقي الموضوع الأول متخطى (لأن موضوعاً وُفّر أصلاً)، ولا يعيد الاستئناف أبداً سؤال موافقة X/كوكيز المتصفح. ولا تزال قراءات كوكيز المتصفح تتطلب موافقة صريحة؛ فالتخطي أو عدم الإجابة ليس موافقة أبداً.

**أنت قائد المحادثة.** فسكربت إعداد بايثون يقوم فقط بالعمل الميكانيكي (قراءات الكوكيز وتثبيت الأدوات وتدفق مصادقة جهاز GitHub) — ولا يمكنه أن يوجّه أسئلة للمستخدم، لأنه يعمل كعملية فرعية غير تفاعلية. لذا تحدث الموافقة هنا، في المحادثة: أنت تسأل، والمستخدم يجيب، وأنت تبوّب كل استدعاء عملية فرعية على الإجابة. ولا تشغّل `setup` فقط وتبلغ عن النتيجة — فذلك هو تراجع التأهيل الصامت الذي وُجد هذا القسم لمنعه.

**كشف التشغيل الأول (صامت، بلا أوامر، بلا مخرجات للمستخدم):**
- إذا كان `SETUP_COMPLETE=true` متاحاً من بيئة العملية أو إعداد المشروع (`.claude/last30days.env`) أو الإعداد العام (`~/.config/last30days/.env`)، أو أبلغ فحص الإعداد عن بيانات اعتماد مهيأة، فتخطَّ الخطوة 0 تماماً وارجع إلى إرسال الجذر للطلب الأصلي (وبالنسبة لبحث الموضوع، إلى تحليل نية المستخدم في دليل تشغيل البحث). ولا تعلن أن الإعداد مكتمل. فالمستخدم لا يحتاج رسالة حالة في كل تشغيل.
- ولا تعامل غياب `~/.config/last30days/.env` وحده كتشغيل أول. فقد تعيش بيانات الاعتماد في بيئة العملية أو إعداد المشروع أو Keychain في macOS (`last30days-<KEY>`) أو pass(1) أو مصادقة موفرة من المضيف.
- واكتشف التشغيل الأول من وجود المفاتيح وحالة الإعداد، لا بتفريغ الملفات. ولا تطبع محتويات `.env` أو قيم بيانات الاعتماد.
- و`--preflight` مفتش اختياري (ما الذي سيقرأه هذا التشغيل أو يكتبه، وإعداد المشروع المتجاهل). ولا تشغّله كخطوة تشغيل أول مطلوبة.
- وإذا لم يكن هناك علامة إعداد أو مصدر بيانات اعتماد، فهذا تشغيل أول.

**متطلب النمط (Modal):** حافظ على التدفق الموجَّه: الترحيب → تلقائي/يدوي/تخطي → موافقة الكوكيز → جلسة Reddit (X بنعم فقط) → عرض ScrapeCreators → إدخال المصدر → منتقي الموضوع الأول. ولا تستبدل تدفق النمط بإعداد صامت أو تأهيل نثري فقط.

**التقسيم حسب المنصة — شغّل فرعاً واحداً بالضبط:**
- **إذا كان لديك WebSearch وAskUserQuestion (Claude Code):** شغّل **تدفق Claude Code النمطي** أدناه فوراً.
- **إذا لم يكن لديك (OpenClaw أو Codex أو Cursor أو Gemini CLI أو CLI الخام):** شغّل **تدفق النثر غير النمطي** أدناه. وهو يقوم بالعمل نفسه محادثةً، دون أنماط.
- **إذا كنت تعمل كـ Grok Bot** (قاعدة مضيف Grok Bot في SKILL.md الجذرية): شغّل **تدفق نثر Grok Bot**، الفرع الثالث، أسفل تدفق النثر غير النمطي. وتأتي أدوات X الخاصة بالبوت أولاً، ويُكتب أي مفتاح احتياطي عبر المحرك فقط، ولا تُقرأ أي جلسة متصفح. ويبقى Cursor في تدفق النثر غير النمطي.

---

### تدفق Claude Code النمطي

**اتبع هذه الخطوات بالترتيب ما لم يوجّه تجاوز استمرار البحث موضوعاً منتظراً مباشرة إلى البحث.** والتسلسل الطبيعي هو: (1) الترحيب (مضمّن في نمط الإعداد) → (2) نمط الإعداد → (3) تشغيل الإعداد إذا اختير → (4) نمط عرض ScrapeCreators → (5) نمط إدخال المصدر → (6) منتقي الموضوع الأول. وابدأ من الخطوة 1.

**الخطوة 1 — الترحيب.** ويعيش خطاب الترحيب داخل نص سؤال نمط الإعداد في الخطوة 2: إذ يطوي Claude Code مخرجات الأدوات خلف "ctrl+o للتوسيع"، ونمط AskUserQuestion هو السطح الوحيد المرئي دائماً. ولا تشغّل أمر `--welcome` منفصلاً في هذا التدفق النمطي ولا تطبع الترحيب قبل النمط؛ واذهب مباشرة إلى الخطوة 2.

**الخطوة 2 — الترحيب + اختيار الإعداد (نمط واحد).** واستدعِ AskUserQuestion بهذا السؤال وهذه الخيارات بالضبط. وأعد إنتاج السؤال حرفياً، بما فيه خطاب الترحيب في الأسطر الأولى:

السؤال (النص الحرفي):
"Welcome to /last30days! I research any topic across Reddit, X, YouTube, TikTok, Digg, arXiv, Techmeme, HN, Polymarket & more - pulling what people actually said in the last 30 days.

How would you like to set up?"

الخيارات:
- "Auto setup (~30s)" — الوصف: "Scan browser cookies for X + install yt-dlp (YouTube), Digg, arXiv, Techmeme, Yahoo Finance. Reddit/HN/Polymarket/GitHub/Web work out of the box. Add TikTok + Instagram after via ScrapeCreators (10k free calls)."
- "Manual setup" — الوصف: "Show me each source and credential to configure by hand."
- "Skip for now" — الوصف: "Just the free no-setup sources: Reddit (with comments), HN, Polymarket, GitHub, Web."

**الخطوة 3 — شغّل الإعداد بناءً على الاختيار.**

**إذا اختار المستخدم التخطي مؤقتاً:** اكتب `SETUP_COMPLETE=true` و`BROWSER_CONSENT=false` في `~/.config/last30days/.env` (مع الحفاظ على المفاتيح الأخرى، واستبدال علامة موافقة موجودة، وإنشاء الملف بالوضع `0600` إذا غاب) حتى لا يعيد المعالج الاشتعال في كل تشغيل لاحق وتبقى قراءات المتصفح اللاحقة معطلة. ولا تشغّل أي أمر `setup` — فالمصادر الدائمة (Reddit وHN وPolymarket وGitHub والويب) لا تحتاج إعداداً. وإذا تضمن الاستدعاء موضوعاً أصلاً، فابحث فيه فوراً، ثم استأنف الخطوة 4 (والخطوة 5 إذا حُفظ مفتاح) في التشغيل نفسه بعد النتائج؛ وتبقى الخطوة 6 متخطاة لأن الموضوع وُفّر. وإلا فتابع إلى الخطوة 6.

**إذا اختار المستخدم الإعداد التلقائي:**

احصل أولاً على موافقة الكوكيز. وشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --resolve-browser-consent` بنفس البيئة ودليل العمل اللذين ستستخدمهما للإعداد. وإذا نجح الأمر وطبع المخرج القياسي `granted` حرفياً، فشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --use-recorded-browser-consent` في البيئة ودليل العمل نفسهما. وإذا نجح الإعداد ولم يطبع `not-granted`، فتخطَّ سؤال الكوكيز وخذ مسار عرض جلسة Reddit الجذري. وإلا **فاستدعِ AskUserQuestion:**
السؤال: "Auto setup installs the free CLIs either way - yt-dlp (YouTube), Digg, arXiv, Techmeme, and Yahoo Finance. May I read your browser's x.com cookies for X/Twitter and other logged-in sources now and on later research runs? On macOS I check Chrome and other Chromium browsers first, then Firefox and Safari. On Windows and Linux I use Firefox, with Windows Firefox as a fallback under WSL. Your existing browser selection takes precedence. Setup remembers successful browser names, never cookie values. macOS Keychain may prompt again on later runs; choose Always Allow if you want continuing OS access. You can stop native, CDP, and sidecar reads by setting BROWSER_CONSENT=false or FROM_BROWSER=off in your active configuration. Include X?"
الخيارات (أعطِ كل خيار الوصف الموضح):
- "Yes - X cookies + all CLIs" — الوصف: "Read x.com cookies for X/Twitter search AND install yt-dlp (YouTube), Digg, arXiv, Techmeme, and Yahoo Finance." وشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --allow-browser-cookies`. ويحفظ المحرك `BROWSER_CONSENT=true`؛ ولا تلحق علامة مكررة. ثم خذ مسار عرض جلسة Reddit الجذري واسأل سؤاله الواحد.
- "Skip X - just the CLIs" — الوصف: "No cookie reads. Still installs yt-dlp (YouTube), Digg, arXiv, Techmeme, and Yahoo Finance." وشغّل `FROM_BROWSER=off "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup`. ويحفظ المحرك `BROWSER_CONSENT=false`، فيسري الرفض أيضاً على التشغيلات المستقبلية. ثم خذ مسار عرض جلسة Reddit الجذري. وإذا تضمن الاستدعاء موضوعاً أصلاً، فابحث فيه الآن (`--no-browser-cookies` إذا حصل Reddit على لا)، ثم استأنف الخطوة 4 (والخطوة 5 إذا حُفظ مفتاح) في التشغيل نفسه بعد النتائج؛ وتبقى الخطوة 6 متخطاة لأن الموضوع وُفّر.
- "xAI API key for X instead" — الوصف: "Use an api.x.ai key for X search (no cookie read), plus install yt-dlp (YouTube), Digg, arXiv, Techmeme, and Yahoo Finance." واطلب منه لصق المفتاح، واكتب `XAI_API_KEY` في `.env`، ثم شغّل `FROM_BROWSER=off "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup`.

**واجهة Grok CLI احتياطية اختيارية، وليست توصية وقت الإعداد.** ولا تتحقق من grok أولاً ولا تعرضه كخيار أساسي أثناء الإعداد. ويجب ألا يسرق ملف `~/.grok/auth.json` المتبقي مسار X أبداً. وإذا ذكر المستخدم أن لديه حساب Grok، فقل له: "You can use the Grok CLI by pinning `LAST30DAYS_X_BACKEND=grok` in your `.env` after running `grok login`. This is opt-in because a leftover grok login should not take over X automatically." ولا تصفه بالمجاني — فهو يحتاج خطة Grok.

ويستخرج تشغيل `setup --allow-browser-cookies` الموافق عليه الكوكيز باستخدام ترتيب المنصة المشروح في الموجه. وما لم يكن `FROM_BROWSER` مهيأً أصلاً، يحفظ الإعداد المتصفحات التي وفّرت كوكيز كاملة كقائمة `FROM_BROWSER` مفصولة بفواصل، بما فيها متصفحات Chromium. ويطبّع تسمية مصدر Windows Firefox `firefox-wsl` إلى `firefox`. ولا يحفظ قيم الكوكيز أبداً. وتقرأ الأبحاث اللاحقة جلسات المتصفح تلك مجدداً؛ وقد يطالب Keychain في macOS مجدداً. ويعطل `BROWSER_CONSENT=false` أو `FROM_BROWSER=off` القراءات الأصلية وCDP والجانبية. ويستبدل إعداد موافق عليه لاحقاً رفضاً محفوظاً، لكن `FROM_BROWSER=off` الصريح يبقى حاجباً للقراءات حتى يتغير. ويعطل `AGENTCOOKIE=off` الجانبي فقط؛ ولا يمكن لـ `on` تجاوز الرفض.

ويثبّت الإعداد أيضاً بأفضل جهد yt-dlp (YouTube)، وDigg CLI المجاني دون مفتاح (`digg-pp-cli` عبر `@mvanhorn/printing-press-library install digg --cli-only`؛ ويُفعَّل فقط عندما يكون على **PATH الخاص بعملية الوكيل**، عادة `$HOME/.local/bin`؛ ويبلغ بصدق إذا كان خارج PATH؛ ويوصى به فقط إذا كان `npx` غير متاح)، إضافة إلى CLIs المجانية دون مفتاح لـ arXiv وTechmeme وYahoo Finance. ويُرقَّى Digg CLI القديم جداً على المحرك، أو يطبع الإعداد أمر الترقية. وأظهر للمستخدم ما وُجد وثُبّت — بما فيه ما إذا وقع كل CLI على PATH (نشط) أو خارج PATH (مثبّت لكن غير نشط بعد).

**تسجيل دخول X للمضيفات الإضافية (Linux / Mac mini / حوض agentcookie في Darwin، وMacBook يتخطى، و`LAST30DAYS_HOST=grok-bot` يتخطى).** وبعد الإعداد الموافق عليه، استخدم `box_chrome_login.py` واتبع خطوات CDP الحية في **X على Linux / Mac mini (إصلاح)**. وسلّم تسجيل الدخول للمستخدم. واضبط `BROWSER_CDP_URL=http://127.0.0.1:18800` عندما يستخدم Chrome المنفذ 18800. وأعد محاولة الإعداد بنفس علامة الموافقة. وأوقف إعادة المحاولة إذا طبع الإعداد المسجل `not-granted`. ولا يؤجل موضوع منتظر هذه الخطوة.

**معالجة إذن بيانات المتصفح (macOS).** وبعد `setup` الموافق عليه، إذا قال stderr إن `X cookie access was permission denied`، فسمِّ المتصفح؛ وإذا قال `Permission denied reading Cookies.binarycookies`، فسمِّ Safari. وانصح: `Check System Settings > Privacy & Security permissions for your terminal or agent app. Full Disk Access may help, but may not unlock another app's data. You can supply AUTH_TOKEN and CT0 manually or use XAI_API_KEY.` واعرض إعادة محاولة واحدة فقط عندما لا يكون هناك موضوع بحث منتظر؛ وإلا فتابع بالمصادر المتاحة.

**الخطوة 4: عرض ScrapeCreators (كل تشغيل أول ما لم يبدأ تجاوز استمرار البحث موضوعاً منتظراً أصلاً).** واعرض هذا كنص عادي، ثم نمطاً:

يضيف ScrapeCreators منشورات TikTok/Instagram وتعليقاتها الأولى، إضافة إلى تعليقات YouTube. ويمنح المفتاح 10,000 استدعاء مجاني (ثم الدفع حسب الاستخدام، بلا بطاقة أو اقتطاع) وينفق رصيداً على بحث Reddit عندما تكون النتائج المجانية أقل من 5 عناصر، وبحث YouTube تحت 3 فيديوهات yt-dlp، وإنقاذ نصوص YouTube. واضبط `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` أو `LAST30DAYS_YT_SC_MIN_ITEMS=0` لملء خلفي فارغ فقط. ويمكن لكل ملء خلفي في YouTube أن يجلب نصوصاً؛ وقد تنفق إعادة المحاولة مجدداً. وتبقى تعليقات Reddit مجانية عبر shreddit.

وقبل النمط، شغّل `which gh` عبر Bash بصمت؛ وخزّنه كـ gh_available.

**واستدعِ AskUserQuestion:**
السؤال: "Want to add TikTok and Instagram? The key also spends credits on Reddit search below 5, YouTube search below 3, and transcript rescue. Set LAST30DAYS_YT_SC_MIN_ITEMS=0 for empty-only YouTube search."
الخيارات:
- "ScrapeCreators via GitHub (recommended - most free calls)" — الوصف: "Opens GitHub - we copy your code to your clipboard automatically, so you just paste it (Cmd+V), ~20-30s. Grants the full 10,000 free calls - more than the web signup." (أوصِ بهذا على خيار الويب لأن مسار GitHub يمنح استدعاءات مجانية أكثر.) وهذا **تدفق بأمرين** — يعيد `--github-start` الرمز سريعاً (في المقدمة)، ثم ينتظر `--github-poll` تفويضك. ويعود الرمز في مخرجات الأمر، فلا يمكن تفويته:
   1. **شغّل `--github-start` في المقدمة** (يعود خلال ~1-2 ثانية، ولا يحجب بالاستطلاع): `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-start`. وهو يرسل تدفق الجهاز، وينسخ الرمز إلى الحافظة، ويفتح المتصفح، ويعيد كتلة JSON إضافة إلى سطر عادي `Your GitHub code: XXXX-XXXX` على stdout.
      - وإذا كانت `status == "already_registered"` (مفتاح حُفظ أصلاً): أخبر المستخدم "You're already set up - your existing ScrapeCreators key is active" وتوقف (لا تشغّل poll).
      - وإذا كانت `status == "error"`: اعرض الرسالة واعرض خيار الويب أدناه.
   2. **أظهر الرمز.** واقرأ `user_code` من المخرجات وأخرج رسالة محادثة واحدة: "Enter this code on the GitHub page: **XXXX-XXXX** - it's already on your clipboard, so just paste (Cmd+V) and click Continue." (وإذا قال المخرج إن نسخ الحافظة فشل، فأخبره أن يكتبه بدلاً من ذلك.) والرمز موجود هناك في مخرجات الخطوة 1 — وإظهاره هو الهدف كله.
   3. **شغّل `--github-poll`** (في الخلفية بمهلة 5 دقائق، أو في المقدمة): `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-poll`. وحلّل السطر JSON **الأخير** من stdout للحالة النهائية:
      - `status == "success"`: حفظ المحرك المفتاح (`"persisted": true`، و`api_key` مقنّع — لا تعده أبداً)؛ وأكّد "You're in! 10,000 free calls. TikTok/Instagram, Reddit search below 5, YouTube search below 3, and transcript rescue are active. LAST30DAYS_YT_SC_MIN_ITEMS=0 makes YouTube search empty-only."
      - `status == "success"` لكن `"persisted": false` (فشل كتابة المفتاح): لا تدّعِ أن المصادر نشطة — وأخبر المستخدم أن التسجيل نجح لكن حفظ المفتاح فشل، واجعله يضيف `SCRAPECREATORS_API_KEY=<key>` إلى `~/.config/last30days/.env` يدوياً.
      - `status == "error"` **مع `message == "Authorized but failed to fetch API key"`** (مطابقة دقيقة؛ وغالباً أيضاً `"reason": "no_api_key"`): فوّض GitHub بشكل سليم — فلا تقل إن المصادقة فشلت. وهذا يعني عادة أن GitHub **مرتبط أصلاً** بحساب ScrapeCreators. وقل للمستخدم: "GitHub authorized, but I couldn't auto-grab your ScrapeCreators key - your GitHub is probably already linked to an account. Get your key at scrapecreators.com and paste it here, or Skip." ثم اقبل مفتاحاً ملصوقاً (اكتب `SCRAPECREATORS_API_KEY` في `.env`) أو اعرض خياري الويب/التخطي.
      - `status == "error"` **مع `message` يحوي `ScrapeCreators profile failed`** (أو `"reason": "upstream_error"`): فوّض GitHub بشكل سليم — فلا تقل إن المصادقة فشلت، ولا تقل إن الحساب مرتبط أصلاً. وأعاد ScrapeCreators خطأ خادم بعد المصادقة. وقل للمستخدم: "GitHub authorized, but ScrapeCreators had a server error minting your key - this is on their side, not yours. Sign up or log in at scrapecreators.com, grab a key there, and paste it, or Skip / retry later." واقبل مفتاحاً ملصوقاً أو اعرض الويب/التخطي. ولا توحِ بأن لديه حساباً مرتبطاً يعمل.
      - `status == "timeout"`، أو أي رسالة `status == "error"` أخرى: اعرض "GitHub auth didn't complete - no worries, sign up at scrapecreators.com or try again later," ثم اعرض خيار الويب أدناه.
   - **بديل بلقطة واحدة:** ويمكن للمضيفات التي تفضل استدعاءً واحداً أن تشغّل `setup --github` (في المقدمة)، الذي يربط start+poll؛ وأخبر المستخدم أولاً أن رمزاً سيظهر على حافظته ليلصقه.
- "Open scrapecreators.com (Google sign-in)" — شغّل `open https://scrapecreators.com` عبر Bash، ثم اطلب منه لصق مفتاح API. واكتب `SCRAPECREATORS_API_KEY={key}` في `~/.config/last30days/.env`.
- "I have a key" — اقبل المفتاح واكتبه في `.env`.
- "Skip for now" — تابع دون ScrapeCreators. وتبقى TikTok/Instagram والملء الخلفي المدفوع لـ Reddit/YouTube وإنقاذ النصوص معطلة؛ وتبقى المصادر المجانية وتعليقات Reddit تعمل.

**الخطوة 5: إدخال المصدر (فقط إذا حُفظ مفتاح ScrapeCreators، لا إذا تُخطي).** والتعليقات هي الافتراضي، وليست إدخالاً أبداً — فلا مستوى منشورات فقط. كنص عادي ثم نمط:

مفتاحك مضبوط. ومفعّل افتراضياً: TikTok + Instagram (المنشورات وتعليقاتها الأولى)، وتعليقات YouTube. ويبقى بحث Reddit على المسار المجاني دون مفتاح (ويملأ ScrapeCreators البحث عندما يعيد أقل من 5 عناصر)؛ وتبقى تعليقات Reddit مجانية عبر shreddit. أتريد أوسع شبكة؟

**واستدعِ AskUserQuestion:**
السؤال: "Which ScrapeCreators sources?"
الخيارات:
- "TikTok + Instagram + all comments (recommended)" — الافتراضي: المنشورات وتعليقاتها الأولى (مرتبة بالأصوات) لـ TikTok + Instagram، إضافة إلى تعليقات YouTube. وألحق `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments` بـ `~/.config/last30days/.env` (ويجب أن تتضمن القائمة `tiktok,instagram` حتى لا تُعامل كمستبعدة). وأكّد: "TikTok, Instagram, and top YouTube/TikTok/Instagram comments are on."
- "Everything (also Threads + Pinterest)" — كل ما سبق إضافة إلى بحثي Threads وPinterest. وأوسع تغطية وأكثر رصيداً. وألحق `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments,threads,pinterest`. وأكّد: "Everything's on: posts + comments for TikTok/Instagram/YouTube, plus Threads and Pinterest."

**الخطوة 6: منتقي الموضوع الأول.** وبمجرد كتابة `SETUP_COMPLETE=true`، **استدعِ AskUserQuestion:**
السؤال: "What do you want to research first?"
الخيارات:
- "Claude Code vs Codex" — مقارنة تقنية
- "Sam Altman" — شخص في الأخبار
- "Warriors Basketball" — رياضة
- "AI Legal Prompting Techniques" — تخصصية/مهنية
- "Type my own topic"

وإذا اختار المستخدم مثالاً، فابحث به. وإذا اختار "Type my own"، فاسأله عما يريد. **وإذا وفّر المستخدم موضوعاً مع الأمر أصلاً (مثل `/last30days Mercer Island`)، فتخطَّ هذا المنتقي واستخدم موضوعه مباشرة.**

**نهاية معالج التشغيل الأول.** وكل ما في التدفق النمطي يعمل فقط في التشغيل الأول. وإذا وُجد `SETUP_COMPLETE=true`، فتخطَّ كل ذلك — لا ترحيب ولا أنماط ولا منتقي موضوع — واذهب مباشرة إلى البحث (تحليل نية المستخدم).

**وإذا اختار المستخدم الإعداد اليدوي** في الخطوة 2، فاتبع **دليل الإعداد اليدوي** أدناه بدلاً من فرع التلقائي (ويكتب الدليل `SETUP_COMPLETE=true` بنفسه)، ثم تابع إلى الخطوة 6.

---

### تدفق النثر غير النمطي

للمضيفات دون موجهات تفاعلية (OpenClaw وCodex وCursor وGemini CLI وCLI الخام). والعمل نفسه، يُنجز محادثةً. وشغّله بالترتيب؛ وانتظر حيث يقول انتظر.

**1. الترحيب.** وشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --welcome` واعرض stdout حرفياً للمستخدم (لا تلخص ولا تعيد تنسيق). والترحيب مملوك للمحرك ليعرض بالطريقة نفسها في كل مكان.

**2. موافقة الكوكيز (اسأل قبل قراءة أي شيء).** وشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --resolve-browser-consent` بنفس البيئة ودليل العمل اللذين ستستخدمهما للإعداد. وإذا نجح الأمر وطبع stdout `granted` حرفياً، فشغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --use-recorded-browser-consent` في البيئة ودليل العمل نفسهما. وإذا نجح الإعداد ولم يطبع `not-granted`، فتخطَّ سؤال الكوكيز وخذ مسار عرض جلسة Reddit الجذري. وإلا فاسأل. مثال: `May I read your browser cookies for X/Twitter and other logged-in sources now and on later research runs? On macOS I check Chrome and other Chromium browsers first, then Firefox and Safari. On Windows and Linux I use Firefox, with Windows Firefox as a fallback under WSL. Your existing browser selection takes precedence. Setup remembers successful browser names, never cookie values. macOS Keychain may prompt again on later runs; choose Always Allow if you want continuing OS access. You can stop native, CDP, and sidecar reads by setting BROWSER_CONSENT=false or FROM_BROWSER=off in your active configuration. (yes / no)` **وانتظر الإجابة.**
   - عند **نعم** ← شغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --allow-browser-cookies` (ويحفظ المحرك `BROWSER_CONSENT=true`؛ ولا تلحق علامة مكررة)، ثم، كخطوة خاصة بها، خذ مسار عرض جلسة Reddit الجذري واسأل سؤاله المنفصل بنعم/لا. وما لم يكن `FROM_BROWSER` مهيأً أصلاً، يحفظ الإعداد المتصفحات التي وفّرت كوكيز كاملة كقائمة `FROM_BROWSER` مفصولة بفواصل، بما فيها متصفحات Chromium. ويطبّع تسمية مصدر Windows Firefox `firefox-wsl` إلى `firefox`. ولا يحفظ قيم الكوكيز أبداً؛ وتسري قواعد القراءة اللاحقة والرفض في التدفق النمطي. ويثبّت الإعداد أيضاً بأفضل جهد yt-dlp (YouTube)، وDigg CLI المجاني دون مفتاح (`digg-pp-cli` عبر `@mvanhorn/printing-press-library install digg --cli-only`؛ ويُفعَّل فقط عندما يكون على PATH الخاص بعملية الوكيل، عادة `$HOME/.local/bin`؛ ويبلغ بصدق إذا كان خارج PATH؛ ويوصى به فقط إذا كان `npx` غير متاح)، إضافة إلى CLIs المجانية دون مفتاح لـ arXiv وTechmeme وYahoo Finance.
     - **المضيفات الإضافية (Linux / Mac mini / حوض agentcookie في Darwin، وMacBook يتخطى، و`LAST30DAYS_HOST=grok-bot` يتخطى).** وبعد الإعداد الموافق عليه، استخدم `box_chrome_login.py` واتبع خطوات CDP الحية في **X على Linux / Mac mini (إصلاح)**. وسلّم تسجيل الدخول للمستخدم. واضبط `BROWSER_CDP_URL=http://127.0.0.1:18800` عندما يستخدم Chrome المنفذ 18800. وأعد محاولة الإعداد بنفس علامة الموافقة. وأوقف إعادة المحاولة إذا طبع الإعداد المسجل `not-granted`. ولا يؤجل موضوع منتظر هذه الخطوة.
   - عند **لا** ← شغّل `FROM_BROWSER=off "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup`. ويتخطى كل قراءات الكوكيز؛ ولا يزال يثبّت yt-dlp (YouTube) وDigg وarXiv وTechmeme وYahoo Finance، ولا يزال يكتب `SETUP_COMPLETE`. ويحفظ المحرك `BROWSER_CONSENT=false`، فتتخطى التشغيلات اللاحقة أيضاً القراءات الأصلية وCDP والجانبية. ثم خذ مسار عرض جلسة Reddit الجذري. وإذا تضمن الاستدعاء موضوعاً أصلاً، فابحث فيه الآن (`--no-browser-cookies` إذا حصل Reddit على لا)، ثم استأنف التأهيل المؤجل في التشغيل نفسه بعد النتائج: عرض ScrapeCreators (الخطوة 4) ومستوى المصدر (الخطوة 4ب) إذا حُفظ مفتاح. ولا تعيد سؤال موافقة الكوكيز كجزء من الاستئناف.

**3. معالجة إذن بيانات المتصفح (macOS فقط).** وبعد `setup` الموافق عليه، إذا قال stderr إن `X cookie access was permission denied`، فسمِّ المتصفح؛ وإذا قال `Permission denied reading Cookies.binarycookies`، فسمِّ Safari. وانصح: `Check System Settings > Privacy & Security permissions for your terminal or agent app. Full Disk Access may help, but may not unlock another app's data. You can supply AUTH_TOKEN and CT0 manually or use XAI_API_KEY.` واعرض إعادة محاولة واحدة فقط عندما لا يكون هناك موضوع بحث منتظر؛ وإلا فتابع بالمصادر المتاحة.

**4. عرض ScrapeCreators (كل تشغيل أول؛ والموافقة قبل إطلاق المتصفح).** واشرح: يمنح المفتاح 10,000 استدعاء مجاني لـ TikTok/Instagram وينفق رصيداً على بحث Reddit بأقل من 5 عناصر مجانية، وبحث YouTube بأقل من 3 فيديوهات yt-dlp، وإنقاذ النصوص. ويجعل `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` / `LAST30DAYS_YT_SC_MIN_ITEMS=0` الملء الخلفي فارغاً فقط؛ ويجعل `LAST30DAYS_REDDIT_BACKEND=scrapecreators` Reddit مثبّتاً على SC. وقد يجلب ملء YouTube الخلفي نصوصاً ويعيد المحاولة. ويمنح التسجيل عبر GitHub استدعاءات مجانية أكثر من التسجيل عبر الويب ويفتح صفحة لرمز قصير. واسأل، مثلاً: `Want to add TikTok and Instagram? Your key also spends credits on Reddit search below 5, YouTube search below 3, and transcripts. LAST30DAYS_YT_SC_MIN_ITEMS=0 makes YouTube search empty-only. GitHub signup grants 10,000 free calls and opens a browser for a code. (yes / no)` **وانتظر الإجابة.**
   - عند **نعم** ← أمران. وأولاً شغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-start` في المقدمة — ويعود خلال ~1-2 ثانية بسطر `Your GitHub code: XXXX-XXXX` إضافة إلى كتلة JSON، وينسخ الرمز إلى الحافظة، ويفتح المتصفح. واقرأ `user_code` من ذلك المخرج وأخبر المستخدم فوراً: الرمز، وأنه على حافظته فيمكنه لصقه (Cmd+V) على صفحة GitHub — ولا تجعله يبحث عنه. (وإذا كانت `status == "already_registered"`، فتوقف هنا — فمفتاحه الحالي نشط. وإذا قال المخرج إن نسخ الحافظة فشل، فأخبره أن يكتبه.) ثم شغّل `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --github-poll` (في الخلفية بمهلة 5 دقائق، أو في المقدمة) وحلّل السطر JSON **الأخير** من stdout للحالة النهائية. وعند النجاح يحفظ المحرك المفتاح تلقائياً ويعيد `"persisted": true` مع `api_key` مقنّع (ولا تطلب أبداً المفتاح الخام ولا تعده). وأكّد أن المصادر المدفوعة نشطة.
   - وعند **نجاح لكن `"persisted": false`** (اكتملت المصادقة لكن كتابة المفتاح فشلت) ← لا تدّعِ أن المصادر نشطة. وأخبر المستخدم أن التسجيل نجح لكن الحفظ فشل، واجعله يضيف `SCRAPECREATORS_API_KEY=<key>` إلى `~/.config/last30days/.env` يدوياً (والمفتاح الخام مقنّع في المخرجات، فأعد تشغيل `setup --github` أو استرجعه من scrapecreators.com للحصول على القيمة).
   - وعند **`status == "error"` مع `message == "Authorized but failed to fetch API key"`** (مطابقة دقيقة؛ وغالباً `"reason": "no_api_key"`) ← فوّض GitHub بشكل سليم، فلا تقل إن المصادقة فشلت. وهذا يعني عادة أن حساب GitHub مرتبط أصلاً بحساب ScrapeCreators. وقل للمستخدم: "GitHub authorized, but I couldn't auto-grab your ScrapeCreators key - your GitHub is probably already linked to an account. Get your key at scrapecreators.com and paste it, or Skip." واقبل مفتاحاً ملصوقاً أو اعرض الويب/التخطي.
   - وعند **`status == "error"` مع `message` يحوي `ScrapeCreators profile failed`** (أو `"reason": "upstream_error"`) ← فوّض GitHub بشكل سليم؛ ولا تقل إن المصادقة فشلت، ولا تقل إن الحساب مرتبط أصلاً. وأعاد ScrapeCreators خطأ خادم بعد المصادقة. وقل للمستخدم: "GitHub authorized, but ScrapeCreators had a server error minting your key - this is on their side, not yours. Sign up or log in at scrapecreators.com, grab a key there, and paste it, or Skip / retry later." واقبل مفتاحاً ملصوقاً أو اعرض الويب/التخطي.
   - وعند **مهلة، أو أي خطأ آخر** ← أخبر المستخدم أنه لم يكتمل واعرض إعادة المحاولة أو التسجيل عبر الويب في scrapecreators.com.
   - وعند **لا** ← لاحظ أنه يمكنه تشغيله لاحقاً بطلب إعداد ScrapeCreators، ثم تابع.

**4ب. مستوى المصدر (بعد حفظ مفتاح).** والتعليقات مفعّلة افتراضياً: منشورات TikTok/Instagram وتعليقاتها الأولى، إضافة إلى تعليقات YouTube. ويعمل الملء الخلفي بغض النظر عن المستوى: Reddit بأقل من 5 عناصر مجانية، وYouTube تحت 3 فيديوهات yt-dlp. واسأل: `Recommended adds TikTok + Instagram posts and top comments, plus YouTube comments. Everything also adds Threads + Pinterest (more credits). (recommended / everything)` **وانتظر الإجابة.**
   - عند **recommended** ← ألحق `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments` بـ `~/.config/last30days/.env` (وتضمّن `tiktok,instagram` حتى لا تُعامل كمستبعدة). وأكّد أن المنشورات والتعليقات الأولى لـ TikTok/Instagram/YouTube مفعّلة.
   - عند **everything** ← ألحق `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments,threads,pinterest`. وأكّد أن Threads وPinterest مفعّلتان أيضاً.

**5. اكتمل.** وبمجرد كتابة `SETUP_COMPLETE=true`، تابع إلى البحث. وstdout الخاص بالإعداد هو ما ثبّته هذا التشغيل، وليس قائمة مصادر التشغيل؛ والتشخيص المحركي عند تأكيد البحث هو المرجع. وبالنسبة لـ Codex desktop وCursor وGemini CLI ومضيفات وضع المجلد الخام، يُتجاهل إعداد مشروع `.claude/last30days.env` المخفي ما لم يُضبط `LAST30DAYS_TRUST_PROJECT_CONFIG=1` من بيئة العملية أو الإعداد العام؛ ولا تبلغ عن ملف مشروع كنشط إلا عندما يبلغ المحرك عنه كمصدر إعداد.

---

### تدفق نثر Grok Bot

لمضيف Grok Bot. وتسري قاعدة مضيف Grok Bot في SKILL.md الجذرية طوال الوقت: يُصدَّر `LAST30DAYS_HOST=grok-bot` في كل صدفة تشغّل المحرك، بما فيها كل أمر أدناه. والشكل المحادثي نفسه مثل تدفق النثر غير النمطي، بلا أنماط، وتأتي أدوات X الخاصة بالبوت أولاً: وفي هذا المضيف لا يقرأ المحرك أبداً جلسة متصفح، ويعمل X فقط عبر وصول رسمي. وشغّله بالترتيب؛ وانتظر حيث يقول انتظر.

**1. مفتاح المضيف + الترحيب.** وثبّت إشارة المضيف حتى تراها التشغيلات اللاحقة و`doctor`: وإذا غاب `~/.config/last30days/.env`، فنفّذ `mkdir -p ~/.config/last30days && touch ~/.config/last30days/.env`؛ ثم ألحق سطراً واحداً `LAST30DAYS_HOST=grok-bot` (إلحاق فقط بـ `>>`؛ ولا تستخدم `>` أبداً). ثم شغّل `"${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" --welcome` واعرض stdout حرفياً.

**2. أدوات X (أساسية — تحقق من هذا قبل عرض أي مفتاح).** وابحث عن أداة بحث منشورات X في هذه الجلسة، مثل `search_posts_all`: أولاً أدوات X المدمجة في Grok Bot (مساحة الاسم `x`)، ثم أدوات إضافة "X for Grok Bot". وأي أداة تبحث في المنشورات حسب الاستعلام تُحتسب؛ وميّز بينهما بمصدر الأداة، لا باسمها أبداً.
   - **موجودة** ← أخبر المستخدم: `X is ready - it runs through Grok Bot's own X access with full 30-day coverage, nothing to configure.` وفي كل تشغيل بحث اتبع وصفة Grok Bot X في تنفيذ البحث، وصدّر `LAST30DAYS_X_HOST_LANE=1` بجانب `LAST30DAYS_HOST=grok-bot` فقط في صدفة محرك أعاد جلبها منشورات: استدعاء `topic` واحد بحجم 10 / 30 / 60 حسب العمق (`--quick` / الافتراضي / `--deep`) مع `-is:retweet` والنافذة؛ ولكل `--x-handle` استدعاء `from` من 8 واستدعاء `mention` من 5؛ ولكل معرّف `--x-related` استدعاء `related` من 3؛ وتُكتب في ظرف `last30days-x-posts/1` (`generated_at` و`topic` و`window` و`status` و`calls` موسومة `topic` / `from` / `mention` / `related`، وكل منشور يحمل بالضبط `id` و`author_handle` و`created_at` و`text` و`likes` و`reposts` و`replies` و`quotes` ولا شيء آخر)؛ وإذا رفضت الأداة معاملتي النافذة أو العدد، فاحذفهما واكتب `status: partial` مع `error: window-unsupported`؛ ومرّر الملف كـ `--x-posts <file>`. وتخطَّ الخطوة 3.
   - **غائبة** ← تابع إلى الخطوة 3.

**3. مفتاح احتياطي (فقط عندما لا يوجد أي منهما).** وقل، ثم انتظر: `This session has no X search tools, so X needs a key. Best fix: add the "X for Grok Bot" plugin and connect X inside Grok Bot (it provisions an X developer account for you, with credits included). Otherwise paste an X_BEARER_TOKEN from the X developer console - recent posts, about the last week, unless your X developer project has full-archive access - or an XAI_API_KEY from console.x.ai. Or skip X for now. (bearer / xai / skip)`
   - وعند لصق مفتاح ← احفظه فقط عبر مسار كتابة مفاتيح المحرك، مع تغذية stdin من heredoc مفرد مقتبس. ولا كتابة صدفة مخصصة للقيمة أبداً، ولا تضمينها في سطر أوامر أبداً:

     ```bash
     "${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" setup --store-key X_BEARER_TOKEN <<'KEY_EOF'
     {PASTED_VALUE}
     KEY_EOF
     ```

     واستخدم `setup --store-key XAI_API_KEY` لمفتاح xAI. ويطبع المحرك `X_BEARER_TOKEN=****` (أو `XAI_API_KEY=****`) إضافة إلى سطر JSON `persisted`؛ ولا تعِد القيمة أبداً، وأكّد فقط بالصيغة المقنعة `NAME=****`. وتشغيله مجدداً بقيمة جديدة يستبدل المخزنة (وهكذا يُدوَّر مفتاح مرفوض). وتعني `"persisted": false` أن الكتابة فشلت: فقل ذلك ولا تدّعِ أن X نشط.
   - وعند **التخطي** ← ألحق `X_DECLINED=grok-bot` بـ `~/.config/last30days/.env` (إلحاق فقط) حتى تبقى التشغيلات اللاحقة هادئة بشأن X: بلا خطاب فتح وبلا سؤال مفتاح ثانٍ. وإذا تضمن الاستدعاء موضوعاً أصلاً، فابحث فيه مباشرة بعد الخطوة 4 واستأنف الخطوات 5-6 بعد النتائج.

**4. الإعداد (CLIs مجانية، بلا قراءات متصفح).** وشغّل `"${LAST30DAYS_PYTHON:-python3}" "${SKILL_DIR}/scripts/last30days.py" setup` (الصيغة العادية؛ وفي هذا المضيف لا يقرأ شيئاً من متصفح). وهو يثبّت بأفضل جهد yt-dlp (YouTube) وDigg CLI وarXiv وTechmeme وYahoo Finance ويكتب `SETUP_COMPLETE=true`. وأظهر ما ثُبّت، بما فيه ما إذا وقع Digg على PATH أو رُقّي.

**5. عرض ScrapeCreators ومستوى المصدر.** وشغّل الخطوتين 4 و4ب من تدفق النثر غير النمطي حرفياً كما كُتبتا هناك (تسجيل جهاز GitHub بأمر `setup --github-start` ثم `setup --github-poll`؛ ويحفظ المحرك المفتاح ويقنّعه).

**6. اكتمل.** وأكّد أن `SETUP_COMPLETE=true` في `~/.config/last30days/.env` (وألحقه إذا لم يشغّل `setup`) وتابع إلى البحث (مع إشارة المضيف، و`LAST30DAYS_X_HOST_LANE=1` مصدَّراً عندما أعاد جلب X منشورات). وstdout الخاص بالإعداد هو ما ثبّته هذا التشغيل، وليس قائمة مصادر التشغيل؛ والتشخيص المحركي عند تأكيد البحث هو المرجع.

---

### دليل الإعداد اليدوي

يُعرض عندما يختار مستخدم Claude Code "Manual setup"، أو لأي شخص يريد الإعداد يدوياً. واعرضه كنص عادي (غير مقتبس بكتلة).

سحر /last30days هو تعليقات Reddit + منشورات X معاً — وكلاهما مجاني. وأضف هذه إلى `~/.config/last30days/.env`:

**X/Twitter (اختر واحداً — أهم مصدر):**
- `X_BEARER_TOKEN=xxx` — واجهة X API v2 الرسمية (`api.x.com`) بحامل app-only من وحدة تحكم مطور X. والمنشورات الحديثة، نحو أسبوع للخلف في المستوى Basic، ما لم يكن لمشروع مطور X وصول أرشيف كامل. واحفظه عبر `setup --store-key X_BEARER_TOKEN` (القيمة على stdin، ومقنّعة في المخرجات). وخارج مضيف Grok Bot أضف أيضاً `LAST30DAYS_X_BACKEND=xapi` حتى يختاره المحرك (`doctor` يقول ذلك عندما يُضبط الحامل بدونه).
- **واجهة Grok CLI (بلا بيانات اعتماد X):** ثبّتها عبر `npm install -g @xai-official/grok` (أو المثبّت الرسمي في https://x.ai/cli/install.sh)، ثم `grok login`. وبلا حساب X ولا كوكيز ولا مفتاح API. وتحتاج خطة Grok؛ وتسحب الاستدعاءات منها.
- `FROM_BROWSER=auto` — مجاني. ويقرأ كوكيز تسجيل دخول x.com حية وقت البحث: Firefox وSafari أولاً، ثم متصفحات Chromium في macOS؛ وFirefox فقط في Windows وLinux، مع بديل Windows Firefox تحت WSL. ولا تُحفظ قيم الكوكيز أبداً على القرص. وقد تطالب قراءات Chromium بالوصول إلى Keychain في macOS مجدداً؛ واختر Always Allow للوصول المستمر لنظام التشغيل. ويحجب `BROWSER_CONSENT=false` المحفوظ هذه القراءات حتى توافق مجدداً. واضبط `BROWSER_CONSENT=false` أو `FROM_BROWSER=off` لتعطيل القراءات الأصلية وCDP والجانبية.
- `XAI_API_KEY=xxx` — بلا وصول متصفح إطلاقاً. واحصل على مفتاح في api.x.ai. والأفضل للخوادم.
- `XQUIK_API_KEY=xxx` — وصول X بأسلوب دون مفتاح عبر Xquik.
- `AUTH_TOKEN=xxx` + `CT0=xxx` — الصق كوكيز X يدوياً (x.com ← F12 ← Application ← Cookies).

**X في Grok Bot (إصلاح).** وفي مضيف `LAST30DAYS_HOST=grok-bot` يعمل X فقط عبر وصول رسمي، فإذا لم يعِد X شيئاً هناك: أكّد أن أدوات X المدمجة في Grok Bot (مساحة الاسم `x`) موجودة في الجلسة وأن الجلب شُغّل قبل أمر المحرك؛ وإلا فأضف إضافة "X for Grok Bot" واتصل بـ X داخل Grok Bot (مسار موصّل X)، أو أضف `X_BEARER_TOKEN` (منشورات حديثة، نحو الأسبوع الأخير، ما لم يكن لمشروع مطور X وصول أرشيف كامل) أو `XAI_API_KEY` من console.x.ai عبر `setup --store-key <NAME>`، أو، عندما يبلغ التذييل عن استنفاد رصيد X API (`payment-required`)، اشحن الرصيد في وحدة تحكم مطور X. ولا ينطبق أي شيء في قسم إصلاح Linux / Mac mini أدناه على Grok Bot.

**X على Linux / Mac mini (إصلاح).** وهذه المضيفات (وليس مضيف `LAST30DAYS_HOST=grok-bot` أبداً) لا تستطيع فك تشفير مخزن كوكيز Chrome المحلي، فإذا لم يعِد X شيئاً هناك، فأطعم bird زوج كوكيز بإحدى هاتين الطريقتين (وMacBook لا يفعل أياً من هذا — فهو يستخدم استخراج Keychain / Firefox / Safari الخاص به؛ ولا تطلق box-chrome على MacBook):
- **الجانبي agentcookie:** احصل على إذن قبل قراءة الكوكيز. وثبّت CLI واضبط `AGENTCOOKIE=on` أو `BROWSER_CONSENT=true`. ويعطل رفض الكوكيز و`AGENTCOOKIE=off` ذلك.
  - وبالنسبة للوصول الجانبي فقط، احصل على إذن صريح لقراءة كوكيز `agentcookie` واسحب الرفض. واضبط `AGENTCOOKIE=on`؛ وأزل `BROWSER_CONSENT` و`FROM_BROWSER` من بيئة العملية و`.env` العام (مع احترام `LAST30DAYS_CONFIG_DIR`) و`.claude/last30days.env` الموثوق. ويجب أن يبقى كلاهما غائباً لإبقاء القراءات الأصلية/CDP معطلة؛ ويسمح `BROWSER_CONSENT=true` بـ CDP.
- **تسجيل دخول Chrome حي عبر CDP (المسار المثبت للمضيفات الإضافية).** ويقرأ المحرك Chrome مسجل الدخول الحي عبر بروتوكول DevTools، لكن يجب أن تُطلق ذلك Chrome على المنفذ الإضافي وتسجل الدخول أولاً — فـ `setup --allow-browser-cookies` وحده لا يفتح نافذة. والخطوات (وMacBook يتخطى كل هذا):
  1. واضبط `AGENTCOOKIE=off` لهذا الحصاد حتى لا يخلط الجانبي زوجاً مختلفاً (واتركه غير مضبوط مجدداً بعد النجاح).
  2. وأطلق Chrome تسجيل دخول مؤقت على منفذ الإضافات **18800** (`SAND_CHROME_REMOTE_DEBUG_PORT=18800`، وليس الافتراضي `9222`+عرض في box-chrome) عبر `box-chrome` (`--class=box-chrome`) — ولا تستخدم أبداً `google-chrome-stable` الخام أو `--class` مخصصة، ولا تطلب رمز UA لـ `GrokAgent` (`/tmp/sand-ua-token-disabled`). وشغّل مع `--exec` حتى يتحقق المساعد من دليل ملف تعريف خاص `0700` لكل مستخدم قبل الإطلاق (واحذف `--exec` لطباعة الوصفة؛ وMacBook يتخطى):
     ```
     "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/box_chrome_login.py" --exec
     ```
     وعند خطأ دليل ملف تعريف غير آمن/غير قابل للاستخدام (مثل `~/.cache` المرتبط رمزياً)، توقف وأعد المحاولة مع `--profile-dir <dir>` يشير إلى دليل خاص `0700` تحت مسار موثوق غير مرتبط رمزياً. وإذا غاب `box-chrome`، فسجل الدخول إلى x.com في Chrome تصحيح بعيد موجود وثبّت `BROWSER_CDP_URL` عليه بدلاً من ذلك.
  3. ولا تملأ نموذج تسجيل الدخول ولا تقُد الصفحة (بلا Playwright/Puppeteer/computerUse/xdotool، وبلا كتابة بيانات اعتماد). وانتظر حتى تصبح صفحة تسجيل دخول x.com مرئية فعلاً، ثم سلّم سطح المكتب/معاينة الحاسوب للإنسان: "Log into X in this Chrome window." (وواجهة HUD فوق تسجيل الدخول مقبولة فقط كتسليم، لا للنقر على الصفحة أبداً.)
  4. وبعد أن يعيد المستخدم النافذة، أكّد أنه مسجل الدخول في x.com/home. واضبط `BROWSER_CDP_URL=http://127.0.0.1:<port>` باستخدام منفذ تصحيح Chrome الفعلي (`18800` في الأمر أعلاه). وإذا كان `LAST30DAYS_CONFIG_DIR` فارغاً، فاضبط نقطة النهاية في بيئة البحث وتخطَّ إعادة محاولة الإعداد التي تكتب الإعدادات. وبالنسبة لموافقة جديدة، اضبط `BROWSER_CONSENT=true` في عملية البحث تلك أيضاً. وبالنسبة لمنحة مسجلة، احتفظ بإعدادات الموافقة النشطة. واحترم `FROM_BROWSER=off` في كلتا الحالتين. وإلا فاضبط نقطة النهاية في بيئة إعادة محاولة الإعداد. ولحفظ نقطة نهاية جديدة، ألحقها بـ `.env` تحت `LAST30DAYS_CONFIG_DIR` عندما يكون غير فارغ أو بـ `~/.config/last30days/.env` عندما يكون غير مضبوط. ولا تكتب `AUTH_TOKEN` أو `CT0` أبداً. ويقرأ المحرك الزوج حياً. وبالنسبة للتأهيل، أعد المحاولة بنفس علامة الموافقة. وبالنسبة لإصلاح مستقل، شغّل `setup --allow-browser-cookies` فقط بعد موافقة جديدة. وأوقف إعادة المحاولة إذا طبع الإعداد المسجل `not-granted`.
  5. وإذا أظهر X حظراً/تحدياً/تقييد معدل، فتوقف — وأخبره أن ينتظر ويعيد المحاولة لاحقاً. ولا تستمر في إطلاق Chromes.
- **`XAI_API_KEY=xxx`** — وصول X بمفتاح، بلا متصفح إطلاقاً.
- **واجهة Grok CLI** — شغّل `grok login`، ثم ثبّت `LAST30DAYS_X_BACKEND=grok` (تثبيت فقط؛ فتسجيل دخول grok المتبقي لا يسرق مسار X تلقائياً أبداً). وتحتاج خطة Grok.

**Reddit (مجاني، يعمل مباشرة):**
- ويعطي الاكتشاف المجاني دون مفتاح (بحث Reddit + shreddit) سلاسل وتعليقات أولى مع أعداد الأصوات. ولا حاجة لإعداد.
- `SCRAPECREATORS_API_KEY=xxx` — ملء خلفي اختياري لبحث Reddit عندما يعيد المسار المجاني **أقل من 5 عناصر** (الحد الافتراضي). ويجري التشغيل ملء خلفي ScrapeCreators واحداً على الأكثر لكل استعلام ونافذة تاريخ ومجموعة subreddit مميزة، والملء الخلفي عدة استدعاءات API (عمليات بحث إضافة إلى جلب تعليقات، نحو 10 بالعمق الافتراضي). واضبط `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` للملء الخلفي فقط عندما يعيد المسار المجاني لا شيء، أو `LAST30DAYS_REDDIT_BACKEND=scrapecreators` لجعل ScrapeCreators أساسياً.
- وجلسة مسجل الدخول (اختيارية، بموافقتها الخاصة؛ وقد تخرق شروط Reddit): يجد `setup --reddit-session` المتصفح الذي يحمل كوكيز `reddit_session` ويحفظ اسمه كـ `REDDIT_FROM_BROWSER`، لا القيمة أبداً. ويعطل `REDDIT_BROWSER_CONSENT=false` ذلك.

**YouTube (مجاني، مفتوح المصدر):**
- وشغّل `brew install yt-dlp` (أو `pip install yt-dlp`) — ويُفعّل بحث YouTube والنصوص.
- `SCRAPECREATORS_API_KEY=xxx` — ملء خلفي مدفوع للبحث تحت 3 فيديوهات yt-dlp وإنقاذ النصوص. ويجعل `LAST30DAYS_YT_SC_MIN_ITEMS=0` البحث فارغاً فقط؛ وقد تنفق إعادة المحاولة مجدداً.

**Digg (مجاني، دون مفتاح):**
- وشغّل `npx @mvanhorn/printing-press-library install digg --cli-only` — ويثبّت Digg CLI للأخبار الرائجة ونجوم GitHub وخلاصات خط الأنابيب. ويُفعَّل عندما يكون `digg-pp-cli` على PATH (عادة `$HOME/.local/bin`).

**قضايا/طلبات سحب GitHub (مجانية، بلا مفتاح):**
- وإذا ثُبّت `gh` CLI وصُودق (`brew install gh && gh auth login`)، فبحث GitHub تلقائي. ولا حاجة لمفتاح API.

**إضافة: TikTok وInstagram وتعليقات YouTube (ScrapeCreators):**
- `SCRAPECREATORS_API_KEY=xxx` — 10,000 استدعاء مجاني في scrapecreators.com.
- وبعد إضافة مفتاحك، اضبط `INCLUDE_SOURCES=tiktok,instagram` لتشغيل الشائعين. (وتتوفر Threads وPinterest وLinkedIn وMeta Ads أيضاً عبر `INCLUDE_SOURCES=threads,pinterest,linkedin,meta_ads` للمستخدمين المتقدمين.)

**مصادر اختيارية أخرى (أضفها في أي وقت):**
- `PERPLEXITY_API_KEY=xxx` — مسار API المفضل للوكيل/البحث مع استشهادات؛ واضبط `INCLUDE_SOURCES=perplexity`. وتبقي تثبيتات `OPENROUTER_API_KEY` الحالية على بديل Sonar المتزامن.
- `XIAOHONGSHU_API_BASE=http://localhost:18060` — Xiaohongshu/RED عبر إضافة متصفح x-mcp مسجل الدخول أو خدمة `xiaohongshu-mcp`؛ واختياري ما لم تعمل الخدمة المحلية على URL مخصص. وادخل لكل تشغيل عبر `--search xhs`، أو باستمرار عبر `INCLUDE_SOURCES=xiaohongshu`.
- وDripStack (بحث نشرات مالية مميزة) إدخال فقط: لكل تشغيل عبر `--search dripstack`، أو باستمرار عبر `INCLUDE_SOURCES=dripstack`. وواجهة بحث عامة مجانية، بلا مفتاح؛ ولا ينشط أبداً دون الإدخال.
- وTelegram (القنوات العامة) إدخال عبر `--telegram-sources=handle1,handle2` (يُفعَّل تلقائياً لذلك التشغيل) أو باستمرار عبر `TELEGRAM_SOURCES=handles` + `INCLUDE_SOURCES=telegram`. ويتطلب `SCRAPECREATORS_API_KEY`. وقنوات عامة مسماة فقط؛ وبلا اكتشاف كلمات مفتاحية.
- `BSKY_HANDLE=you.bsky.social` + `BSKY_APP_PASSWORD=xxx` — Bluesky (كلمة مرور تطبيق مجانية).
- `BRAVE_API_KEY=xxx` أو `EXA_API_KEY=xxx` — خلفيات بحث الويب.

**حرج: لا تكتب فوق `.env` موجود أبداً.** وقبل كتابة أي مفتاح:
1. تحقق من وجود الملف: `test -f ~/.config/last30days/.env`
2. وإذا وُجد، اقرأه، ثم ألحق فقط المفاتيح المفقودة بـ `>>` (إعادة توجيه مزدوجة).
3. ولا تستخدم `>` (إعادة توجيه مفردة) أبداً — فهي تدمر المحتوى الحالي.
4. وإذا لم يوجد: `mkdir -p ~/.config/last30days && touch ~/.config/last30days/.env`

وأضف دائماً هذا السطر الأخير: `SETUP_COMPLETE=true`. ثم تابع إلى البحث.

ويعيش العمل الميكانيكي لمعالج الإعداد في وحدة بايثون حتى يعمل عبر كل المضيفات (Claude Code وCodex وCursor وغيرها) بينما تقود أنت محادثة الموافقة أعلاه. ويبقى المسار الشائع (المُعد أصلاً) عبر هذا الملف قصيراً.
