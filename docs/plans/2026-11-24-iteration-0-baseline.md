# Iteration 0: baseline, regression loop and boundary guard: implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the benevol video pipeline a safety net (durable baseline with inventory, a regression loop that re-assembles reference videos, a proof that narration records keep their verdict, a guard on the future core) before any code moves.

**Architecture:** Everything lands in the benevol repository as one pull request and changes no existing tool. Pure logic goes to `videos/lib/*.ts` with Vitest tests; two small command-line tools drive it. The regression runner executes the untouched `assemble.ts` and `validate.ts` from a scratch directory whose `origin/main` is pinned to the commit the capture was made on, so the provenance guard stays as it is.

**Tech Stack:** Node 26, TypeScript run with tsx, Vitest 5, ffmpeg and ffprobe 8.1 (filters `ssim`, `blackdetect`, `freezedetect`), git.

**Spec:** `docs/specs/2026-11-24-tutocast-extraction-design.md` in this repository (sections 5.1, 6, 7 step 0, 8). Executors read it first.

## Execution

Task by task, with a separation between who implements and who verifies: each task is reviewed against this plan and the spec before the next one starts. Tasks 2 and 4 get the closest review, because they decide what the tests are able to detect; their "prove it bites" steps are re-run by the reviewer, not taken from the implementer's report.

## Global Constraints

- Repository: `pvollenweider/benevoles`. Work in a worktree created from `origin/main` under `.claude/worktrees/`, never in the owner's checkout. Branch `chore/tutocast-baseline`. One pull request.
- No behaviour change in any existing file under `videos/tools/` or `videos/lib/`. This plan adds files and edits only `package.json` (scripts), `videos/README.md` and `CHANGELOG.md`.
- Nothing from the baseline folder is committed (no capture, audio, video, frame).
- Every new `videos/lib` module has Vitest tests (coverage thresholds include `videos/lib/**`).
- New files start with the two SPDX lines used across `videos/` (`SPDX-FileCopyrightText: 2026 Philippe Vollenweider`, `SPDX-License-Identifier: AGPL-3.0-only`).
- `CHANGELOG.md`: one entry under `[Unreleased]`, in the style of its neighbours.
- Commits and pull request in English, authored by the repository owner, no mention of an assistant. Pull request description contains `doc-img: unchanged`.
- Never stop a process or free a port this work did not start.
- Runtime: Node 26 (`$HOME/.nvm/versions/node/v26.9.0/bin` first in `PATH`).
- Baseline folder on the owner's machine: `$TUTOCAST_BASELINE` (a local folder outside Git). Its source material is `batch43-output/` inside it: four complete sets (`email-delivery-failures`, `event-questions`, `event-reports`, `organizer-monitor-followup`).

## Facts measured on `origin/main` at `7efa98b6` (2026-11-24)

- `assemble.ts` and `validate.ts` resolve everything from `process.cwd()/videos`; `assemble.ts` and `focus-mailpit.ts` require `git rev-parse origin/main` to equal `timeline.product.commit`.
- `assemble.ts` runs `focusEmailSettings` for `EMAIL_DELIVERY_FAILURES` and `focusMailpit` for `EVENT_QUESTIONS`; both rewrite `timeline.json` in place and add `mailpitFocusFrames`. The baseline timelines are the versions before that step.
- The four baseline manifests are identical to `origin/main`. Product commits: `7e0069bb`, `89a884c8` (two videos), `e8ed666a`; all present in the local clone.
- Narration records of the 71 videos against their current manifests: 24 pass `assertNarrationGeneration`, 38 are outdated, 9 have no `audio-metadata.json`. Stability therefore means "same verdict per video", not "all pass".
- Slim input set of the four videos (capture, `audio/`, timeline, two JSON records): about 240 MB.

## File structure

