---
name: create-screenshot-gallery
description: Use when the owner asks to create a screenshot gallery for a change, a branch, a pull request or a Linear issue. Drives the local app with Playwright through every flow and screen the issue changes, takes annotated screenshots of what changed, and saves them with a gallery note in the project's review folder. Where the project has a local review page, starts it, so the owner can write notes and send them to the session. Not for a video (use record-video-walkthrough) or for screenshots a test asserts on.
---

# Create screenshot gallery

Shows the owner, in pictures, what one issue's change did to the app. The output is a set of PNGs and one gallery note in the `screenshots/` folder of the issue's **Review folder**, every file name starting with the issue id.

It is evidence for review. It does not replace `ui-verify` or the end-to-end tests.

The gallery holds only shots that show this issue's change. Shoot and look at whatever else you need to be sure of the change; those shots are scratch and stay in the worktree.

## The project's facts

"Shared skills" in the project's `CLAUDE.md` is a table of what differs between projects. A name in **bold** below is a row of it. If the section or a row is missing, use what `CLAUDE.md` says elsewhere. If it says nothing, ask the owner; never borrow another project's value.

`<review>` below is the **Review folder** with the issue id filled in. The main checkout is `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`. Touch nothing there but `<review>`.

## Gotchas

- **A shot that does not show the change is not in the gallery.** A screen shot only to confirm it did not change, a second shot of a state the gallery already shows, a shot from before a fix, and a step walked only to reach the change (sign-in, say) are saved to the worktree's `tmp/screenshots/checks/`, never to `<review>`. Look at them, and name them in one line under `## Checked, not shown`.
- **The gallery script is scratch, and stays in the worktree.** Write it in the worktree's own `tmp/screenshots/` and never commit it. Only its output goes to `<review>/screenshots/`. Don't add it to the end-to-end tests, and don't change the tracked Playwright configuration for it.
- **Shoot this worktree's server, on invented data.** Start it with the **Seeded server** command and use the URL it prints. Never shoot real data, another worktree's server or production.
- **Sign in the way local development does.** If the app has a sign-in, use the one the end-to-end tests use. Never use a real account, and don't build a second sign-in path.
- **Make a missing state through the interface.** If the seed lacks a state the shot needs, create it in the script through the app, never by writing to its database.
- **Screenshot paths are relative to the working directory, not the config.** Pass an absolute path to `page.screenshot`.
- **Wait for hydration before you interact or shoot.** A click before React attaches does nothing. Wait for a hydrated marker first, and for fonts (`document.fonts.ready`) and any spinner to finish.
- **Annotations are removed before the next shot.** Inject them, take the screenshot, then remove them, so one shot's callouts never leak into the next.
- **Callout labels must never cover what they point at.** Don't float text beside a box: on a phone it lands on the next control. Put a numbered badge on the box's top-left corner and write the text in a legend bar along the bottom of the viewport, one numbered line per box. Mark the whole field rather than the input when a button shares its row.
- **To show something that is gone, box the gap.** For a removed element, outline the empty strip where it was, with 6 to 10 px of margin so the box doesn't clip the text beside it. For a pointer target, draw a small dot at the pointer position.
- **Callouts use magenta, `#D6008C`, not a theme color.** It must stand apart from the app's own colors. If the app uses magenta, pick another color it does not use, and say which.
- **Shots are found by name.** The gallery note links each PNG by its exact file name, and the review page reads the note. Don't rename a shot after writing the note.

## 1. Work out what changed

