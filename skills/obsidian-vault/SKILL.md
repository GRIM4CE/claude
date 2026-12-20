---
name: obsidian-vault
description: Read, write, file, move and delete notes in the Obsidian vault of the project being worked on (its "second brain"), keeping standard frontmatter and a +index.md in every folder. Use when the owner says "put this in my second brain", "save this to the vault", "add a note", asks for findings, a design, a future plan or a handoff to be written up (as a document, an artifact or anything else), or asks to find, read, move, rename, file or delete something in Obsidian, and whenever work reads or writes a retrospective. Only for a project whose CLAUDE.local.md names a vault; ideas for the Personal vault go through braindump. Decision records live in the repository, not here.
---

# Work in the Obsidian vault

The vault is the owner's second brain for the project being worked on. Each project has its own. The goals, in order:

1. Writing is quick.
2. The right note is easy to find.
3. A note is easy to read once found.

## Where the vault is

- The path and vault name are in `CLAUDE.local.md` at the repository root, under "Obsidian vault".
- That file is not tracked, because the path is specific to one machine.
- A worktree may lack the file. Then read it from the main checkout: `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`.
- A worktree's copy can be out of date. If the folder it names does not exist, use the main checkout's entry.
- If neither gives a folder that exists, ask the owner for the path; do not guess, and do not look through other folders for it.
- Never write the path into a tracked file.

## Only this project's vault

Work only in the vault the current project names. Never read, search, list, link to or change another project's vault, even when its path is known or a note points there. When the work needs something from one, say what is needed and ask the owner to bring it over.

## Reading and writing

Notes are plain files. Search, read, create and edit them with the ordinary file tools, frontmatter and indexes included.

- **Never use the `obsidian` command for these.** It opens the Obsidian app when it is closed, which interrupts the owner.
- Before creating a note, check that its path is free.
- After writing a wikilink, check that the file it names exists.

## Moving, renaming and deleting

These always go through the official `obsidian` command (Obsidian 1.12 or later), and open the app. It updates the wikilinks that point at the note and sends deletes to the system trash, where the owner can restore them. A shell `mv` or `rm` does neither, so never fall back to one.

| Task        | Command                                |
| ----------- | -------------------------------------- |
| Move        | `move path=<path> to=<folder or path>` |
| Rename      | `rename path=<path> name=<new name>`   |
| Delete      | `delete path=<path>`                   |
| Check links | `backlinks path=<path>`, `unresolved`  |

- Run `obsidian help <command>` before the first use of a command. The help output wins over this file where they differ.
- Put `vault=<name>` first on every command, with the name from `CLAUDE.local.md`. Without it the command acts on whichever vault is active. Put quotes around values that contain spaces.
- If `obsidian` is not found, or it answers that the command line interface is not enabled, stop. Tell the owner to turn it on in Obsidian under Settings, General, Command line interface, and to register it.
- "Vault not found" means the vault is not open in Obsidian.
- **Never pass `permanent` to `delete`** unless the owner asked for that exact note to be removed for good in this conversation.
- Never run `eval`, `plugin:install`, `plugin:uninstall`, `theme:*`, `sync` or `publish:*` unless the owner asks.

Moves and renames:

- Before one, check that "Automatically update internal links" is on: `.obsidian/app.json` in the vault must hold `"alwaysUpdateLinks": true`. When it is off, the links are left broken and the command hangs on a prompt inside the app. Ask the owner to turn it on under Settings, Files and links. Do not edit the setting yourself.
- After one, run `unresolved`. If a link broke, fix it and say so.
- A rename changes the file name and the links to it, not the frontmatter. Set `title` to the new name, and update the index entry.
- Obsidian may rewrite a link it updates to its shortest form, such as `[[Note]]` for `[[Folder/Note]]`. That is fine; leave it.

## Structure

```
+index.md          Root hub: one line per folder, linking its +index.md
Inbox/             Anything with no obvious home. No filing decision at write time
Grand Plans/       type: plan
Improvements/      type: improvement
References/        type: reference
Research/          type: research
Retrospectives/    type: retrospective
```

- Do not add a top-level folder without asking the owner.
- Subfolders are fine when a folder passes about twenty notes; each gets its own `+index.md`.

Decision records live in the repository, in the **Decisions folder** that "Shared skills" in the project's `CLAUDE.md` names, never in the vault. A note that rests on one cites its repository path.

### Folders other skills write

