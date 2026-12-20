---
name: plan-tickets
description: Turn an idea or a piece of a plan into small Linear tickets for the project being worked on, each one pull request, with why it matters and what done looks like. Use when the owner asks to plan, scope, break down or ticket something, or to check whether a ticket is ready to build. Creates tickets only after the owner approves them. Only for a project whose CLAUDE.md names plan-tickets as its planning skill under "Shared skills". Not for a project that names other planning skills; use those.
---

# Plan tickets

Turn one piece of work into tickets small enough to build, check and review in one sitting.

## The project's facts

"Shared skills" in the project's `CLAUDE.md` is a table of what differs between projects. The rows this skill reads are **Planning skill**, **Linear team**, **Decisions folder**, **Audience** and **Widths**. If the section or a row is missing, use what `CLAUDE.md` says elsewhere. If it says nothing, ask the owner; never borrow another project's value.

If **Planning skill** names something else, stop and use that instead.

## Steps

1. **Read first.** The plan note in the project's vault, if it has one (through `obsidian-vault`), the records in the **Decisions folder** that touch the area, and the open tickets of the **Linear team**, so nothing is planned twice.
2. **Ask what is not settled.** Offer a recommended answer.
3. **Cut the work.** One ticket is one pull request that leaves the project better on its own. Split anything that mixes a content change with a redesign, or needs more than one sitting to review.
4. **Draft each ticket** in the layout below.
5. **Show the owner the list**: title, why, and what blocks it. Change it until they approve it.
6. **Create the approved tickets** in the **Linear team** and no other, in the order they should be built, with blocking relations. Approved tickets go to Todo. Anything still open stays in Backlog.

## Ticket layout

```markdown
## Why

What is wrong or missing today. Who this is for, from the Audience row, and what they should get from it.

## Done when

- [ ] Something a person can see or a command can prove.

## Not doing

- The nearest thing that stays out.

## Sources

- The records, mocks and anything else the work rests on. Or `none`.
```

## Ready means

A ticket is ready to build when all of these hold. If one fails, say which, and leave the ticket in Backlog.

- **Why** names who it is for and what they get. "Cleanup" is a reason when it says what gets easier.
- Every line of **Done when** can be checked. "Looks better" and "works" cannot.
- A changed screen says what it shows at each of the project's **Widths**.
- It fits in one pull request.
- Nothing in it is undecided.

## Private details

Follow what the project's `CLAUDE.md` says to keep out of tickets. Where it says nothing, keep out keys, tokens, hostnames, local paths, and names and contact details of other people.
