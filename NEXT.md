# Where we are

**This is the working state for building vibe-kit. The kit itself is in `kit/`.**

> **Read this before acting on anything below.** Every fact in this file is dated and may
> be stale. It records what was true when it was checked, not what is true now. Re-check
> first:
>
> ```sh
> git ls-remote --heads --tags origin       # what GitHub actually has
> git fetch -q origin && git rev-list --left-right --count origin/main...main   # left = behind, right = unpushed
> git status -sb
> ```

Updated 2026-12-12 01:08 UTC. Working state for vibe-kit, a fork of project-kit
(github.com/fbonds/project-kit) aimed at being the best practice for solo vibe coding with
Claude Code. **Read `docs/handoff-2026-11-19.md` next.** It holds everything from the
session that started this repository: the owner's goal and its definition in their words,
the decisions, what was rejected, and the lessons so far. Then report what is in flight and
what is uncommitted, and wait for the owner.

## Standards

In `CLAUDE.md`, which holds the only copy.

## Traps

The six from the first session are in the handoff, under "Lessons from this session". Move
them here when this file's structure is settled.

- **macOS writes `.DS_Store` into folders opened in Finder.** One appeared at the root of
  this repository on 2026-11-19. `.gitignore` excludes it since 2026-11-19. Stage by path
  anyway.
- **The "none of the others" trap recurred after it was recorded.** On 2026-11-19 two such
  claims in the evaluation failed against the pages it cites: `mem.txt:564` dates memory
  files, and `sdd.txt:391-401` records dated amendments. Grepping for a quote confirms the
  quote exists. It does not find the passage that contradicts the claim. Search the cited
  page for the opposite claim too.
- **A URL taken from a saved docs page can be a link to another page.** Taking the first
  `code.claude.com/docs/en/*.md` link in each saved Anthropic page gave the wrong URL for
  all four, on 2026-11-19. Each page's first heading identified it, and fetching the live
  URL confirmed it.
- **A test of `kit/` run by the owner carries the owner's global instructions.** To test
  without them, put `"claudeMdExcludes": ["/Users/fletcher/.claude/CLAUDE.md"]` in the test
  project's `.claude/settings.local.json`. The setting needs the full path. Verified on
  2026-11-24 against the session record.
- **A test sentence can land in the wrong session.** On 2026-11-24 the setup sentence was
  pasted into an open session in `~/code/vibe-kit-test` instead of the new folder, and
  Claude worked there. Before pasting a test step, check the folder in the session's
  header.
- **A settled decision was offered again as an option.** On 2026-11-20 the session asked
  whether changes to text should still be shown as a diff, after Decided had recorded "the
  diff available and not required". The owner caught it. Before offering options, read
  Decided for the point being asked.

## Decided, do not redo

**vibe-kit starts fresh from project-kit's `template/`** (2026-11-18, owner's decision).
No history, no root working files and no `docs/` from project-kit. The owner creates the
public GitHub repository and pushes.
Replaced in part on 2026-11-21: `template/` is raw material, not the base. See the entry
on the brief defining vibe-kit.

**The evaluation lives here, as vibe-kit's starting document** (2026-11-18, owner's
decision on the session's recommendation). project-kit's README presents that kit as
complete, and a critique in its `docs/` would sit against that.