| File | Responsibility |
|---|---|
| `videos/core/README.md` | States the boundary rule; the core is otherwise empty. |
| `videos/core/dependencies.json` | Array of package names the core may import. Starts as `[]`. |
| `videos/lib/core-boundary.ts` | Pure check of imports and forbidden tokens. |
| `videos/lib/__tests__/frozen/*.frozen.ts` | Frozen copies of two modules, used as test oracle. |
| `videos/lib/baseline-inventory.ts` | Inventory type, list of input files per video, verification. |
| `videos/lib/picture-checks.ts` | Parsers for ffmpeg picture filters, frame sampling times. |
| `videos/lib/regression-compare.ts` | Facts of a run, tolerances, comparison by class. |
| `videos/tools/baseline.ts` | Commands `add` and `verify` on a baseline folder. |
| `videos/tools/regress-baseline.ts` | Runs the regression loop, accepts a golden run. |

Baseline folder layout, written by `baseline.ts`:

```
$TUTOCAST_BASELINE/
  inventory.json
  README.md                      restore procedure
  music/<track file>
  videos/catalog.json
  videos/manifests/<slug>.json
  videos/output/<slug>/{timeline.json,audio-metadata.json,narration-audit.json,<timeline.video>,audio/*}
  golden/<slug>/{facts.json,<slug>.vtt,<slug>.txt,frames/<atMs>.png}
```

## Review Focus

1. Baseline folder missing or moved: both tools exit with one message naming the path they looked at and pointing to `README.md` of the baseline. (Task 3)
2. A baseline file changed on disk (bit rot, manual edit): the regression loop refuses to assemble and lists the file. (Tasks 3 and 5)
3. Product commit of a baseline video absent from the local clone: the runner says which commit to fetch instead of surfacing a raw git error. (Task 5)
4. Tools differ from the ones that produced the golden run (ffmpeg, Node): reported first, as informative, so a tolerance failure is read in that light. (Tasks 4 and 5)
5. Boundary escapes that a naive import scan misses: dynamic `import()`, `require()`, `export … from`, the `@/` alias, a parent path that leaves and re-enters the core, a forbidden token inside a comment or string. (Task 1)

---

### Task 1: Core boundary guard

**Files:**
- Create: `videos/core/README.md`, `videos/core/dependencies.json`, `videos/lib/core-boundary.ts`
- Test: `videos/lib/__tests__/core-boundary.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export type BoundaryFile = { path: string; source: string } // path relative to the repository root, POSIX separators
  export type BoundaryViolation = { path: string; line: number; kind: "import" | "token"; detail: string }
  export type BoundaryOptions = { coreRoot: string; allowedPackages: string[]; forbiddenTokens: RegExp[] }
  export function boundaryViolations(files: BoundaryFile[], options: BoundaryOptions): BoundaryViolation[]
  export function forbiddenTokens(catalogIds: string[]): RegExp[]
  ```

`forbiddenTokens` returns, case-insensitive: `benevol`, `mailpit`, `medias\.`, `fr-CH`, `Europe/Zurich`, the port numbers `43100` to `43114`, `45433`, `41026`, `48026`, and each catalog id as a whole word. An import is allowed when it is `node:*`, a relative path that resolves inside `coreRoot`, or a package listed in `allowedPackages` (the package name is the first segment, or the first two for a scoped name).