`Retrospectives/` is written by the `retrospective` skill, which sets the note's shape.

`Improvements/` is written by the `log-improvement` skill, which sets the note's shape, its extra frontmatter keys and its status values. The folder also holds `Improvements.base`.

A project can have skills of its own that write or tidy notes. Each sets the shape of what it writes.

Screenshots and videos made to review a change do not go in the vault.

## Frontmatter

Every note, index files included, starts with this block. Keys are in this order and all are present, even when empty.

```yaml
---
title: Passkey sign-in options
description: One sentence saying what the note holds and when to read it.
created: 2026-12-09
modified: 2026-12-09
type: research
status: draft
tags: []
aliases: []
source:
---
```

| Key           | Rule                                                                                  |
| ------------- | ------------------------------------------------------------------------------------- |
| `title`       | Matches the file name, without `.md`                                                  |
| `description` | One sentence, under 160 characters, plain text. The index copies it word for word     |
| `created`     | `YYYY-MM-DD`. Set once, never changed                                                 |
| `modified`    | `YYYY-MM-DD`. Set to today on every edit to the body or frontmatter                   |
| `type`        | `improvement`, `plan`, `reference`, `research`, `retrospective`, `note` or `index` |
| `status`      | `draft`, `current` or `superseded`. An `improvement` note has its own values          |
| `tags`        | Lowercase, hyphenated topics. Reuse a tag other notes have before adding one |
| `aliases`     | Other names the owner might search for                                                |
| `source`      | The URL, file or conversation the content came from. Empty when the note is original  |

- Get today's date from the system; do not assume it.
- A note with `type: improvement` adds keys after `source`; the `log-improvement` skill lists them.
- A note found without this block gets one the next time it is touched.

## Index files

Every folder, the root included, holds a `+index.md` listing what is directly inside it. The plus sign keeps it at the top of the folder.

```markdown
---
title: Research index
description: Index of the notes in Research.
created: 2026-12-09
modified: 2026-12-09
type: index
status: current
tags: []
aliases: []
source:
---

# Research

Investigations and spikes, with what was found.

## Notes

- [[Research/Passkey sign-in options|Passkey sign-in options]]: One sentence copied from the note's description.

## Folders

- [[Research/Auth/+index|Auth]]: One line on what the subfolder holds.
```

- Entries are sorted by title. Each is the note's `title` and `description`, unchanged.
- The root `+index.md` lists only the top-level folders, each linking to that folder's `+index.md`.
- The index is updated in the same turn as the change that made it stale: a create, move, rename or delete, or an edit to a `title` or `description`. A move touches two indexes.
- Link with the full path, as above, because every folder has a file named `+index`.

## Writing a note

Speed matters most here. Do not ask the owner where a note goes.

1. **Pick the folder** whose type plainly fits. If none does, or it takes thought, use `Inbox/` with `type: note`.
2. **Name the file** with a short plain title in sentence case, with no date and none of `\ / : * ? " < > | # ^ [ ]`. If the name is taken, read the existing note: add to it if it is the same subject, otherwise pick a more specific title.
3. **Write** the frontmatter, then the body. Put the conclusion in the first lines, then the detail under headings.
4. **Link on write.** The note links at least one related note with a wikilink, under a closing `## Related` heading. Search for related notes first. If there are none, link the folder's index.
5. **Index it.** Add the entry to the folder's `+index.md` and set that index's `modified`.
6. **Tell the owner** the path of the note in one line.

## Finding and reading

1. Read the root `+index.md`, then the `+index.md` of the likely folder. The descriptions usually settle which note to open.
2. If not, search the vault folder for the words.
3. Use the `## Related` section, and a search for the note's name, to reach neighboring notes.
4. Read only the notes the question needs.

## Filing the Inbox

When the owner asks to file or clean up the Inbox, for each note:

1. Propose a folder and type.
2. Once the owner agrees, move it with `move`.
3. Set `type`.
4. Update both indexes.

## Setting up a vault

On first use, or when a folder has no `+index.md`:

1. Create the folders listed under Structure that are missing.
2. Write a `+index.md` in each folder and at the root.
3. Add frontmatter to any note that lacks it.
4. Report what was created.

## Keep private details out

The project's `CLAUDE.md` says what a note may hold and what never leaves the vault. Where it says nothing, keep keys, tokens, passwords, hostnames and addresses out of notes, and never copy anything private from a note into a tracked file, a ticket or a pull request.
