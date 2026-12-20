---
name: record-video-walkthrough
description: Use when the owner asks to record a video walkthrough for a change, a branch, a pull request or a Linear issue. Runs the issue's Playwright end-to-end tests with video on and slowed to watching speed, cuts them to one MP4 of about a minute that shows what changed, and saves it with a walkthrough note in the project's review folder, prefixed with the issue id. Not for still screenshots (use create-screenshot-gallery).
---

# Record a video walkthrough

The walkthrough lets the owner watch the ticket's end-to-end tests drive the app: the real tests, slowed down and cut to one video of about a minute, with one note, in the `recordings/` folder of the issue's **Review folder**.

It shows each thing the owner can now do, once. The small states (errors, hover, focus) belong in `create-screenshot-gallery`. The clips show the tests as they are; nothing is staged for the camera.

## The project's facts

"Shared skills" in the project's `CLAUDE.md` is a table of what differs between projects. A name in **bold** below is a row of it. If the section or a row is missing, use what `CLAUDE.md` says elsewhere. If it says nothing, ask the owner; never borrow another project's value.

`<review>` below is the **Review folder** with the issue id filled in. The main checkout is `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`. Touch nothing there but `<review>`.

## Gotchas

- **The recording config is scratch, and stays in the worktree.** Write it in the worktree's own `tmp/recordings/` and never commit it: it runs the worktree's tests and server. Only the finished video and note go to `<review>/recordings/`. Don't change the tracked Playwright configuration or the tests.
- **Extend the repository's config here, unlike the gallery.** The gallery shoots a running dev server with seeded data; a walkthrough records the tests as they are, so it needs their own `webServer` and fixtures.
- **Use this worktree's own server.** Never point a run at another worktree's server, or at production.
- **Paths are relative to the config file's folder.** `testDir` and `outputDir` in the base config now resolve from `tmp/recordings/`; set them again, absolute.
- **Show the feature with a little data and with a lot.** If no listed test fills it, write a scratch test in `tmp/recordings/` that builds a fuller state through the app, as the tests' helpers do, and record that too.
- **A failing test makes a misleading video.** Run all of the listed tests the normal way first, and say how each came out.
- **Playwright writes WebM, which VS Code and QuickTime do not play.** Convert every video to MP4 (H.264) before saving it; never save a `.webm` in the issue folder.
- **About one minute, 90 seconds at most.** The owner wants to see what changed without sitting through the steps that lead to it. Cut sign-in, set-up and waiting. If it runs over, cut clips shorter before dropping one.
- **A video that does not show the change is not saved.** Run every listed test; record only the ones that walk something the issue added, changed or removed. A test that merely passes through a changed screen is run and listed, not recorded.

## 1. Find the ticket and its tests

1. Take the issue id from the request, else from the branch name (`git branch --show-current`, which Linear names like `…/abc-12-…`). If neither gives one, ask. Use the upper-case form, `ABC-12`, as the prefix. For a project, use its id, such as `P-ABC-7`, and cover all of its issues in one video.
2. Read the issue with `get_issue` and `list_comments`, and list the end-to-end tests that cover it:
   - spec files the branch added or changed: `git fetch`, then `git diff --name-only origin/<base>...HEAD`, where `<base>` is the **Pull request base**;
   - existing tests that walk a flow or screen the change touched.
3. Set the list against the issue's acceptance items and the major flows the change touched. Note each one that no test walks.
4. Choose what to record. All of the listed tests still run in step 2; only some are recorded.
   - Record one test per flow the owner can see on screen and the issue changed: the test that walks most of that flow. Each becomes one clip.
   - Do not record a test whose point is a request, a response or a header rather than what the screen shows (for example, a refused request or a token kept out of the page). The note lists these under "Checked without video".
   - Do not record two tests that walk the same screens with a different detail; record the fuller one and list the other.
   - Do not record an existing test that only passes through a screen the change touched, or that was listed to confirm an unchanged flow still works. It runs, and the note lists it under "Checked without video".

If the ticket has no end-to-end tests, stop and tell the owner. Do not write a script that only looks like a test to have something to record.

## 2. Check that recording can run

- Playwright must be installed in the project: its `--version` must answer. If Playwright is not installed, stop and tell the owner; adding a package is the owner's decision.
- `ffmpeg -hide_banner -encoders | grep libx264` must list the `libx264` encoder. If it is missing, stop and tell the owner; do not install it.
- The tests run against the local app and the test fixtures, as they always do. Never record against production.
- Run every listed test once with the **End-to-end tests** command first, recorded or not. If one fails, tell the owner before recording; a walkthrough of a failing test is only useful if the owner asks for it.

## 3. Record

Do not change the tracked Playwright configuration or the tests. Record through a scratch configuration in `tmp/recordings/` that extends the project's and turns on video.

Read the project's Playwright configuration first (the **End-to-end tests** row says where it is), and `pnpm exec playwright test --help` for the installed version. This is the shape; adjust it to what is there:

```ts
import { defineConfig } from "@playwright/test";

import baseConfig from "../../playwright.config.ts";

export default defineConfig({
  ...baseConfig,
  outputDir: "./results",
  retries: 0,
  workers: 1,
  use: {
    ...baseConfig.use,
    video: { mode: "on", size: { width: 1280, height: 800 } },
    viewport: { width: 1280, height: 800 },
    launchOptions: { slowMo: 500 },
  },
});
```

- Relative paths in the base configuration, `testDir` among them, now resolve from the scratch file's folder. Set them again as needed.
- If the base configuration defines projects with their own `use`, those win over the top-level `use`. Override the project you record, and record one browser only.
- `slowMo` near 500ms makes each step visible. Raise the test timeout to match, in the scratch configuration only.
- Record at the widest size in **Widths** by default, and use it in place of 1280 by 800 here. Add at most one phone clip, at the phone size, of the flow whose phone layout the change touched most; none if the change did not touch a phone layout.
- No retries and one worker: one clean recording per test, in a known order.

Run only the chosen tests, with the project's package manager: `pnpm exec playwright test --config tmp/recordings/playwright.config.ts --reporter line <spec files> --grep "<title>|<title>"`, with each title escaped for a regular expression. Each test leaves one `.webm` in its own folder under the output directory.

Cut each one to the seconds that show the change, all at one size, then join the clips in the order a person would meet them (step 5 has the name):

```sh
ffmpeg -hide_banner -loglevel error -y -ss <start> -t <seconds> -i <recording>.webm \
  -vf "scale=1280:800:force_original_aspect_ratio=decrease,pad=1280:800:(ow-iw)/2:(oh-ih)/2:color=0xFFFFFF,fps=30,setsar=1" \
  -c:v libx264 -pix_fmt yuv420p -crf 23 -preset medium -an tmp/recordings/clips/01.mp4
# clips.txt has one line for each clip, in order: file '01.mp4'
ffmpeg -hide_banner -loglevel error -y -f concat -i tmp/recordings/clips/clips.txt -c copy -movflags +faststart \
  "<review>/recordings/ABC-12 video walkthrough.mp4"
```

To find where to cut, pull frames from the recording and look at them.

**A voice-over only when the owner asks for one.** Otherwise the video is silent. Write one or two short, plain sentences for each clip, true of what is on screen, and make the sound before cutting, so that each clip lasts as long as its words. Use the Mac's `say` with the voice Samantha.

Then make the clip as above and give it its sound, padded with silence to the clip's length, before joining:

```sh
say -v Samantha -r 175 -o tmp/recordings/clips/01.aiff "<words>"
ffmpeg -hide_banner -loglevel error -y -i tmp/recordings/clips/01.mp4 -i tmp/recordings/clips/01.aiff \
  -map 0:v -map 1:a -c:v copy -af "aresample=48000,apad" -c:a aac -ac 2 -shortest tmp/recordings/clips/01-voice.mp4
```

`yuv420p` and `+faststart` are what let VS Code, QuickTime and a browser play it; keep them.

## 4. Check the recordings

A video cannot be read the way an image can, so check what can be checked:

- every chosen test has its clip in the video;
- a frame from the middle of each clip shows what the note says it shows;
- `ffprobe -v error -show_entries stream=codec_name,pix_fmt:format=duration <file>.mp4` reports `h264`, `yuv420p` and a duration of 90 seconds or less;
- the run's result for each test: passed or failed;
- fixtures, not real data, are on screen.

Say in the report that frames were checked and the video itself was not watched.

## 5. Save it locally

Everything goes in `<review>/recordings/`, and every file name starts with the ticket:

| File  | Name                                                                       |
| ----- | -------------------------------------------------------------------------- |
| Note  | `<review>/recordings/ABC-12 video walkthrough.md`         |
| Video | `<review>/recordings/ABC-12 video walkthrough.mp4`        |

- Only the finished video goes in the issue folder; the WebM files and the clips stay in the worktree.
- If the ticket already has a walkthrough, replace it: delete the old videos in the issue folder, `.webm` ones included, then update the same note.

The note's body:

```markdown
# ABC-12 video walkthrough

One or two sentences: what the ticket changed, the commit recorded, the branch or pull request, and that the recorded tests ran slowed by 500ms a step.

[ABC-12 video walkthrough.mp4](<ABC-12 video walkthrough.mp4>), 0:58

## 0:00 Sign in with a passkey

What to watch for: the one or two moments that show the change.

Test: the test's full title, and its spec file. Result: passed.

## Checked without video

Each test that ran but was not recorded: its full title, spec file and result, one line each.

## Not covered

Each acceptance item or flow that no test walks.

## Related

- [ABC-12 screenshot gallery](<../screenshots/ABC-12 screenshot gallery.md>)
```

- One heading per clip, starting with its time in the video. State each result as it was; never present a failed run as passing.
- Link the ticket's screenshot gallery under Related if there is one; otherwise leave Related out.
- Check that every file named in a link exists in the folder.

## 6. Report

Tell the owner in a few lines: the note's absolute path, which tests were recorded and which ran without video, how each came out, the video's length, the commit, what no test covers, and that the video was not watched. Keep `<review>/recordings/`; the scratch configuration and its output directory in the worktree may be deleted. Leave other issues' review folders alone.