- [ ] **Step 1: Write the failing tests** in `core-boundary.test.ts`, one `it` per line, each on a one-file fixture with `coreRoot: "videos/core"`:

  | Source | Expected |
  |---|---|
  | `import x from "./a"` in `videos/core/b.ts` | no violation |
  | `import fs from "node:fs"` | no violation |
  | `import x from "../lib/manifest"` | one `import`, detail contains `../lib/manifest`, line 1 |
  | `import x from "../core/../lib/manifest"` | one `import` |
  | `import x from "@/lib/video-catalog"` | one `import` |
  | `const m = await import("../tools/focus-mailpit")` | one `import` |
  | `const m = require("../lib/captions")` | one `import` |
  | `export { a } from "../lib/captions"` | one `import` |
  | `import "../lib/captions"` (side effect only) | one `import` |
  | `import "./setup"` in `videos/core/b.ts` | no violation |
  | `import type { A } from "../lib/manifest"` | one `import` |
  | `type T = import("../lib/manifest").VideoManifest` | one `import` |
  | `import fs = require("../lib/captions")` | one `import` |
  | `const m = await import(name)` | one `import`, detail `computed specifier` |
  | `const m = require(base + "/x")` | one `import`, detail `computed specifier` |
  | ``const m = await import(`./a`)`` in `videos/core/b.ts` (template without substitution) | no violation |
  | ``const m = await import(`./${name}`)`` | one `import`, detail `computed specifier` |
  | `import { chromium } from "playwright"` with `allowedPackages: []` | one `import` |
  | same with `allowedPackages: ["playwright"]` | no violation |
  | `import x from "@scope/pkg/sub"` with `allowedPackages: ["@scope/pkg"]` | no violation |
  | line 3 is `// served on port 43100` | one `token`, line 3 |
  | `const id = "GLOBAL_SEARCH"` with `forbiddenTokens(["GLOBAL_SEARCH"])` | one `token` |
  | `const s = "GLOBAL_SEARCHER"` with the same tokens | no violation |

  Plus one test on the real tree: read every `*.ts` under `videos/core/` and `videos/core/dependencies.json`, load the ids of `videos/catalog.json`, expect `boundaryViolations(...)` to equal `[]`.

- [ ] **Step 2: Run** `npx vitest run videos/lib/__tests__/core-boundary.test.ts`. Expected: FAIL, module not found.
- [ ] **Step 3: Implement** `core-boundary.ts` with the TypeScript parser (`ts.createSourceFile` from the `typescript` package already installed), not with regular expressions. Walk the tree and collect the specifier of: import declarations (including side-effect and type-only ones), export declarations with a module specifier, `import x = require(…)`, import type nodes, and calls to `import(…)` and `require(…)`. A specifier that is not a string literal or a template without substitution is a violation with detail `computed specifier`: a path the guard cannot read is refused. Relative specifiers are resolved with `path.posix.normalize` against the importing file's directory. Lines come from the node position. Tokens are still searched in the raw text, comments and strings included.
- [ ] **Step 4: Write** `videos/core/README.md` (the rule of spec section 5.1, three sentences) and `videos/core/dependencies.json` (`[]`).
- [ ] **Step 5: Run the test file.** Expected: PASS.
- [ ] **Step 6: Commit** `test(videos): boundary guard for the future video core`.

### Task 2: Narration records keep their verdict

**Files:**
- Create: `videos/lib/__tests__/frozen/narration-generation.frozen.ts`, `videos/lib/__tests__/frozen/sentence-timing.frozen.ts`
- Test: `videos/lib/__tests__/narration-records-stability.test.ts`

**Interfaces:**
- Consumes: `loadCatalog`, `loadManifest`, `videoDir` from `videos/lib/manifest`; `assertNarrationGeneration` from `videos/lib/narration-generation` (live) and from the frozen copy.

- [ ] **Step 1: Create the frozen copies** from `git show 7efa98b6:videos/lib/narration-generation.ts` and `…/sentence-timing.ts`. Only two edits: the import of `./sentence-timing` becomes `./sentence-timing.frozen`, and a first comment line `// Frozen oracle (7efa98b6). Never edit. Removed when the core has left this repository.`
- [ ] **Step 2: Write the test.** For every catalog entry:
  - `verdict(fn)` is `{ ok: true, key: fn(manifest, audio) }` or `{ ok: false, failedCheck: <message of the thrown assertion> }`. The message identifies which check failed; a video that fails before and after for different reasons is a regression hidden behind an already negative verdict.
  - When `videos/output/<slug>/audio-metadata.json` exists: `expect(verdict(live)).toEqual(verdict(frozen))`, after passing the frozen `failedCheck` through `REWORDED`, a map declared in the test from a frozen message to its live wording. It starts empty. Rewording a check during the extraction means adding an entry there, in the same commit, with a comment saying why; the frozen copy is never edited.
  - For every entry, with or without metadata on disk, and whatever `continuousNarration` says: build `candidate = sha256(JSON.stringify({ transcript: segments.map(s => s.transcript).join("\n\n"), style: manifest.voiceStyle, model: "gemini-3.8-flash-tts", voice: manifest.voice, promptVersion: 3 }))` and a synthetic record `{ model: "gemini-3.8-flash-tts", voice: manifest.voice, segments: <every segment id> → { generationSha256: candidate } }`. Give that same record to both: `expect(verdict(live, synthetic)).toEqual(verdict(frozen, synthetic))`. The key each side returns is its own computation, so this compares the two cache keys independently of the test's formula; the formula only builds a record the frozen code accepts. For a manifest with `continuousNarration === true`, additionally expect the frozen verdict to be `ok` (otherwise the candidate formula is wrong and the comparison would only compare two refusals).
  - Videos without `audio-metadata.json` (nine today): the on-disk comparison is skipped for them and they are counted; the synthetic comparison above is their coverage. The test asserts that the synthetic comparison ran once per catalog entry and prints the three counts (on-disk compared, skipped for missing metadata, synthetic).
  - After the loop: expect at least one entry with `ok: true` and at least one with `ok: false`, so the comparison is not vacuous.
  - Frozen means frozen: the test holds the SHA-256 of both frozen files as constants and fails when a file differs, with the message `Frozen oracle changed; it stays as taken from 7efa98b6 until the core has left this repository`.
