---
name: deliver-ticket
description: Build one ready Linear ticket of the project being worked on through to an open pull request - branch, build, checks, an independent review by the stickler agent, then the pull request. Use when the owner asks to build, deliver, pick up or work on a ticket. Never merges. Only for a project whose CLAUDE.md names plan-tickets as its planning skill under "Shared skills". Not for a project that names other planning or delivery skills; use those.
---

# Deliver a ticket

One ticket, one branch, one pull request. The owner asking for a ticket to be delivered is the yes to commit, push and open that pull request. The owner merges.

## The project's facts

"Shared skills" in the project's `CLAUDE.md` is a table of what differs between projects. The rows this skill reads are **Planning skill**, **Linear team**, **Pull request base**, **Branch names**, **Install**, **Widths**, **Wording only** and **After a merge**. If the section or a row is missing, use what `CLAUDE.md` says elsewhere. If it says nothing, ask the owner; never borrow another project's value.

If **Planning skill** names something other than `plan-tickets`, stop and use the project's own skills instead.

`<base>` below is the **Pull request base**.

## Steps

1. **Check it is ready.** The ticket must belong to the **Linear team**. Read it and hold it against "Ready means" in the `plan-tickets` skill. If it fails, say what is missing and stop. Stop too if a ticket blocking it is not Done.
2. **Start clean.** Fetch. Work in a worktree on a new branch from `origin/<base>`, named as **Branch names** says. Run the **Install** command. Move the ticket to In Progress.
3. **Build what the ticket says**, and nothing else. A small choice is yours: make it and list it in the pull request. If the ticket is wrong, or needs a fact, a package or a service it does not name, ask the owner. Put the answer in the ticket's description before going on.
4. **Check it.** Run everything `CLAUDE.md` asks for before work is done, the independent commands at the same time. For a changed screen, look at it in a browser at each of the **Widths**, with `loupe:ui-verify` where it is installed.
5. **Commit, then review.** Fetch, and bring the branch up to date with `origin/<base>`; if that changed anything, repeat step 4. Start a fresh `stickler` agent with the ticket id, the worktree path and `origin/<base>`, and nothing about how the build went. Fix what it finds and start a new one. After three failed rounds, stop and ask the owner.
   - Skip this step only for a diff that the **Wording only** row lets through. Say so in the pull request. Without that row, never skip it.
6. **Open the pull request** into `<base>` and move the ticket to In Review. Keep it short:
   - what changed and why, with the ticket id,
   - a screenshot of each changed screen,
   - which checks ran and how they came out, and what was not checked,
   - Stickler's verdict and rounds, or "Wording only",
   - the choices made along the way,
   - what is worth the owner's eye.
7. **See the GitHub checks through.** If one fails, fix it and repeat steps 4 and 5 for the new commit. Then hand over. Never merge.

## After the owner merges

1. Do what **After a merge** says, then move the ticket to Done.
2. **Keep what was learned.** A small problem goes through `log-improvement`. After two or more related tickets, run `retrospective`.

## The ticket's log

Comment on the ticket only when something blocked or changed the work, when Stickler fails it, and when the pull request opens. Three lines at most.