1. **Find the issue id.** Take it from the request, else from the branch name (`git branch --show-current`, which Linear names like `…/abc-12-…`). If neither gives one, ask. Use the upper-case form, `ABC-12`, as the prefix. For a project, use its id, such as `P-ABC-7`, and cover all of its issues in one gallery.
2. **Read the issue** with `get_issue` and `list_comments`: its user story, acceptance criteria, named Playwright spec and any mockup it points to.
3. **Read the diff** against the **Pull request base**: `git fetch`, then `git diff --stat origin/<base>...HEAD` and the route and component files it touches.
4. **List the shots.** One line each, in the order a person would meet them: the screen, the state, and what the callouts point at. Cover every acceptance criterion that shows on screen, and every state of each screen and control the issue added or changed: empty, filled, long content, waiting, error, hover, focus, pressed, disabled, an open menu. Every shot on the list shows something the issue added, changed or removed; say what in its line. Shoot each feature with a little data and with a lot, such as one entry and a full list, building the fuller state in the script through the app. Shoot a state at both widths only when the change shows at both. List apart the screens you will shoot only to check them: the ones the diff could have broken and should not have. Those are saved to the worktree and stay out of the gallery.

If the change shows nothing in a browser, say so and stop.

## 2. Write and run the script

1. Playwright must be installed in the project: its `--version` must answer. If Playwright is not installed, stop and tell the owner; adding a package is the owner's decision.
2. Start the **Seeded server** in this worktree. If the row says to stop another server first, do.
3. Write `tmp/screenshots/playwright.config.ts` as a standalone config, not one that extends the repository's: the repository's config starts a fresh test server through `webServer`, which wouldn't have the seeded data. It has no `webServer`, `testDir` set to its own folder, `outputDir: "results"`, `workers: 1`, and `use` with `baseURL` set to the dev server's URL and `deviceScaleFactor: 2`, so a shot stays sharp in the review page's large view. Playwright resolves relative paths against the config file's folder, so keep every path in it relative to `tmp/screenshots/` or absolute.
4. Write `tmp/screenshots/<issue id in lower case>.spec.ts`, for example `abc-12.spec.ts`. One test, one `test.step` per shot. Set the viewport per shot, from **Widths**.
5. Annotate with an overlay in the page (below). Remove it right after each screenshot.
6. Save each gallery shot straight into `<review>/screenshots/` with an absolute path, named `<issue id> <two-digit order> <Short title>.png`, for example `ABC-12 03 List after save.png`. End the title with `phone` or `laptop` when the same screen is shot at both widths. A shot taken at the phone width always ends in `phone`; the review page sizes it by that. Keep `# ^ [ ] | : / \` out of titles, so they work as file names and in Markdown links. Use `fullPage: true` only when the change is below the fold. Save each check shot to the worktree's `tmp/screenshots/checks/` instead, with no callouts.
7. Run it with the project's package manager, such as `pnpm exec playwright test --config tmp/screenshots/playwright.config.ts --reporter line`.
8. Open every PNG and look at it, check shots included. Delete from the issue folder any shot that turned out not to show the change. Retake any shot where a callout covers what it points at or another label, the page hadn't finished loading, the screen doesn't show the change, or anything private is in frame (a real email, name, hostname or address).

### The overlay

```ts
import type { Locator, Page } from "@playwright/test";

type Callout = { target: Locator; text: string };

async function annotate(page: Page, callouts: Callout[]): Promise<void> {
  const boxes = [];
  for (const callout of callouts) {
    const box = await callout.target.boundingBox();
    if (box === null) throw new Error(`Nothing to annotate for "${callout.text}"`);
    boxes.push({ ...box, text: callout.text });
  }
  await page.evaluate((boxes) => {
    const color = "#D6008C";
    const layer = document.createElement("div");
    layer.dataset.galleryAnnotation = "";
    layer.style.cssText = "position:absolute;inset:0 auto auto 0;z-index:2147483647;pointer-events:none;";
    const legend = document.createElement("ol");
    legend.style.cssText = `position:fixed;left:0;right:0;bottom:0;margin:0;padding:8px 12px;list-style:none;
      background:rgba(255,255,255,.96);border-top:2px solid ${color};font:500 13px/18px sans-serif;color:#20262B;`;
    boxes.forEach((box, index) => {
      const left = box.x + window.scrollX - 4;
      const top = box.y + window.scrollY - 4;
      const outline = document.createElement("div");
      outline.style.cssText = `position:absolute;left:${left}px;top:${top}px;width:${box.width + 8}px;
        height:${box.height + 8}px;border:2px solid ${color};border-radius:6px;`;
      const badge = document.createElement("div");
      badge.textContent = String(index + 1);
      badge.style.cssText = `position:absolute;left:${left - 9}px;top:${top - 9}px;min-width:18px;height:18px;
        border-radius:9px;background:${color};color:#fff;font:700 11px/18px sans-serif;text-align:center;`;
      const line = document.createElement("li");
      line.textContent = `${index + 1}. ${box.text}`;
      layer.append(outline, badge);
      legend.append(line);
    });
    layer.append(legend);
    document.body.append(layer);
  }, boxes);
}

