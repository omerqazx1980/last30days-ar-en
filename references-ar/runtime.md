<!--
المؤلف الأصلي: Matt Van Horn (mvanhorn)
المستودع الأصلي: https://github.com/mvanhorn/last30days-skill
الرخصة: MIT
هذه ترجمة مجتمعية غير تابعة للمؤلف ولا معتمدة منه.
الملف الأصلي: skills/last30days/references/runtime.md
-->

# التشغيل والإعدادات

اقرأ هذا الملف قبل أي أمر محرك. واربط `SKILL_DIR` بـ SKILL.md الجذري المحمّل قبل تشغيل هذه المقتطفات. ودليل المراجع ليس جذر تثبيت أبداً.

# الخطوة 0: فحص النسخة القديمة الذاتي — شغّله قبل قراءة أي شيء آخر في هذا الملف

وقبل قراءة أي شيء آخر في هذا الملف، تحقق مما إذا حمّلت SKILL.md من موقع النسخة القديمة المعروف: دليل marketplaces في Claude Code.

**وشغّل هذا الفحص:**

```bash
CLAUDE_CACHE_LATEST=$(find "$HOME/.claude/plugins/cache/last30days-skill/last30days" -mindepth 1 -maxdepth 1 -type d 2>/dev/null | sort -V | tail -1)
# Two cache layouts ship in the wild — nested ({version}/skills/last30days/SKILL.md)
# and flat ({version}/SKILL.md). Resolve to whichever shape actually exists.
CLAUDE_CACHE_SKILL_MD=""
if [ -n "$CLAUDE_CACHE_LATEST" ]; then
  if [ -f "$CLAUDE_CACHE_LATEST/skills/last30days/SKILL.md" ]; then
    CLAUDE_CACHE_SKILL_MD="$CLAUDE_CACHE_LATEST/skills/last30days/SKILL.md"
  elif [ -f "$CLAUDE_CACHE_LATEST/SKILL.md" ]; then
    CLAUDE_CACHE_SKILL_MD="$CLAUDE_CACHE_LATEST/SKILL.md"
  fi
fi
echo "CLAUDE_CACHE_SKILL_MD=$CLAUDE_CACHE_SKILL_MD"
```

وإذا احتوى مسار SKILL.md الجذري المحمّل على `/.claude/plugins/marketplaces/` وكان `$CLAUDE_CACHE_SKILL_MD` غير فارغ، فتوقف وأعد قراءة `$CLAUDE_CACHE_SKILL_MD` قبل المتابعة. وإلا فـ SKILL.md الذي لديك سليم — وتابع.

**ومسارات التثبيت الأخرى سليمة:** فـ `~/.codex/skills/` و`~/.agents/skills/` ودليل تثبيت `npx skills add` أو نسخة مستودع كلها نقاط تحميل صحيحة — وربط `SKILL_DIR` الجذري يلتقطها. ولا تُجهض ولا تقفز على تلك المسارات.

---


## الفحص المسبق للتشغيل

وقبل تشغيل أي أمر `last30days.py` في هذه المهارة، حلّ مفسّر Python 3.12+ مرة واحدة واحتفظ به في `LAST30DAYS_PYTHON`:

