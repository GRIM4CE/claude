---
name: log-improvement
description: Log a small problem or improvement idea in the Improvements folder of the project's Obsidian vault, adding to an existing note before making a new one. Use without being asked when you notice a warning, a flaky test or CI check, an intermittent failure, a slow or awkward step, or a way to make development or deployment better, that the current task does not fix. Also use when the owner says to log an improvement, or rejects, files or closes one. Only for a project whose CLAUDE.local.md names a vault. Not for work to build (a Linear issue) or a look back on finished work (a retrospective).
---

# Log an improvement

Keeps the small things that are easy to lose: one note per problem in the vault's `Improvements/` folder, with a count of how often it comes back.

The `obsidian-vault` skill owns the vault: where it is, how to edit it, the standard frontmatter, file names, links and indexes. Load it first. This skill owns the extra keys, the matching rule and what each status means.

A project with no vault in its `CLAUDE.local.md` has no log. Put the observation in your report and go on; do not ask for a vault.

## What belongs here

- A warning that a tool prints and nothing fails on.
- A test or CI check that failed and then passed with no change.
- A command, server, connector or deployment step that fails only sometimes.
- A step that is reliably slow, awkward or easy to get wrong.
- An idea that would make development or deployment better.

Leave out:

- A problem your own change caused. Fix it.
- A problem the current task covers. Do it as part of the task.
- Work the owner wants built. That is a Linear issue.

Logging is not fixing. Write the note and go back to the task; do not widen the task or open an issue.

## Frontmatter

The standard keys of the `obsidian-vault` skill, then seven more, in this order. All are present, even when empty.

```yaml
---
title: Bare pnpm fails until mise trusts the checkout
description: pnpm stops with No version is set for shim until mise trust is run.
created: 2026-12-10
modified: 2026-12-10
type: improvement
status: open
tags: [mise, worktrees]
aliases: []
source: Where it was first seen (session, pull request or CI run)
kind: friction
area: development
impact: low
occurrences: 1
last_seen: 2026-12-10
ticket:
reason:
---
```

| Key           | Rule                                                                       |
| ------------- | -------------------------------------------------------------------------- |
| `created`     | The date first seen                                                        |
| `type`        | Always `improvement`                                                       |
| `status`      | `open`, `filed`, `fixed` or `rejected`; see "Status"                       |
| `tags`        | The tools involved                                                         |
| `kind`        | `warning`, `flake`, `intermittent`, `friction` or `idea`                   |
| `area`        | `development`, `testing`, `ci`, `deployment` or `agents`                   |
| `impact`      | `low`, `medium` or `high`                                                  |
| `occurrences` | Number of sessions or runs that hit it. One per session, however often     |
| `last_seen`   | `YYYY-MM-DD` of the latest sighting                                        |
| `ticket`      | The Linear id when `filed`. Otherwise empty                               |
| `reason`      | One sentence on why it was rejected. Required when `rejected`, else empty |

| Kind           | Meaning                                               |
| -------------- | ----------------------------------------------------- |
| `warning`      | A tool complains but nothing fails                    |
| `flake`        | A test or CI check fails, then passes with no change  |
| `intermittent` | Anything else that fails only sometimes               |
| `friction`     | Reliably slow, awkward or easy to get wrong           |
| `idea`         | Nothing is wrong, but it could be better              |

| Impact   | Meaning                                 |
| -------- | --------------------------------------- |
| `low`    | Noise                                   |
| `medium` | Costs a rerun or a few minutes          |
| `high`   | Blocks work or puts production at risk  |

| Area     | Covers                              |
| -------- | ----------------------------------- |
| `agents` | Agent sessions, skills, connectors  |

Write `occurrences` as a bare number and `last_seen` as a bare date, without quotes, so the Base sorts them.

## Body

```markdown
# <title>

What happens and what it costs, in the first lines.

## Evidence

The exact message, command, test name or run.

## Sightings

- 2026-12-10: where, and anything that differed.

## Possible fix

What might solve it, or "Not known".

## Related

- [[Improvements/+index|Improvements]]
```

## Log a sighting

### 1. Look for an existing note

Always do this first, across every status, `rejected` and `fixed` included.

1. Search the files of `Improvements/`, with the most distinctive part of the message first, then the tool, then a word or two from the problem.
2. Read the `+index.md` of `Improvements/` and any note that looks close.

It is the same problem when the cause is the same, or when the same tool gives the same message and nothing shows a different cause. When unsure, add to the existing note and say what differed.

### 2. Add to it, or create it

| Match              | Do                                                                                                  |
| ------------------ | --------------------------------------------------------------------------------------------------- |
| None               | Create the note, `status: open`, `occurrences: 1`, with the `obsidian-vault` skill's writing steps |
| `open` or `filed`  | Record the sighting                                                                                 |
| `rejected`         | Record the sighting. Do not raise it with the owner                                                 |
| `fixed`            | Record the sighting, set `status: open`, and tell the owner it came back                            |

To record a sighting, read the note just before editing it, since other sessions write here too. Then:

- Add one line under "Sightings".
- Raise `occurrences` by one and set `last_seen` and `modified`. Once per session.
- Add anything new to "Evidence" or "Possible fix". Change `impact` if the cost is different.
- If `description` changes, update the index entry.

### 3. Report

One line: what was logged or updated, and the note's path. Say nothing for a `rejected` match.

If the vault cannot be reached, do not stop the task. Put the observation in your report instead.

## Status

| Status     | Meaning               | Who sets it                                    |
| ---------- | --------------------- | ---------------------------------------------- |
| `open`     | Noted, not acted on   | Any agent, on creating or on a return          |
| `filed`    | Has a Linear issue    | Whoever files it, when the owner asks to       |
| `fixed`    | Solved                | Any agent, once the fix is merged and checked  |
| `rejected` | Left as it is on purpose | Only the owner's word                       |

- Never set `rejected` on your own. You may suggest it.
- A rejected problem that now costs much more: say so and ask whether to leave it. Do not reopen it yourself.
- On `rejected`, set `reason` to the owner's reason. If they gave none, ask.
- When filing, follow the **New issues** row of "Shared skills" in the project's `CLAUDE.md`, remove private details, and set `ticket`.

## The Base

`Improvements/Improvements.base` in the vault holds the views: Open, Recurring, By area, Rejected and Fixed. Its definition is [improvements.base](improvements.base) beside this file, shared by every project's vault. A change there reaches every project, so make one only on the owner's yes. Write it to the current project's vault and no other.

If the folder is missing, create `Improvements/` with its `+index.md`, add the folder to the root index, and write the Base. The folder's index links the Base under a `## Views` heading.

## Keep private details out

Evidence is often pasted output. Before writing, take out what the `obsidian-vault` skill keeps from notes.