async function clearAnnotations(page: Page): Promise<void> {
  await page.evaluate(() => {
    for (const node of document.querySelectorAll("[data-gallery-annotation]")) node.remove();
  });
}
```

- Annotate only what changed: one to three callouts a shot, each legend line one sentence. A shot of a whole new screen needs no callout.
- The legend covers the bottom of the viewport. If the change sits there, scroll it up first; if it can't scroll (a fixed bar, a sheet), move the legend to the top with `top:0;bottom:auto`.

## 3. Save the gallery locally

Everything stays in `<review>/screenshots/`, beside the PNGs the script saved there.

1. **Keep one gallery per issue.** If the folder holds PNGs from an earlier run that this run did not replace, delete them, so the note never shows a stale shot. Leave other issues' folders alone.
2. **Write or update `<review>/screenshots/<issue id> screenshot gallery.md`.** Start with a `#` heading and one or two sentences: what the issue changed, the commit, and that the data is invented. Link the issue and the branch or pull request. Show each shot with a relative Markdown image link, in angle brackets because the names have spaces, and write under it what the callouts show:

   ```markdown
   ## Save an entry

   ![List after save, phone](<ABC-12 03 List after save phone.png>)

   1. The Saved count after Save, one higher.
   ```

   One heading per flow, in the order of the shot list. Put phone and laptop shots of the same screen next to each other. End with `## Not shown`, for each acceptance criterion you could not show and why; `## Checked, not shown`, one line naming the screens you shot only to check and how they came out, left out if there were none; and, if the issue has a walkthrough, a relative link to `../recordings/<issue id> video walkthrough.md`.
3. **Check it.** Every file named in an image link exists in the folder, and every PNG in the folder is linked once.

## 4. Start the review page

Only where the project has a **Review page**. Without one, show the owner the gallery note, and go to step 5.

The page reads every gallery note in the review folders. Nothing is copied or built for it.

1. Start it as the row says, with `preview_start` where there is a preview tool. If its port is taken, the page is already running; use it.
2. Open it at this issue and check that every shot and its numbered lines are there. The page shows only what the note links, in the layout of section 3: shots, then their numbered list.
3. Show it in the Browser pane with `show_pane`, where the owner reviews, and leave it running. It stops when the session that started it ends.
4. Start the row's wait command as a background command. It prints each note sent and exits. Read the note, open the PNG it names in `<review>/marked/` (the owner's marks are blue, the gallery's callouts pink; the shot itself is never changed), reply on the note, act on it when it asks for a change, and start the wait again. Stop only when the owner says the review is over or the session ends. A note sent while nobody waits is kept for the next wait.

A click on a shot opens a larger view. There and beside each shot, the owner opens a separate screen to draw on it, writes notes, and sends the picture with both to this session.

## 5. Report

Tell the owner in a few lines: the review page's link and that you are waiting for notes, where there is one, the gallery note's absolute path, the shot count at each width, the commit, each acceptance criterion you could not show, and in one line the screens you checked and left out of the gallery. Keep `<review>/screenshots/`; the scratch script and `results/` in the worktree may be deleted. Leave other issues' review folders alone.