```bash
try_last30days_python() {
  candidate="${1}"
  [ -n "$candidate" ] || return 1
  if [ -x "$candidate" ]; then
    :
  elif command -v "$candidate" >/dev/null 2>&1; then
    :
  else
    return 1
  fi
  "$candidate" -I -c 'import sys; raise SystemExit(0 if sys.version_info >= (3, 12) else 1)' || return 1
  LAST30DAYS_PYTHON="$candidate"
  return 0
}

windows_path_to_unix() {
  path="${1}"
  [ -n "$path" ] || return 1
  if command -v cygpath >/dev/null 2>&1; then
    cygpath -u "$path"
  else
    printf '%s\n' "$path"
  fi
}

if [ -z "${LAST30DAYS_PYTHON:-}" ]; then
  while IFS= read -r windows_python_root; do
    [ -n "$windows_python_root" ] && [ -d "$windows_python_root" ] || continue
    while IFS= read -r py; do
      try_last30days_python "$py" && break 2
    done <<EOF_PYTHON_CANDIDATES
$(find "$windows_python_root" -maxdepth 2 -type f -iname python.exe 2>/dev/null | sort -r)
EOF_PYTHON_CANDIDATES
  done <<EOF_WINDOWS_PYTHON_ROOTS
$([ -n "${LOCALAPPDATA:-}" ] && printf '%s\n' "$(windows_path_to_unix "$LOCALAPPDATA")/Programs/Python")
$([ -n "${ProgramFiles:-}" ] && windows_path_to_unix "$ProgramFiles")
$([ -n "${PROGRAMFILES:-}" ] && windows_path_to_unix "$PROGRAMFILES")
$(program_files_x86="$(printenv 'ProgramFiles(x86)' 2>/dev/null || true)"; [ -n "$program_files_x86" ] && windows_path_to_unix "$program_files_x86")
EOF_WINDOWS_PYTHON_ROOTS
fi

if [ -z "${LAST30DAYS_PYTHON:-}" ]; then
  for py in python3.14 python3.13 python3.12 python3 python; do
    try_last30days_python "$py" && break
  done
fi

# uv fallback: on hosts without a system 3.12 but with `uv` on PATH (most agent
# sandboxes: Cowork, Codex, etc.), provision a managed 3.12 automatically instead
# of hard-failing. No-op when uv is absent — those hosts still hit the error below.
if [ -z "${LAST30DAYS_PYTHON:-}" ] && command -v uv >/dev/null 2>&1; then
  uv_py="$(uv python find '>=3.12' 2>/dev/null)"
  if [ -z "$uv_py" ] || [ ! -x "$uv_py" ]; then
    echo "NOTE: no Python 3.12+ found; installing a managed CPython 3.12 via uv (~28MB, one-time)." >&2
    if UV_HTTP_TIMEOUT=30 uv python install 3.12 >/dev/null 2>&1; then
      uv_py="$(uv python find '>=3.12' 2>/dev/null)"
    else
      echo "WARN: 'uv python install 3.12' failed (network, disk space, or proxy?); falling through to the version-gate error below." >&2
    fi
  fi
  try_last30days_python "$uv_py"
fi

if [ -z "${LAST30DAYS_PYTHON:-}" ]; then
  echo "ERROR: last30days v4 requires Python 3.12+. Install Python 3.12+ or set LAST30DAYS_PYTHON to a supported interpreter." >&2
  exit 1
fi

"${LAST30DAYS_PYTHON}" -I -c 'import sys; raise SystemExit(0 if sys.version_info >= (3, 12) else 1)' || {
  echo "ERROR: LAST30DAYS_PYTHON must point to Python 3.12+." >&2
  exit 1
}

last30days_python_path="$(command -v "$LAST30DAYS_PYTHON")" || exit 1
case "$last30days_python_path" in
  /*) LAST30DAYS_PYTHON="$last30days_python_path" ;;
  */*) last30days_python_dir="$(cd -P -- "${last30days_python_path%/*}" && pwd -P)" || exit 1
       LAST30DAYS_PYTHON="$last30days_python_dir/${last30days_python_path##*/}" ;;
  *) echo "ERROR: selected Python must resolve to an executable path." >&2; exit 1 ;;
esac
export LAST30DAYS_PYTHON
"${LAST30DAYS_PYTHON}" -I -c 'import os, shlex; print("LAST30DAYS_PYTHON=" + shlex.quote(os.environ["LAST30DAYS_PYTHON"]))'

```

**بوابة إصدار PYTHON — عندما يخرج سكربت الفحص المسبق أعلاه (بما فيه بديل uv) بخطأ إصدار Python:**

وإذا أصدر سكربت الفحص المسبق (بما فيه بديل uv أعلاه) `ERROR: last30days v4 requires Python 3.12+` (أو `LAST30DAYS_PYTHON must point to Python 3.12+`) وخرج، فيجب عليك:

1. اعرض هذه الرسالة للمستخدم:
   > "The last30days engine needs Python 3.12+. Your system has an older version. Install it with one command:
   > - **Mac:** `brew install python@3.12`
   > - **Windows:** `winget install Python.Python.3.12`
   > - **Linux:** `sudo apt install python3.12` (or `pyenv install 3.12`)
   >
   > Then re-run `/last30days <your topic>` and the setup wizard will configure everything automatically."