- [ ] **Step 3: Run** `npx vitest run videos/lib/__tests__/narration-records-stability.test.ts`. Expected: PASS (the live module is unchanged). Then prove the test bites, three times, reverting after each: (a) change `promptVersion: 3` to `4` in the live module, expect FAIL on the synthetic comparison for every continuous manifest, including the nine without metadata; (b) reword the "generation proof missing, mixed, or outdated" message in the live module, expect FAIL on `failedCheck` for the outdated videos; (c) add a blank line to a frozen file, expect FAIL on the frozen checksum.
- [ ] **Step 4: Commit** `test(videos): narration records keep their verdict and cache key`.

### Task 3: Baseline inventory

**Files:**
- Create: `videos/lib/baseline-inventory.ts`, `videos/tools/baseline.ts`
- Modify: `package.json` (script `"video:baseline": "node --import tsx videos/tools/baseline.ts"`)
- Test: `videos/lib/__tests__/baseline-inventory.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export type FileFact = { sha256: string; bytes: number }
  export type BaselineInventory = {
    version: 1
    createdAt: string
    engineCommit: string                       // commit of the checkout that ran the tool
    tools: { node: string; ffmpeg: string; ffprobe: string; platform: string }
    music: string                              // path relative to the baseline folder
    backup?: string                            // where the second copy lives, set by `set-backup`
    videos: Record<string, { id: string; productCommit: string; golden?: { acceptedAt: string; note: string } }>
    files: Record<string, FileFact>            // every file of the baseline except inventory.json, relative POSIX paths
  }
  export function videoInputFiles(slug: string, timeline: { video: string }, audioFileNames: string[]): string[]
  export function inventoryIssues(inventory: BaselineInventory, onDisk: Record<string, FileFact>): string[]
  export async function readBaseline(dir: string): Promise<BaselineInventory> // throws the Review Focus 1 message when dir or inventory.json is missing
  export async function hashTree(dir: string): Promise<Record<string, FileFact>>
  export function baselineReadme(inventory: BaselineInventory): string // the whole README.md, a pure function of the inventory
  export async function writeInventory(dir: string, inventory: Omit<BaselineInventory, "files">): Promise<BaselineInventory>
  ```
- Command line: `baseline.ts add --dir <baseline> --from <output dir> --slugs a,b --music <file> [--replace]`, `baseline.ts set-backup --dir <baseline> --location <path>` and `baseline.ts verify --dir <baseline>`.

`writeInventory` is the only way the inventory is written: it writes `README.md` from `baselineReadme`, then computes `files` with `hashTree`, then writes `inventory.json`, then checks that `inventoryIssues` is empty. Every command that changes the folder (adding a video, accepting a golden run, setting the backup location) ends with it, so the checksums always describe what is on disk.

