# docs

**`evaluation-2026-11-18.md`** judges project-kit, as it stood at `23edcce`, against plain
Claude Code and eight published methods, for a creative person with QA or adjacent skills
who cannot build what they envision alone. vibe-kit starts from it.

**`sources-2026-11-18/`** holds the 24 pages it quotes, saved with curl on 2026-11-18: each
`.raw` is the page as fetched and each `.txt` its text. The permission-modes page, `pm.txt`,
has no `.raw`. Only the Spec Kit and BMAD pages carry a license that allows copying, so the
folder is kept out of this public repository by `.gitignore`, and the citations by file and
line work only on the owner's copy. The URLs below come from each page's canonical link, or
were confirmed on 2026-11-19 by matching the live page against the saved copy. The live
pages may have changed since they were saved.

| File | URL |
|---|---|
| `agentos` | https://buildermethods.com/agent-os |
| `aos_concepts` | https://buildermethods.com/agent-os/concepts |
| `aos_file-structure` | https://buildermethods.com/agent-os/file-structure |
| `aos_gh` | https://github.com/buildermethods/agent-os, its README |
| `aos_shape-spec` | https://buildermethods.com/agent-os/shape-spec |
| `aos_workflow` | https://buildermethods.com/agent-os/workflow |
| `agents` | https://agents.md |
| `bfirst` | https://docs.bmad-method.org/start/build-your-first-change/ |
| `bhow` | https://docs.bmad-method.org/start/how-bmad-works/ |
| `bmad` | https://github.com/bmad-code-org/BMAD-METHOD, its README |
| `bplan` | https://docs.bmad-method.org/plan/choose-a-planning-path/, saved as a redirect notice only |
| `bp` | https://code.claude.com/docs/en/best-practices.md |
| `hooks` | https://code.claude.com/docs/en/hooks-guide.md |
| `mem` | https://code.claude.com/docs/en/memory.md |
| `pm` | https://code.claude.com/docs/en/permission-modes.md |
| `cline` | https://docs.cline.bot/best-practices/memory-bank |
| `harper` | https://harper.blog/2025/02/16/my-llm-codegen-workflow-atm/ |
| `kfeat` | https://kiro.dev/docs/specs/feature-specs/ |
| `khooks` | https://kiro.dev/docs/hooks/ |
| `kiro` | https://kiro.dev/docs/specs/ |
| `ksteer` | https://kiro.dev/docs/steering/ |
| `sdd` | https://github.com/github/spec-kit/blob/main/spec-driven.md |
| `speckit` | https://github.com/github/spec-kit, its README |
| `sw` | https://simonwillison.net/2025/Sep/30/designing-agentic-loops/ |

**`evaluation-corrections-2026-11-19.md`** lists five errors found in the evaluation on
2026-11-19 by checking it against the saved source pages. Read it with the evaluation.

**`session-design-2026-11-20.md`** is the design brief: what vibe-kit must do for its
reader, and the test every file and rule in vibe-kit is judged against. Approved by the
owner on 2026-11-23.

**`kit-test-2026-11-24.md`** records the first run of `kit/` inside Claude Code: what
worked, what failed, and what was not tested.

**`going-live-2026-12-04.md`** works the brief's question 7, going live: what the brief
already said, the decisions on it, and the proposed section for `kit/CLAUDE.md`.

**`sandbox-2026-12-09.md`** works the brief's question 6, the sandbox: what Anthropic's
sandbox page says, the decisions, the open question on credential files, and the test that
showed the kit's setting takes effect. The page is saved in `sources-2026-12-09/`, on the
owner's disk only, from https://code.claude.com/docs/en/sandboxing.md.

**`pitfalls-research-2026-11-20.md`** is the evidence for the pitfalls of raw agentic AI
coding, gathered 2026-11-20 for the session design brief: 21 pitfalls and two more, each
with a verdict and its sources. Its pages are in `sources-2026-11-20/`, on the owner's disk
only. Their URLs are in that file and not yet listed here.

**`handoff-2026-11-19.md`** is everything from the session that started vibe-kit, written out
so that a session starting cold here can resume without the conversation.