2. **توقف.** ولا تحاول البحث. ولا تعتمد على توليف WebSearch فقط.

فالتوليف المعتمد على WebSearch فقط ليس معادلاً لتشغيل المحرك — فهو يفوت بيانات مجتمع Reddit وجداول X/Twitter الزمنية ونصوص YouTube وTikTok وPolymarket. وتقديمه دون إفصاح يضلل المستخدم عما بُحث فعلاً. وهذه فئة الفشل نفسها مثل تشغيل WebSearch فقط بلا تذييل محرك.

**وإشارة البحث الأصلي (تغطية الويب).** وإذا كان لديك (النموذج المضيف) أداة بحث ويب خاصة بك، فصدّر `LAST30DAYS_NATIVE_SEARCH=1` في الصدفة نفسها قبل استدعاء المحرك:

```bash
export LAST30DAYS_NATIVE_SEARCH=1   # ONLY when you have a native web-search tool
```

وبحث المضيف الخاص بك أفضل من بديل المحرك دون مفتاح للويب، فهذا يخبر المحرك بتخطي ذلك البديل وترك الويب العام لك (وأنت تشغّل أصلاً مكملات بحث الويب في الخطوة 2). وإذا لم يكن لديك أداة بحث ويب في جلسة الوكيل، فلا تضبط هذا: فأرضية المحرك دون مفتاح للويب توفر تغطية الويب العام تلقائياً. والقاعدة قائمة على القدرة، لا اسم المضيف — واضبطها فقط عندما يكون لديك حقاً بحث أفضل، ولا تقمع أبداً الأرضية على مضيف ليس لديه شيء آخر.

## حل دليل الحفظ

وبعد تمهيد المفسّر، حلّ دليل الحفظ مرة واحدة قبل أول عملية محرك تحتاجه. وإذا وفّر المستخدم دليلاً لمرة واحدة، فأضف `--save-dir="<requested directory>"` إلى أمر المحلل أدناه قبل تشغيله. وأزل أي علامة دليل حفظ مكررة من وسائط البحث اللاحقة. ولا تستورد أبداً ملف `.env`.

```bash
LAST30DAYS_MEMORY_DIR="$("${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" --resolve-save-dir)" || exit
printf 'Resolved save directory: <%s>\n' "$LAST30DAYS_MEMORY_DIR" >&2
```

والتقط تلك القيمة الدقيقة، بما فيها السلسلة الفارغة. وتستخدم وصفات المكتبة والاكتشاف والبحث اللاحقة هذه القيمة الملتقطة ولا تحلها مجدداً. وعندما لا تشترك استدعاءات الصدفة في المتغيرات، استعد القيمة الملتقطة صراحة. وتستخدم كل ساقات الاكتشاف القيمة نفسها حتى لو تغير الإعداد أو دليل العمل.

## الإعدادات

واضبط `LAST30DAYS_MEMORY_DIR` في بيئة العملية أو إعداد مشروع موثوق أو `~/.config/last30days/.env` العام لاختيار مكان حفظ ملفات البحث الخام. ويتبع الحل ذلك الترتيب بعد `--save-dir` صريح. وفقط الإعداد الغائب يفترض المهارة إلى `~/Documents/Last30Days`؛ وقيمة فارغة صراحة تعطل حفظ ملفات البحث. وينشئ المحرك دليلاً غير فارغ عند أول حفظ.

ويقرأ المحرك `LAST30DAYS_MEMORY_DIR` إما من بيئة العملية أو `~/.config/last30days/.env`، فستحفظ استدعاءات CLI المباشرة (`python3 scripts/last30days.py ...`) دون `--save-dir` عندما يُضبط متغير البيئة. ويعكس اتفاقية `LAST30DAYS_STORE` للبيئة أو العلامة. ويفوز `--save-dir` الصريح دائماً.