`hashTree` walks only `README.md`, `music/`, `videos/` and `golden/` of the given folder, so source material kept beside them (`batch43-output/`) is never reported as unlisted. `videoInputFiles` returns paths relative to the baseline folder: `videos/manifests/<slug>.json`, `videos/output/<slug>/timeline.json`, `…/audio-metadata.json`, `…/narration-audit.json`, `…/<timeline.video>`, and `…/audio/<name>` for each audio file name. `inventoryIssues` returns one line per problem, prefixed `missing:`, `changed:` or `unlisted:`.

- [ ] **Step 1: Write the failing tests:**
  - `videoInputFiles("a", { video: "capture.webm" }, ["x.wav"])` equals the six expected paths.
  - `inventoryIssues` on identical maps returns `[]`.
  - A file with another `sha256` gives `["changed: <path>"]`; an absent file gives `["missing: <path>"]`; an extra file on disk gives `["unlisted: <path>"]`; `inventory.json` itself on disk is never reported.
  - `readBaseline` on a directory that does not exist rejects with a message containing the directory path and `README.md`.
  - `hashTree` on a temporary directory with two files returns both with correct size and SHA-256.
  - `writeInventory` on a temporary baseline, then adding a file under `golden/` and calling it again: `inventoryIssues` is empty both times and the new file is listed the second time.
  - `baselineReadme` contains the backup location when `backup` is set, the `verify` command, and one line per video.
- [ ] **Step 2: Run the test file.** Expected: FAIL, module not found.
- [ ] **Step 3: Implement** `baseline-inventory.ts`.
- [ ] **Step 4: Run the test file.** Expected: PASS.
- [ ] **Step 5: Implement** `baseline.ts`.
  - `add`: for each slug, read `<from>/<slug>/timeline.json` (must have `capturePurpose: "narration-timed"` and `product.commit`) and the `audio/` directory; copy the files of `videoInputFiles`, `videos/catalog.json` and the manifest from the current checkout, and the music file to `music/`; refuse a slug that already has a `golden` entry unless `--replace` (which removes that golden); finish with `writeInventory`; the README says what the folder is, how to restore it from the second copy and how to verify it; the inventory carries tool versions (`node --version`, first line of `ffmpeg -version` and `ffprobe -version`, `process.platform` and `process.arch`).
  - `set-backup`: set `backup`, finish with `writeInventory`.
  - `verify`: `inventoryIssues(await readBaseline(dir), await hashTree(dir))`; print issues and exit 1, or print the count of verified files.
- [ ] **Step 6: Try it** on a scratch folder: `npm run video:baseline -- add --dir /tmp/tutocast-baseline-try --from "$TUTOCAST_BASELINE/batch43-output" --slugs event-reports --music "$VIDEO_MUSIC_PATH"`, then `verify`. Expected: `verify` exits 0; after appending one byte to the copied `timeline.json`, `verify` exits 1 with `changed: videos/output/event-reports/timeline.json`.
- [ ] **Step 7: Commit** `feat(videos): baseline inventory with checksums and tool versions`.

### Task 4: Picture checks and comparison by class

**Files:**
- Create: `videos/lib/picture-checks.ts`, `videos/lib/regression-compare.ts`
- Test: `videos/lib/__tests__/picture-checks.test.ts`, `videos/lib/__tests__/regression-compare.test.ts`

