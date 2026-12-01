<!--
Original author: Matt Van Horn (mvanhorn)
Original repository: https://github.com/mvanhorn/last30days-skill
License: MIT
This is a community translation, not affiliated with or endorsed by the author.
-->

# References Index — last30days skill

All original references live in `skills/last30days/references/` in the original repository: https://github.com/mvanhorn/last30days-skill/tree/main/skills/last30days/references

Three of them are fully translated into Arabic in this repository (`references-ar/`); the rest are described below with a link to each original.

## Fully translated into Arabic in this repository

| Translated file | Original | What it contains |
|---|---|---|
| `setup-wizard.md` | [setup-wizard.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/setup-wizard.md) | First-run setup wizard: the Claude Code Modal Flow, the Non-Modal Prose Flow, the Grok Bot Prose Flow, the ScrapeCreators offer, the full Manual Setup Guide, and the source-repair entry. |
| `research-runbook.md` | [research-runbook.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/research-runbook.md) | Topic research runbook: intent parsing, keyword-trap pre-flight (Step 0.45), handle and community resolution (Steps 0.5 and 0.55), the JSON query plan (Step 0.75), engine execution, WebSearch supplements, and the results appendix. |
| `runtime.md` | [runtime.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/runtime.md) | Runtime and configuration: stale-clone check, Python 3.12+ bootstrap, the version gate, save-directory resolution, and hosted-backend and proxy settings. |

## Remaining references (not translated — description + link to the original)

| File | What it contains | Link to the original |
|---|---|---|
| `agent-mode.md` | Agent mode (`--agent`) and machine-readable JSON: skipping questions and waits, the agent report format, and the `agent` and `raw` JSON profiles. | [agent-mode.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/agent-mode.md) |
| `category-peers.md` | Category-peer expansion: the canonical category table (AI image/video/music generation, coding agents, SaaS, prediction markets, crypto...) with peer subreddits, the merge rule, and the cap of 10. | [category-peers.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/category-peers.md) |
| `comparison.md` | Comparison research and synthesis ("X vs Y"): parallel per-entity engine execution, the competitors plan, and the output template (Quick Verdict, Head-to-Head, The Bottom Line). | [comparison.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/comparison.md) |
| `competitors.md` | Competitor research (`--competitors`): automatic peer discovery (2 by default), the four-step protocol with WebSearch, and the no-web-search fallback. | [competitors.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/competitors.md) |
| `discovery.md` | Discovery and trending: the three-command host-judged protocol (nominate, then judgments, then finalize), global vs domain trending, and writing angles. | [discovery.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/discovery.md) |
| `followups.md` | Follow-ups and prompt writing: answering questions about existing research, going deeper, writing one perfect prompt, and setting the fun level (FUN_LEVEL). | [followups.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/followups.md) |
| `grok-bot-x.md` | Grok Bot X lanes: built-in X tools vs the X connector, topic/from/mention/related calls, and the post-envelope format and limits. | [grok-bot-x.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/grok-bot-x.md) |
| `hiring-signals.md` | Hiring signals: reading `## Jobs Digest` and `## Hiring Signals`, and the "Jobs Page Secret Signals" section — when to write it and when to leave it out. | [hiring-signals.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/hiring-signals.md) |
| `library-queue.md` | Library, feed, and topic queue: offline fast paths for library search (FTS5), feed generation (index.html and feed.xml), and queue management. | [library-queue.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/library-queue.md) |
| `opencode-browse-lane.md` | OpenCode browse lane: collecting X posts and Reddit threads through the user's connected browser (browse MCP) in read-only mode, and privacy rules. | [opencode-browse-lane.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/opencode-browse-lane.md) |
| `patent-signals.md` | Patent signals: reading the `## Patent Digest` from the USPTO — filing and grant counts, "filed as" names, first US publications, and entry details. | [patent-signals.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/patent-signals.md) |
| `recommendations.md` | Recommendations: ranking by signal weight (practitioner testimony 5, expert defection 4, measurable claim 4...) instead of mention counts, and separating "what exists" from "what is recommended". | [recommendations.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/recommendations.md) |
| `reddit-session.md` | Reddit session offer: the separate consent question for reading the `reddit_session` cookie, its verbatim question text, and running the yes/no answer. | [reddit-session.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/reddit-session.md) |
| `save-html-brief.md` | Saving a shareable HTML brief: the two modes (HTML as the deliverable or as an extra copy), generating the local file and the concise handoff, and explicit publishing rules. | [save-html-brief.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/save-html-brief.md) |
| `synthesis.md` | Research synthesis: the cluster-first strategy, audience-register guidance, and the rules for disambiguation, quoting, and thin evidence. | [synthesis.md](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/references/synthesis.md) |

**Note:** The skill's root file (SKILL.md) and its reference routing are authoritative; if any description here conflicts with the original file, the original governs.