وعندما يُضبط كل من `LAST30DAYS_API_KEY` و`LAST30DAYS_API_BASE`، ولا يكون `LAST30DAYS_API_MODE` هو `proxy`، يوجّه المحرك البحث العادي عبر API البعيد المهيأ. واترك أي متغير غير مضبوط لاستخدام المصادر المحلية كما هو طبيعي تماماً. وتستخدم المجموعة المهيأة `--corpus` / `LAST30DAYS_CORPUS_DIRS` و`--mock` و`--deep-research` المحرك المحلي. ويستخدم `--perplexity-search-type` صريح المحرك المحلي عندما يكون مفتاح `PERPLEXITY_API_KEY` مباشر متاحاً. وبدون مفتاح مباشر، يبقى التشغيل مستضافاً ويبلغ عن تخطيه ذلك الخيار. وقيمة مضبوطة فقط عبر `LAST30DAYS_PERPLEXITY_SEARCH_TYPE` تبقي أيضاً التوجيه المستضاف.

وبالنسبة للبحث المستضاف، مرّر الموضوع مع `--quick` و`--deep` و`--register` الاختيارية. ويختار API المصادر ويولّف النتيجة. واستخدم مخرجات compact أو Markdown، أو `--emit=json --json-profile=raw` لـ JSON الخادم. وتخرج حدود التاريخ الصريحة وقيود المصدر والخطط المحلية وعلامات الاستهداف وطلبات HTML بالرمز 2 قبل التقديم. واستخدم المحرك المحلي عندما يحتاج التشغيل تلك الضوابط. ولا حاجة لمفاتيح كل مصدر وبيانات اعتماد معالج الإعداد لبحث مستضاف.

ويتدفق تقدم المستضاف على stderr ويطبع التقرير المولَّف على stdout. ويعني الخروج 3 أن API طلب توضيحاً. واعرض سؤاله وخياراته، ثم أعد تشغيل الموضوع نفسه مع `--clarify-angle "<query>"`، باستخدام الاستعلام المطبوع بجانب الخيار الذي اختاره المستخدم، أو مع `--clarify-broadly` عندما يريد المستخدم تشغيل الموضوع كما طُلب؛ وتنطبق العلامتان فقط على تشغيل مستضاف وتخرجان بالرمز 2 وإلا. ويطبع تشغيل مستضاف فاشل سبب فشل الخادم. وعندما يختلف إصدار المحرك المستضاف الرئيسي عن إصدار المهارة المحلي، يطبع المحرك إشعاراً واحداً على stderr؛ وانقله إذا سأل المستخدم لماذا تختلف النتائج عن تشغيل محلي. وإذا أعاد الخلفية HTTP 402، فانقل الرصيد المبلغ والرصيد المطلوب ورابط الفوترة حرفياً. وانتظر توجيه المستخدم قبل محاولة بحث مختلف.

ومع `LAST30DAYS_API_MODE=proxy` إضافة إلى المفتاح والقاعدة نفسيهما، يعمل البحث على المحرك المحلي بكل علامة، وتذهب فقط استدعاءات الموفر المدفوعة التي لا تحمل مفتاحاً لها (ScrapeCreators وxAI وSerper وParallel) عبر وكيل API المفتاح المقاس في `{LAST30DAYS_API_BASE}/proxy/<provider>/...`. ولا تلمس المصادر المجانية الوكيل أبداً، ويفوز مفتاح موفر تضبطه بنفسك لذلك الموفر دائماً، وتُفضل خلفية تحمل مفتاحاً لها على خلفية موكلة في المسار نفسه. ويُفوتر كل استدعاء موكل على رصيد المفتاح كما تبلغ عنه الخدمة؛ وينتهي تذييل الإيموجي بسطر `💳 API key:` يعطي الرصيد الذي فوتره هذا التشغيل (ويُطبع أيضاً على stderr)، وتسرد الخدمة التشغيل كجلسة واحدة. وعندما ينفد رصيد المفتاح أو يصل إلى سقف إنفاقه بالساعة، يطبع المحرك سطراً واحداً مع رابط الفوترة، ويتخطى المصادر المدفوعة لبقية التشغيل، ولا يزال يعرض تقرير المصادر المجانية.

**والتقاط تقييم للمطورين فقط:** فـ `--record-fixtures <dir>` علامة محرك مباشر مخفية لصيانة مجموعة تقييم جودة البحث الحتمية. وتسجل استجابات HTTP ومحول CLI المنظفة إلى `<dir>/http.json`؛ ولا تكون أبداً جزءاً من استدعاء أمر الشرطة المائلة المواجه للمستخدم. واتبع `docs/reference/eval.md` لمراجعة التجهيزات وإعادة التشغيل وقواعد الأساس.