**Interfaces:**
- Produces:
  ```ts
  // picture-checks.ts
  export type Interval = { startMs: number; endMs: number }
  export function parseBlackdetect(stderr: string): Interval[]   // lines "black_start:1.2 black_end:2 …"
  export function parseFreezedetect(stderr: string, durationMs: number): Interval[]  // pairs "freeze_start: 3.5" / "freeze_end: 9.1"; a start without end is closed at durationMs
  export function parseSsimAll(stderr: string): number           // "… All:0.998877 (…)"
  export function frameSampleTimes(timeline: { cues: Interval[]; portraitFrames?: Interval[]; detailFrames?: Interval[]; mailpitFocusFrames?: Interval[] }): number[]
  export function newStretches(golden: Interval[], actual: Interval[], toleranceMs: number): Interval[]

  // regression-compare.ts
  export const TOLERANCES = { durationFrames: 1, loudnessLu: 0.5, segmentGainDb: 0.1, ssimMin: 0.98, stretchMs: 200 } as const
  export type RunFacts = {
    tools: { node: string; ffmpeg: string }
    vtt: string; txt: string
    validationIssues: string[]
    mix: { effectsPreset: string; music: string; clicks: number; keys: number; effectsSha256: string }
    framing: { portraitFrames: Interval[]; detailFrames: Interval[]; mailpitFocusFrames: Interval[]; mailpitBodyOnly: boolean }
    size: { width: number; height: number }
    frameRate: number                            // frames per second of the result, from ffprobe
    durationMs: number
    loudness: { smallestGapLu: number; largestGapLu: number; segmentGainsDb: Record<string, number> }
    black: Interval[]; frozen: Interval[]
    frames: { atMs: number; ssim: number }[]     // ssim against the golden frame; 1 in the golden facts
    videoSha256: string; videoBytes: number
  }
  export type Finding = { class: "strict" | "tolerance" | "informative"; field: string; golden: unknown; actual: unknown }
  export function compareRuns(golden: RunFacts, actual: RunFacts): Finding[]
  export const failing = (findings: Finding[]) => findings.filter(f => f.class !== "informative")
  ```

Classes: strict = `vtt`, `txt`, `validationIssues` (must be empty), every field of `mix`, `framing`, `size`, `frameRate`, the list of `frames[].atMs`. Tolerance = `durationMs` (allowed gap: `durationFrames` frames, that is `1000 / golden.frameRate` milliseconds, so "one frame" holds at any frame rate), the three `loudness` values, each `frames[].ssim` against `ssimMin`, black and frozen stretches present in the run and absent from the golden (`newStretches` with `stretchMs`). Informative = `tools`, `videoSha256`, `videoBytes`. A value inside its tolerance gives no finding. The frozen check compares to the golden instead of forbidding still pictures: a pause where the narration continues on a still screen is in the golden already. `frameSampleTimes` returns the middle of every cue and of every framing interval, rounded to the millisecond, sorted, without duplicates.

- [ ] **Step 1: Write the failing tests.**
  - Parsers: one sample of real ffmpeg 8.1 output each (run the filter once on any baseline capture and paste three lines into the test), plus empty input gives `[]`; `parseSsimAll` on a line without `All:` throws.
  - `frameSampleTimes({ cues: [{0,1000},{1000,3000}], mailpitFocusFrames: [{1200,1800}] })` equals `[500, 1500, 2000]`.
  - `newStretches([{0,1000}], [{100,1100}], 200)` equals `[]`; with `[{5000,9000}]` as actual it returns that interval.
  - `compareRuns(f, f)` equals `[]` for a complete fixture `f`.
  - One test per class: changed `vtt` gives one strict finding on `vtt`; at 25 frames per second `durationMs` +40 gives none and +41 gives one tolerance finding, at 50 frames per second +21 gives one; a start without end in `parseFreezedetect(…, 9000)` ends at 9000; a frame at `ssim: 0.97` gives one tolerance finding; other `videoSha256` and other `tools.ffmpeg` give two informative findings and `failing(...)` is empty; non-empty `validationIssues` in the run is strict.
- [ ] **Step 2: Run both test files.** Expected: FAIL, modules not found.
- [ ] **Step 3: Implement** both modules.
- [ ] **Step 4: Run both test files.** Expected: PASS.
- [ ] **Step 5: Commit** `feat(videos): picture checks and class-based comparison for the regression loop`.

### Task 5: Regression runner

**Files:**
- Create: `videos/tools/regress-baseline.ts`
- Modify: `package.json` (script `"video:regress": "node --import tsx videos/tools/regress-baseline.ts"`), `videos/README.md` (section on baseline and regression loop), `CHANGELOG.md`

**Interfaces:**
- Consumes: `readBaseline`, `hashTree`, `inventoryIssues`, `writeInventory`, `videoInputFiles` (Task 3); `frameSampleTimes`, the parsers, `compareRuns`, `failing`, `RunFacts` (Task 4).
- Command line: `regress-baseline.ts --dir <baseline> [--slug <slug>] [--accept --note "<why>"] [--keep]`. Exit 0 when every video has no failing finding.