**A benchmark article and the five-item proposal based on it were dropped** (2026-11-18,
owner's decision). The owner said not to do any of it and to forget the article. Do not
raise it again unless the owner does.

**The evaluation's gaps are accepted, as corrected, and its path is reordered**
(2026-11-19, owner's decisions on the session's recommendations). The owner accepted the
seven gaps in `docs/evaluation-2026-11-18.md` with the corrections in
`docs/evaluation-corrections-2026-11-19.md`, with gap 4 ranked above gap 3: it affects the
approval in every session, and gap 3 affects examples read once. The path runs in this
order, numbered as in the evaluation: 5, approve the proposal and the observed behaviour,
with the diff available and not required; 6, a size budget for the state file; 2, a light
build loop; 1, measurement, extended to test building as well as keeping state; 3, rules
that must always hold moved into deny rules and tested hooks; 4, examples and Traps
questions rewritten for the reader. Reason: 5 and 6 are small and need no measurement, and
the harness designed in project-kit-harness tests keeping state, not building. Path work
starts after the first commit and push, so that `git diff` shows what vibe-kit changed in
project-kit's files. Its start was replaced on 2026-11-20 by the session design brief,
below.

**`docs/sources-2026-11-18/` stays out of the public repository, and the rest of `docs/` is
published** (2026-11-19, owner's decision on the session's recommendation). A search of the
saved pages for license notices on 2026-11-19 found an MIT license only on the six Spec Kit
and BMAD pages. The other 18 carry a copyright notice or none. The folder is ignored, and
`docs/README.md` lists each page's URL in its place. The handoff is published with its two
absolute home paths shortened to `~/code/project-kit`. The owner's name and email are
already public in project-kit's commit history, and the owner did not ask to switch
commits to GitHub's noreply address.

**A session design brief comes before any edit to `template/`, and path step 5 is folded
into it** (2026-11-20, owner's decision on the session's recommendation). This replaces
the start of the path order above, which put step 5 first as an edit to rule 10. The owner
asked "Are we still on track with the creative person who doesn't have coding skills to
effectively build code projects?" and said "What we are not trying to do is recreate
project-kit." The session found it was about to patch project-kit's wording in place, and
that project-kit's report shape and examples use release-engineering terms this reader
does not use. The brief describes a session from the reader's side and is the test for
keeping, rewriting or dropping each project-kit file. The rest of the path order stands
until the brief says otherwise.
Its test for project-kit's files was replaced on 2026-11-21, below.

**The brief defines vibe-kit on its own terms and does not judge project-kit's files**
(2026-11-21, owner's decision on the session's recommendation). The owner asked why the
outline mentioned project-kit. Judging project-kit's files keeps project-kit as the base,
and vibe-kit would become an edited copy of it. project-kit is one source of ideas among
those the evaluation read. Its practices that fit this reader can be taken over, and
nothing stays because it is in `template/`. What happens to `template/` is a later,
separate item.

**The brief's decisions stand as written in it** (2026-11-23, owner's approval, section by
section). Three change past practice. For vibe-kit's reader, Claude backs up online after
the reader says yes, which reverses project-kit's rule that only the owner pushes. The
reader does not have to remember an opening phrase. vibe-kit is tied to Claude Code: where
the platform has a feature, vibe-kit uses it. This repository's own rule stays: never
push, the owner pushes.

**`template/` is replaced, not edited** (2026-11-23, owner's decision on the session's
recommendation). Each of its four files was judged against the brief's section 8. None
passes as it is. `CLAUDE.md` is rewritten: its report shape uses terms the reader does not
use, it repeats the standards, and it asks for diff approval and owner-only pushes.
`NEXT.md` is rewritten as a state file in plain words, with the standards moved out, the
Traps questions dropped, a size limit, and Cline's "what works, what's left, known issues".
`HOWTOSAVESTATE.md` is dropped: it depends on the reader saying "save state", and its steps
become work Claude does after each approved step. `.claude/settings.json` is kept as the
seed: the `git push` deny becomes an ask rule, the staging denies stay, and deny rules for
destructive commands and secret files are added. `template/` stays as reference until its
replacements exist, then is deleted. vibe-kit does not keep project-kit's layout. Its own
files go in `kit/`, since this repository's root `CLAUDE.md` is the working file for
building vibe-kit.

