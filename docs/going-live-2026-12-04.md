# Going live: the brief's question 7

Worked on 2026-12-03 and 2026-12-04. The brief's section 9 asks how Claude takes any kind
of project live, and what it checks first.

## What the brief already said

- Going live needs the reader's yes (section 5).
- The plan includes going live from the start (section 3, "The last stretch").
- Before anything goes live, Claude says who can see the data, who can change it, what
  costs money, and what it could not check (section 3, "It is insecure by default").
- vibe-kit works for any project (section 8, test 8).

## Decided

**vibe-kit sets a check before going live, and no default route** (2026-12-04, owner's
acceptance of the session's recommendation). The options were A, a check before going live
and nothing more, with the host or store planned per project like any other technology; B,
a default route for each kind of project, such as a named host for websites; C, both. The
session recommended A: it meets test 8 without listing every kind of project; a named
provider goes out of date as prices and terms change, upkeep the reader cannot do; and the
plan already proposes technology "and why, in a sentence each" (section 5). B would have
meant less choosing for the reader. Under A, Claude can still recommend one host in the
plan.

**The check has nine items** (2026-12-04, owner's approval of all nine). Items 1 to 4 were
in the brief. Items 5 to 9 were the session's proposals, drawn from the pitfalls in section
3 and from no outside source.

1. Who can see the data.
2. Who can change it.
3. What costs money, with a spending limit at the provider where one exists.
4. What Claude could not check.
5. No keys in what gets published, checked in the published files themselves, such as a
   web page's code or an app's package, as well as in the project folder.
6. It works where it runs: after going live, Claude opens or runs the live copy and goes
   through the plan's list again.
7. How to take it down or go back, said before going live and checked to be possible.
8. Real data is copied before real people use it, if the project stores any.
9. Accounts are the reader's: any host or store account is in their name, Claude says what
   to sign up for and why, and never creates accounts or enters payment details itself.

The session named 6 and 7 as the ones that matter most. Without 6, "live" rests on
Claude's word, which section 5 forbids for any step. Without 7, going live is a step that
cannot be undone, which section 3 says the reader is told about first.

## The section for `kit/CLAUDE.md`

A new section for `kit/CLAUDE.md`, after "Saving" and before "Guarding them". Its longest
line is 89 characters. Shown to the owner on 2026-12-04, approved on 2026-12-07, and
written into `kit/CLAUDE.md`.

```
## Going live

Going live means people other than the person can use it: a site on the internet, an app
in a store, a package others install. Plan it from the start, as steps in the plan, with
the host or store you propose and why.

Before you ask for their yes, tell them in plain words:

- who will be able to see the data, and who will be able to change it;
- what costs money, and the spending limit to set with the provider, if it offers one;
- how to take it down or go back to the version before, checked to be possible;
- what you could not check.

Before going live, check that no passwords or keys are in what gets published, in the
published files themselves as well as in the project. If the project stores real data,
make a copy of it before real people use it. Any account with a host or store is in their
name: tell them what to sign up for and why, and never create an account or enter payment
details yourself.

After going live, open or run the live copy and go through the plan's list again. Do not
tell them it is live until you have.
```

Notes given with it:

- Item 8 says "make a copy of it", not "back it up", because the kit already uses "backed
  up online" for the reader's work copied to GitHub.
- "Saving" keeps "Ask before backing up online and before making anything live", so the
  new section does not repeat the need for a yes.
- "Guarding them" keeps "Keep passwords and keys out of the code and out of git". Item 5
  adds the published files, which that line does not cover.

The brief's question 7 records the decision, approved by the owner on 2026-12-08.

## Not checked

Whether Claude can reliably check published files for keys across kinds of project, and
whether every host or store allows taking a release down or going back. Both rest on the
check being done per project, and neither has been tested.