Run of one video, in this order:
1. Verify the inventory; any issue stops the whole command (Review Focus 2).
2. Create a work directory with `mkdtemp` under the system temporary directory, prefix `tutocast-regress-`. Copy `videos/catalog.json`, the manifest and the input files into the same relative paths.
3. In the work directory: `git init -q`, `git fetch -q <repository root> <productCommit>`, `git update-ref refs/remotes/origin/main <productCommit>`. When the fetch fails, exit with `Commit <sha> of <slug> is not in this clone; run: git fetch origin <sha>` (Review Focus 3).
4. Run, with the work directory as current directory and `VIDEO_MUSIC_PATH` set to the baseline music: `node --import <repository root>/node_modules/tsx/dist/loader.mjs <repository root>/videos/tools/assemble.ts <ID>`, then the same for `validate.ts`. A non-zero exit of `assemble.ts` is fatal. `validate.ts` exits non-zero when it finds issues, which is a result, not a crash: the runner deletes any `validation.json` before the run, and after it requires a file that exists, parses, carries the id of this video and a non-empty `issues` list when the exit was non-zero (an empty one when it was zero). Anything else (no file, unreadable file, non-zero exit with no issue listed) fails the command, with or without `--accept`.
5. Collect `RunFacts`: files written by the two tools (`<slug>.vtt`, `<slug>.txt`, `audio-mix.json`, `audio-levels.json` for `summary` and `narration.segmentGainsDb`, `validation.json`, the rewritten `timeline.json` for `framing`), `ffprobe` for size and duration, `blackdetect=d=0.5:pix_th=0.10` and `freezedetect=n=-60dB:d=2` on the result, one PNG per `frameSampleTimes` entry extracted with ffmpeg.
6. With `--accept`: refuse, and write nothing, when `validationIssues` is not empty: a golden run is a valid run. Otherwise copy the VTT, the transcript and the frames to `golden/<slug>/`, write `facts.json` (with `ssim: 1`), set `videos[slug].golden = { acceptedAt, note }` and finish with `writeInventory`, which recomputes the checksums of the new golden files. `--note` is mandatory.
7. Without `--accept`: compute each frame's SSIM against the golden frame (`ffmpeg -i actual.png -i golden.png -lavfi ssim -f null -`), run `compareRuns`, print informative findings first, then the failing ones grouped by class. A video without golden is an error telling to run with `--accept`.
8. Remove the work directory in a `finally`, unless `--keep`, which prints its path.