**`kit/` replaces `template/`, and the root `CLAUDE.md` holds this repository's own
rules** (2026-11-23, owner's approval). `kit/` has `CLAUDE.md`, `.claude/settings.json`
and a `PROGRESS.md` starter, each approved by the owner. `HOWTOSAVESTATE.md` was dropped.
The root `CLAUDE.md` took in the standards, the check-report shape, the save-state
procedure and the Writing rules, so `template/` could be deleted. They stay separate from
the kit's rules: this repository keeps diff approval and owner-only pushes, and the kit's
reader has neither.

**The first reply moves the work forward** (2026-11-24, owner's decision). The owner,
verbatim: "I'd like it's initial query to be either a query about what the user would
like to build - populating next - or an offer to continue working on the project
previously defined there. The presumption for this level of user should be they want to
drive a nail, vibe kit is the hammer. They don't want to be asked if they're on the right
job site. If we were driving nails last session, let's resume driving nails seamlessly."
Saved, backed up online and live come up in the first reply only when something needs the
reader's attention (owner's yes on the session's recommendation). The brief's section 5
and `kit/CLAUDE.md` were changed to match.

**vibe-kit is set up by pasting one sentence into Claude Code, and the README is for the
reader** (2026-11-24, owner's decisions). A plugin was ruled out: the documentation lists
no way for one to supply `CLAUDE.md`, permission rules or settings. The sentence, in
`README.md`, has Claude copy `kit/`'s three files from GitHub, and was tested in two fresh
folders on 2026-11-24, recorded in `docs/kit-test-2026-11-24.md`. The README leaves out
the kit's limits. The owner, verbatim: "don't trouble them with "What it cannot do"
section. It'll work as good as it works. We've done what we can." The limits stay recorded
in `docs/`.

**The kit sets the fullscreen renderer** (2026-11-25, owner's decision on the session's
recommendation). On the default renderer, focus view did not hide edits: the reader saw
full diffs. Setting it overrides a reader's own renderer choice inside their vibe-kit
project. A project file accepts the setting, tested; that it overrides a user on the
default renderer is not tested and rests on the documented order. Recorded in
`docs/kit-test-2026-11-24.md`.

**The kit starts every session in plan mode, and every plan ends by naming the option to
choose** (2026-11-26, owner's approval). `kit/.claude/settings.json` sets
`"permissions": {"defaultMode": "plan"}`, so nothing is built until the reader approves a
plan, at least at the start of a session. Claude Code's own approval prompt offers "Yes,
and use auto mode", "Yes, manually approve edits" and "Tell Claude what to change", so
`kit/CLAUDE.md` now ends every plan with: "To go ahead, choose **Yes, and use auto mode**.
To change something, choose **Tell Claude what to change**." It also tells Claude to go
back into plan mode before planning each later task.

**Moving on counts as yes** (2026-11-28, owner's decision on the session's
recommendation). In the plan-mode test, Claude saved a result the owner had not called
done, when the owner approved the next plan, and told them. That is now the rule, in
`kit/CLAUDE.md` and the brief's section 5.

**The brief's open questions are taken in the order 4, 7, 6, 5, 3, 1** (2026-12-02,
owner's approval of the session's recommendation). Questions 2 and 8 were already decided.
Reasons: 4 is small, needs no measurement, and pays off in every session. 7, going live,
comes before 6, the sandbox, because the brief's line 171 says the sandbox limits which
network hosts commands reach, and going live reaches outside hosts. 5, measurement, stays
before 3, enforcement, as the path above already ordered them. 1 changes nothing the reader
sees; move it before 5 if the owner wants 5 to compare against other methods as well as
plain Claude Code.

**The kit's state file stays under 200 lines** (2026-12-02, owner's approval). When it gets
close, replaced decisions and the detail of finished work move to `HISTORY.md`, with one
line in `PROGRESS.md` saying they are there. Current decisions, what works, what is left,
what is known to be wrong, and lessons stay. The number comes from
`docs/sources-2026-11-18/mem.txt`, saved 2026-11-18 and not re-checked: line 90 targets
under 200 lines per `CLAUDE.md`, and lines 550-552 limit `MEMORY.md` to its first 200 lines
or 25KB. Written into `kit/CLAUDE.md` under "Keeping state". Instructed, not enforced, and
untested. A hook that counts lines is a candidate for question 3. The `kit/PROGRESS.md`
starter line "A replaced decision stays, with a line saying what replaced it and when" was
left as it is: it stays true until the move.
Replaced in part on 2026-12-02: the limit is 200 lines and 25 KB. See the next entry.

**The kit's state file stays under 200 lines and 25 KB** (2026-12-02, owner's decision on
the session's recommendation). A line count alone depends on wrapping: a file written one
paragraph per line can stay under 200 lines and grow several times larger. Anthropic's
memory limit counts both, "the first 200 lines or the first 25KB, whichever comes first"
(`docs/sources-2026-11-18/mem.txt:550`). Everything else in the entry above stands.

**vibe-kit sets a check before going live, and no default route** (2026-12-04, owner's
acceptance of the session's recommendation). The host or store is planned per project, like
any other technology in a plan. A named default goes out of date as prices and terms
change, and listing a route for every kind of project fails the brief's test 8. Options,
reasons and what was ruled out are in `docs/going-live-2026-12-04.md`.

**The check before going live has nine items** (2026-12-04, owner's approval of all nine):
who can see the data; who can change it; what costs money, with a spending limit; what
Claude could not check; no keys in the published files; the live copy checked against the
plan's list; how to take it down or go back, checked to be possible; a copy of real data
before real people use it; and accounts in the reader's name, never created or paid for by
Claude. Listed in full in `docs/going-live-2026-12-04.md`.

**The kit turns the sandbox on; on Linux and WSL2 Claude checks for its two packages; and
the retry outside the sandbox stays on** (2026-12-09, owner's approvals of the session's
recommendations). Shown on 2026-12-09 to take effect from a project's shared settings
file. Options, reasons, known gaps and the test are in `docs/sandbox-2026-12-09.md`.

**Credential files stay readable to sandboxed commands** (2026-12-11, owner's choice of
option B, the session's recommendation). Option A, denying reads of `~/.ssh` and cloud
credential files with `sandbox.credentials` and `Read(...)` deny rules, was ruled out: it
breaks `git push` over SSH on Linux and WSL2 (sandbox page line 977), sends deploy tools to
the retry outside the sandbox, and has no end to its list of files. Reason for B: a key
read does no harm unless it leaves the machine, and the sandbox's closed network and auto
mode's classifier both stand in the way. Cost: a key is one layer more exposed than
Anthropic's example, which denies `~/.aws/credentials` and `~/.ssh` (lines 415-428). No
settings change.

**New online backups use an HTTPS address, not SSH** (2026-12-11, owner's choice of option
A, untested). On macOS the sandbox can block git over SSH (sandbox page line 966). Written
into `kit/CLAUDE.md` under "Saving" in `7b3e2fb`, as: "When you set up backing up online,
give it an HTTPS address, not SSH. On macOS the sandbox can block SSH, and HTTPS needs no
key to set up." The owner chose it without seeing the wording first. Ruled out: B, saying
nothing, which leaves each SSH push on macOS to fail and be retried outside the sandbox.
Untested, and offered as a test the owner declined for now: whether an HTTPS push works
inside the sandbox on macOS, since git's password helper reads the keychain and the page
does not say whether the sandbox allows that. If it does not, HTTPS fails as SSH does and
the sentence gains nothing. The test needs a push to a real GitHub repository, such as a
private one made for it and deleted after, which is the owner's call.

**Do not alter project-kit in any way** (2026-12-14, owner's decision). The owner,
verbatim: "project-kit has radically changed since this effort started. No cleanup there
should be done. Do not alter project kit in any way. Any pending work there is now null
and void." This withdraws the queued cleanup of the vibe-kit entry in project-kit's
`NEXT.md`, and the handoff's notes on project-kit's unpushed commits and that entry. Facts
recorded here and in the handoff about project-kit describe it as it was in November 2026,
not as it is now. Reading it is not forbidden by this, but nothing here depends on it.

## In flight

**Question 4 is done.** The brief records it in sections 7 and 9 as of 2026-12-03, with
the owner's approval.

Also stale in the brief: question 6 says the permission mode is open. Plan mode was
decided on 2026-11-26. Fix it when question 6 is taken, or sooner if the owner says.

**Question 6 is done.** `docs/sandbox-2026-12-09.md` and the brief's question 6 record all
its decisions, approved by the owner on 2026-12-14.

**Question 7 is done.** `kit/CLAUDE.md` has a "Going live" section, approved by the owner
on 2026-12-07, and the brief's question 7 records the decision, approved on 2026-12-08.
The work is in `docs/going-live-2026-12-04.md`. On 2026-12-07 `diff` showed the section in
`kit/CLAUDE.md` identical to the approved text in that file, and showed a difference when
one word in a scratch copy was broken. On 2026-12-08 the brief's entry matched the approved
draft the same way.

`docs/going-live-2026-12-04.md` was brought up to date on 2026-12-09, with the owner's
approval of three edits: it now records the section and the brief's entry as approved.

**The owner has not decided whether this repository has a line width.** No width is
written in vibe-kit's files. Measured on 2026-12-02, its wrapped files run mostly to 91
characters, with 17 lines at 92 and 3 at 93. project-kit checks its README with
`awk '!/^\|/ && !/^\[[^]]*\]: / && length>93' README.md` (`TRAPS.md:131` there). The
session asked whether to write "wrap prose at 92, check for lines over 93" into
`CLAUDE.md`, or stop treating width as a check. Not answered. Width has no effect on the
kit's reader, since `kit/CLAUDE.md` says nothing about it. It did matter to the state-file
limit, which is why that limit counts 25 KB as well as 200 lines.

**The plan-mode test is finished.** Its results are in `docs/kit-test-2026-11-24.md`. Still
open from it: the plan-ending line falls below the fold of Claude Code's plan box. One
possible fix, not yet proposed, is to put the line at the top of the plan as well.

**`kit/` was tested in a real session** on 2026-11-23 and 2026-11-24. The results are in
`docs/kit-test-2026-11-24.md`. Five test folders remain on the owner's disk, outside this
repository, listed with `ls -d` on 2026-11-24: `~/code/vibe-kit-test`, its stand-in backup
`~/code/vibe-kit-test-remote.git`, and `~/code/vibe-kit-test2`, `-test3` and `-test4`, all
five still present by `ls -d` on 2026-12-12 at 01:08 UTC. Each of the last three has a
`.claude/settings.local.json` that excludes the owner's global `CLAUDE.md`. Keep them or
delete them as the owner chooses.

**The session design brief is complete and approved,** `docs/session-design-2026-11-20.md`,
approved section by section by the owner on 2026-11-21 and 2026-11-23. It holds the reader,
the owner's answers and the decisions under Decided, so they are not repeated here.

**`.gitignore` now excludes every `docs/sources-*/` folder** (2026-11-21, owner's approval),
in place of `/docs/sources-2026-11-18/` alone. On 2026-11-21 `git check-ignore` matched
files in both source folders, and `docs/pitfalls-research-2026-11-20.md` was not ignored.
`docs/sources-2026-11-20/` holds 89 files, 22 MB, on the owner's disk only.

The first commit, `daacda6`, was pushed by the owner on 2026-11-20. At 00:48 UTC
`git ls-remote` showed GitHub `main` at `daacda6`, `gh repo view` showed the repository as
public, and the GitHub API listed `docs/` without `sources-2026-11-18/`. The first commit
holds:

- `.gitignore`: excludes `.DS_Store` and `docs/sources-2026-11-18/`.
- `template/`: project-kit's four template files at `23edcce`, copied unchanged.
- `docs/evaluation-2026-11-18.md`: the evaluation of project-kit. The owner accepted its
  gaps, as corrected, and reordered its path on 2026-11-19. See Decided.
- `docs/evaluation-corrections-2026-11-19.md`: five errors found in the evaluation on
  2026-11-19 by checking it against the saved pages.
- `docs/handoff-2026-11-19.md`: the first session's handoff.
- `docs/README.md`: the index of `docs/`, with the URL of each saved source page.
- `CLAUDE.md`: vibe-kit's working file, approved and written on 2026-11-19. The owner opens
  each session with "Read CLAUDE.md and comply".
- This file.

Ignored, and kept only on the owner's disk: `docs/sources-2026-11-18/`, the 24 source pages
the evaluation quotes, in 47 files. Each page has a `.raw` and a `.txt`, except `pm`, which
has only a `.txt`. On 2026-11-19 `git status --ignored` listed those 47 files and
`.DS_Store` as ignored, and nothing else.

## Queued, unscheduled, and not to be started unprompted

These are the next steps, in order. Raise them one at a time. Do not begin any without the
owner's approval.

1. The brief's open questions, in its section 9, in the approved order 4, 7, 6, 5, 3, 1
   (see Decided). Questions 4, 7 and 6 are done. Question 5, measurement, is next.

The cleanup in project-kit that was item 2 is withdrawn: see Decided, 2026-12-14.

## Committed, pushed, released: three separate questions

As of 2026-12-12 01:08 UTC. Re-check with the block at the top of this file.

**Uncommitted.** Nothing staged is left: this update, question 6's records in
`docs/sandbox-2026-12-09.md` and the brief, and the project-kit decision are committed
together, at the owner's request on 2026-12-14. Not yet approved and not written: the
`docs/README.md` line describing the sandbox doc as holding "the open question on
credential files", proposed to become "the decisions, including credential files and
HTTPS remotes".

**Unpushed.** Nothing before this update: the owner pushed `7b3e2fb`, and on 2026-12-12 at
01:08 UTC `git ls-remote` showed GitHub `main` at `7b3e2fb`, 0 behind and 0 ahead after a
fetch. The commit that holds this update will be unpushed once made.
This snapshot goes stale with the next commit. The `rev-list` line at the top answers it.

**Unreleased.** Nothing released.

## Open, not blocking

