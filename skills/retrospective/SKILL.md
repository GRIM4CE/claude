---
name: retrospective
description: Look back on a body of work that took two or more Linear issues through refinement or a build, usually right after a project merges into the main branch, or when the owner asks for a retrospective or a retro. Reads the Linear issues and comments, the pull requests and CI, the commits to the records and process files, and the session transcripts, decides whether anything is worth keeping, and writes a note in the project vault's Retrospectives folder only if so. Only for a project whose CLAUDE.local.md names a vault. Not for a single issue.
---

# Retrospective

Writes one note to `Retrospectives/` in the project's vault through the `obsidian-vault` skill, which owns the frontmatter, the file name rules and the folder index. This skill owns the evidence, the decision to write and the note's shape.

The model is the oldest retrospective in that folder. Read it before drafting. In a vault with none, the shape in step 5 is enough.

## The project's facts

"Shared skills" in the project's `CLAUDE.md` is a table of what differs between projects. A name in **bold** below is a row of it. If the section or a row is missing, use what `CLAUDE.md` says elsewhere. If it says nothing, ask the owner; never borrow another project's value.

## Gotchas

- **Two or more issues.** One issue's story is in its own comments. A retrospective is for the pattern across several.
- **Deciding not to write is a result.** If the evidence shows nothing worth keeping, write no note. Tell the owner what you checked, and stop.
- **Evidence, not memory.** Every claim cites something you read: an issue comment, a review comment, a pull request, a CI run, a commit, a session. Say how you counted, and that counts are approximate. Never invent a number or a quotation.
- **Proposals, not decisions.** The note proposes changes; it decides none. Do not edit a decision record, `CLAUDE.md`, another process file, a skill or an issue during the retrospective. A rule changes the way the project's `CLAUDE.md` says, and only on the owner's yes.
- **Read before you add.** An earlier note in `Retrospectives/` may cover part of the same work. Link it and add only what is new; do not repeat its findings.
- **Keep private details out.** Transcripts are full of them. Quote around what the `obsidian-vault` skill keeps from notes, or leave the line out.
- **Read only.** Linear, GitHub, the repository and the transcripts are evidence. The vault note is the only thing this skill writes until the owner agrees to a follow-up.

## Steps

1. **Define the scope.** List the issues of the **Linear team**, the project and milestone, the branches, the pull requests and the dates. Confirm there are at least two issues. If a session in scope is still working, say so and ask the owner whether to wait.
2. **Collect evidence.**
   - **Linear.** For each issue, `get_issue` for its status and relations, and `list_comments` for review rounds, corrections, decisions, hurdles, parking comments and splits. **Work log** names the comments the project's own skills write, if they do. The project's status updates with `get_status_updates`, if it has any.
   - **GitHub.** `gh pr list --state all --search "<issue id>"` for each issue, then `gh pr view <number> --comments` and `gh pr checks <number>`. `gh run list --branch <branch>` for the CI history of each branch.
   - **Repository.** What changed under the work: `git log --stat <first-date>..<last-date> -- <process files>`, with **Process files** as the paths. Note every record added or superseded, and every change to the process files that landed while an issue waited or was built.
   - **Sessions.** Use `mcp__ccd_session_mgmt__search_session_transcripts` and `list_sessions` where the client has them. Otherwise search the transcript folders under `~/.claude/projects/` for the main checkout and its worktrees. Read only this project's sessions. Search for the issue ids and branch names, then read the sessions around the events in step 3. Note any memory note a session saved during the work: it usually marks a correction.
   - **Vault.** Earlier notes in `Retrospectives/` whose scope overlaps.
3. **Look for these.** Each is a finding only if you can cite it.
   - A build that stopped and brought a question to the owner, or a question raised on a Ready issue.
   - A review before or after the build that took more than one round, or the same kind of question on more than one issue.
   - A short path that was later sent through the full one.
   - An issue found stale when it was picked up, and what made it stale.
   - An issue that was split, parked, reopened, canceled or folded into another.
   - CI that failed more than once for the same cause, or a pull request that took several review rounds.
   - A moment where the owner corrected the approach, or a session redid work.
   - A record added or superseded, or a process file changed, during the work.
   - A refinement or delivery step that cost much more than it caught.
   - An at-risk or off-track status update, or a plan that changed.
4. **Decide.** If none holds, take the "deciding not to write" exit from the gotchas. Otherwise go on.
5. **Draft the note** with the `obsidian-vault` skill's "Writing a note" steps. Name it for what it found, as the model is, not for the dates. Check the name is free first. Use the vault's standard frontmatter with `type: retrospective`, `status: draft`, tags that reuse existing ones, and `source` naming the sessions and issues read. Follow the model's shape:
   - **Conclusion** first: the numbered causes, and the one change with the most leverage.
   - **What happened**, in order, with the evidence for each event.
   - **Root causes**, one heading each: what the written rules or tools said, and why that produced the friction.
   - **What to change**, ranked by how much of the friction each would have removed. Mark each as a proposal, and say which would need a new record.
   - **Not checked**: the evidence you could not read or chose not to.
   - **Related**: the folder index, earlier retrospectives and any vault note the findings rest on.
6. **Verify.** Read the note back, check the frontmatter keys are all present and in order, and check that the file each link you added names exists. Add the note to `Retrospectives/+index.md` with its title and description, and set the index's `modified`.
7. **Report.** Give the owner the note's path and its three most important findings. Then ask through the question tool which proposals to act on, with your recommended one first. For each yes, propose a decision record, file an issue as **New issues** says, or plan a project with the **Planning skill**, as fits, and add the record or issue to the proposal's line in the note, setting `modified`.