- [ ] **Step 1: Implement** `regress-baseline.ts`. Keep it an orchestration of the pure modules: no comparison or parsing logic in this file.
- [ ] **Step 2: Build the real baseline:** `npm run video:baseline -- add --dir "$TUTOCAST_BASELINE" --from "$TUTOCAST_BASELINE/batch43-output" --slugs email-delivery-failures,event-questions,event-reports,organizer-monitor-followup --music "$VIDEO_MUSIC_PATH"`, then `verify`. Expected: exit 0.
- [ ] **Step 3: Accept the golden run:** `npm run video:regress -- --dir "$TUTOCAST_BASELINE" --accept --note "first golden, engine at <commit>"`. Expected: four videos accepted, `validationIssues` empty for each. Check by hand that `golden/email-delivery-failures/facts.json` and `golden/event-questions/facts.json` have a non-empty `framing.mailpitFocusFrames` and that one frame of each lies inside such an interval; open those two PNG files and confirm they show the focused mail pane.
- [ ] **Step 3b: Refusals,** on a scratch copy of the baseline folder. (a) In `videos/output/event-reports/timeline.json`, add 3000 to the `endMs` of the last cue, refresh the checksums with `set-backup --location scratch`, then run `--accept --slug event-reports --note x`. Expected: the command fails, names the validation issue (drift, or capture shorter than the timeline), and `golden/event-reports/` is unchanged. (b) Delete `validation.json` handling by making the scratch run's `validate.ts` unreachable (pass a wrong repository root through a temporary edit) and expect a failure that says the validation result is missing. (c) On the real baseline after step 3, `verify` exits 0 and counts the golden files.
- [ ] **Step 4: Sanity against the published files:** for each slug, `diff "$TUTOCAST_BASELINE/golden/<slug>/<slug>.vtt" "$TUTOCAST_BASELINE/batch43-output/<slug>/<slug>.vtt"`. Expected: identical. A difference is reported to the owner before going on; it would mean the current assembler no longer reproduces what is published.
- [ ] **Step 5: Run the loop twice:** `npm run video:regress -- --dir "$TUTOCAST_BASELINE"`. Expected both times: exit 0, no failing finding. Note the wall-clock time in the pull request.
- [ ] **Step 6: Prove the loop bites,** on a scratch copy of the checkout, never committed: (a) in `videos/lib/captions.ts` change the 42-character line limit to 40, run with `--slug event-reports`, expect a strict finding on `vtt`; (b) in `assemble.ts` change one mail crop height (`536` to `500`), run with `--slug event-questions`, expect a tolerance finding on a frame's SSIM; revert both.
- [ ] **Step 7: Document.** `videos/README.md`: what the baseline is, where it lives (`TUTOCAST_BASELINE`), the three commands, when to accept a new golden (intended change only, with a note), that the full loop still goes through the usual render workflow. `CHANGELOG.md`: one entry.
- [ ] **Step 8: Full checks:** `npm run lint`, `npm run typecheck`, `npm test`. Expected: all pass.
- [ ] **Step 9: Commit** `feat(videos): regression loop on a baseline of reference videos`, push, open the pull request (title `chore(videos): baseline, regression loop and core boundary guard`, body with what it adds, the measured loop time, `doc-img: unchanged`).

### Task 6: Complete the baseline (needs the owner's go)

Not part of the pull request; each step waits for the owner.

**Milestone.** The pull request of tasks 1 to 5 is part one of iteration 0. It already validates the loop on desktop videos and on the mail focus. Iteration 0 is complete only when step 3 below has passed: the phone-framed reference has its golden run, and the second copy has been synchronised and verified after every change to the baseline. No pull request of iteration 1 is merged before that.

- [ ] **Step 1: Phone-framed reference.** None of the four videos has `portraitFrames`. Through the usual render workflow, render `volunteer-register-mobile` once with its raw outputs kept, then `baseline add --slugs volunteer-register-mobile` and `regress --accept --slug volunteer-register-mobile --note "phone reference"`. Check that its golden `framing.portraitFrames` is non-empty and that one frame shows the phone frame.
- [ ] **Step 2: Backup location.** The owner names it; `npm run video:baseline -- set-backup --dir "$TUTOCAST_BASELINE" --location <path>`.
- [ ] **Step 3: Second copy, last.** After steps 1 and 2, copy `README.md`, `inventory.json`, `music/`, `videos/` and `golden/` to the backup location, replacing what is there. Then `verify` on both folders: both exit 0, and the two `inventory.json` files are byte-identical. Any later change to the baseline repeats this step.
- [ ] **Step 4:** remove `batch43-output/` from the baseline folder once step 3 has passed and the owner agrees; the slim set and the golden replace it.

## Coverage of the spec (iteration 0)

| Spec requirement | Task |
|---|---|
| Boundary test on an empty core (5.1) | 1 |
| Records stability and cache key (6) | 2 |
| Baseline with inventory, checksums, tool versions, restore procedure (6) | 3 |
| Comparison classes, blocking picture checks (6) | 4 |
| Regression loop from stored captures and audio (6) | 5 |
| Second copy; phone-framed reference (6) | 6 |
| One pull request, changelog, tests, no behaviour change (8) | Global Constraints |

Left for later iterations, as the spec says: declared pauses in the timeline (iteration 4 replaces the golden-based frozen check), the fake voice provider and sample project (fast loop, iteration 1 onward), new unit tests of assembly, voice splitting and validation (iterations 3 and 6).
