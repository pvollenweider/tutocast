# tutocast: extracting the tutorial video pipeline

Date: 2026-11-24. Status: approved by the owner on 2026-11-24.

## 1. Intent

benevol.app has produced 71 narrated tutorial videos with a pipeline that lives in
`videos/` of the benevol repository. The pipeline works, but the method is spread over
project instructions, agent notes and 18,000 lines of code, most of it specific to benevol.

The owner wants that pipeline to become **tutocast**: a reusable engine plus an agent
skill that takes a request such as "make a video showing X" from scenario to published
video, in any web project. benevol stays the first user. A demo video for Jahia is the
example of a second user.

Why now: every new video batch repeats knowledge that is written nowhere reusable, and
the benevol repository carries generic video code it should not own.

## 2. Goals, non-goals, anti-goals

Goals
- G1. One engine for narration, synchronised capture, assembly, captions, posters,
  validation, publishing and YouTube upload, with no knowledge of benevol.
- G2. One skill that teaches an agent the whole method: brief, scenario, narration,
  demo data, capture scenario, rehearsal, voice, recording, assembly, review, publishing.
- G3. benevol keeps only what is its own: capture scenarios, seeds, fixtures, catalog,
  manifests, brand settings and a small configuration file. `videos/` shrinks accordingly.
- G4. benevol can produce and publish videos at the end of every iteration.
- G5. A second project with a different stack can adopt the engine through
  configuration and hooks only.

Non-goals (first version)
- Capturing native or desktop applications. Web applications through Playwright only.
- A video editor, a hosting service, or rendering in CI.
- A translation or dubbing workflow. Language and voice are configurable per video;
  producing one video in several languages is later work.
- Moving the public video pages of the benevol website (`src/lib/video-catalog.ts`).
- Re-rendering published videos because of the migration.

Anti-goals (failure even if it "works")
- A forced re-recording, or a published video's committed records (audio metadata,
  audit and review files) no longer validating, because of the refactoring.
- A re-recorded video looking different because per-video capture settings were
  flattened into one project-wide value.
- A core that still names benevol, Mailpit, a benevol port, host or video ID.
- Configuration that is harder to write than the code it replaced.
- Losing a safety guard: local hosts only, fictitious data, no production database.

## 3. Current state (measured on `origin/main`, 2026-11-24)

- `make video ID=X` runs `videos/tools/build.ts`: type check, manifest load, voice
  generation (Gemini, one continuous take split on silences), speech-recognition audit
  (word error rate at most 0.12), seed, capture (`record.ts`), assembly (ffmpeg),
  validation. Posters, publishing and YouTube are separate commands.
- Synchronisation: the voice is generated first. Each scene gets a time budget equal to
  the duration of its audio segment. Inside a scene, `at("phrase")` waits for the start of
  the sentence containing that phrase; sentence starts come from matching detected
  silences to expected sentence boundaries. Validation measures the sentences again on
  the final audio and flags drift and any click that lands before its sentence.
- Size by bucket:
  - A. Generic as it is: about 1,100 lines plus 500 lines of tests (sentence timing,
    music levels, input sounds, publish plan, caption line breaking, review frames).
  - B. Generic once a seam exists: about 3,100 lines (manifest and catalog loading,
    voice and audit tools, assembly, validation, posters, publishing, YouTube, the
    capture harness of about 400 lines inside `record.ts`, the build orchestrator).
  - C. benevol only: about 15,000 lines (66 inline scenarios in `record.ts`, 31
    `record-*` libraries, about 45 prepare/verify/inspect tools, fixtures, seeds).
- Ties to benevol found in bucket B: fixed paths (`cwd/videos`), a fixed voice model
  name, French prompts and word normalisations, lists of benevol video IDs inside
  `assemble.ts` (mail client crop, phone crop), a check against `origin/main`, music loop
  constants for one track, brand colours, a kubectl publisher, channel and site constants
  for YouTube, a pinned Chromium path, the `fr-CH` locale and Zurich time zone.
- A partial seam already exists: 12 scenarios receive a toolkit object
  `{page, base, title, scene, tap, settle, typeNaturally, fill, dir}`.
- No tests exist for assembly, voice generation, validation or the capture harness.

## 4. Approaches considered

- A. Method only: a plugin with the skill and templates; each project copies the code.
  Fast, but every project owns a diverging copy of the engine.
- B. Shared tool at once: a separate repository with engine and skill, benevol switches
  to it. One engine, but the generic/specific cut is made without a second user and the
  migration of benevol happens across two repositories.
- C. Prepare inside benevol: isolate the core in `videos/core/` with a hard boundary and
  the skill in the repository, then move it out.

**Chosen by the owner: C as the first stage, B as the target.** The boundary is drawn
and proven inside benevol, where production never stops; the move to the tutocast
repository becomes a relocation. The Jahia demo is the exit test of the boundary.

## 5. Design

### 5.1 Layout during stage 1 (inside benevol)

```
videos/core/        generic engine, moves to tutocast unchanged
videos/project/     benevol scenarios, hooks, fixtures (bucket C)
videos/manifests/   content (unchanged)
tutocast.config.ts  project configuration and hooks
```

Boundary rule: a file under `videos/core/` imports only from `videos/core/`, Node
built-ins and declared dependencies, and contains none of a list of forbidden tokens
(benevol, Mailpit, benevol ports and hosts, known video IDs). A test enforces both.

### 5.2 Seams

Configuration (data):
- paths (manifests, output, catalog), default language, locale, time zone, viewport;
- voice: provider, model, voice name, style; audit model and thresholds;
- music: track path, loop points, gain; target loudness gap to the voice;
- brand: colours, logo, site and media URLs, YouTube channel settings, tags;
- catalog schema: the file keeps its flat shape on disk, because the benevol website
  reads it directly. The core reads its own fields (`id, manifest, published,
  captureReady, revision, tags, thumbnailTitle`) and hands every other field to the
  hooks untouched (my call). Rule against collisions: the core's field names are a
  reserved list published with each engine version; the project declares the names of
  its own fields in its configuration, and loading fails when one of them is reserved.
  The catalog schema version is declared in the project configuration, not in the
  file, so the website's reader is untouched. A new core field is a new schema version;
- per-video overrides: locale, time zone, browser build, base URL and serve mode can
  differ per video. Every hook receives the catalog entry, and benevol keeps its
  existing per-video differences exactly (my call).

Providers and hooks (code):
- `tts` and `asr` providers (Gemini is the first implementation), prompt templates per
  language;
- `normalizeWords` for the fidelity audit and `formatCaption` per locale;
- `app`: optional lifecycle of the product under test (`start`, `stop`, base URL).
  benevol implements it with its clean-copy build and serve tool; a project may also
  declare that the application is already running (my call);
- `seed`, `preRecord`, `launchBrowser`, `setup` (login, warm-up), `settle`;
- `scenarios`: a registry keyed by video ID; each scenario receives the toolkit;
- `frames`: project-specific crops and focus effects for assembly;
- `provenance`: proves which product build was filmed (benevol: commit of `origin/main`
  and build proof file);
- `publisher`: where rendered files go (benevol: kubectl and tar to the media pod).

### 5.2.1 Scenario contract

The scenario interface is the main contract between the engine and its projects. It is
written down first (iteration 1, as types and contract tests), before any code moves:

- a scenario is `async (kit, entry) => void`, registered under a video ID;
- `kit.scene(id, async (at) => …)` runs one narration segment within the time budget
  of its audio; `at(fraction)` and `at("phrase")` wait for a point of the narration;
- `kit.tap`, `kit.typeNaturally`, `kit.fill`, `kit.dragVisibly`, `kit.settle` act
  visibly; `kit.page`, `kit.base`, `kit.title`, `kit.dir` give access to the browser
  page, the base URL, the video title and the run directory;
- framing requests (phone frame, detail frame) go through the kit, not through
  assembly code keyed by video ID.

The contract carries a version number. Contracts are frozen in two steps: the capture
contract (scenario, toolkit, run contract, network policy) after the early Jahia trial
(iteration 5); the assembly contract (framing requests, frames hook, provenance hook)
after iteration 6, once the trial project has been re-assembled with the extracted
assembly. Until its freeze, changing a contract costs one adaptation in benevol.

### 5.2.2 Run contract

Every run of `record` or `build` owns its directory, its processes and its ports.

- Run directory: a working directory per run holds logs, temporary files and a run
  record (`run.json`: run ID, stage reached, exit status of each hook, process IDs and
  ports started by the run, tool versions, effective configuration without secrets).
  Final artefacts keep their stable paths under the output directory of the video.
- Ports: taken from the project configuration; the run fails at start when a port is
  busy. It never frees a port it did not open.
- Order: `app.start`, `seed`, `preRecord`, `launchBrowser`, `setup`, scenario, then
  teardown in reverse order.
- Cleanup: a hook registers each resource in the run context at the moment it creates
  it (process, port, temporary directory, with the way to stop it), not when it
  returns. A hook that starts a process and then fails leaves it registered. The
  registrations are written to the run record at once.
- Teardown runs after success, failure or a signal (interrupt, terminate) and stops
  only what this run registered. Nothing else on the machine is touched.
- Abrupt end (kill, crash, power loss): teardown cannot run. Every command therefore
  starts with a recovery pass: it reads the run records left unfinished, skips every run that is still active, checks
  for the others that each recorded process ID still belongs to the recorded command (start time and
  command line), stops those and only those, and marks the run as recovered. A
  process that no longer matches is left alone and reported. A run is active while
  it holds its lock (one lock per run, held by the engine process for its whole
  life and released by the operating system when that process dies). Process
  identity proves where a process comes from, not that its session is over; only a
  free lock makes a run abandoned.
- Time limits: each hook has a time limit with a default, changeable in the
  configuration. Hooks receive a cancellation signal; at the limit the engine raises
  it, waits a short grace period, then stops the resources the hook registered. An
  expired limit alone does not stop work in progress, the cancellation does.
- Failure: a failing hook ends the run with a non-zero status after teardown; the run
  record names the stage and keeps the logs. No partial capture is kept as a take.
- Relaunch: a new run reuses only the narration audio (same cache key) and, when the
  project says so, a running application. Seed and setup always run again: a take
  starts from reset data.

### 5.2.3 Capture safety

The capture must show fictitious data and must not reach production. Guards in the
core, not removable by configuration:

- Allowed origins: local addresses, plus hosts the project maps to a local proxy, plus
  external origins the project lists explicitly (for example a font service).
- Network policy in the browser context, applied to navigations, sub-resources and
  WebSockets: a request to any other origin is blocked and written to the run record.
  A blocked main-frame navigation or redirect fails the take. Blocked sub-resources
  fail the take unless the project configuration downgrades them to a warning.
- Hooks: the engine cannot sandbox project code. The project declares the services
  its hooks use (database, mail catcher, API), and the engine checks before the run
  that each resolves to a local address. The project must provide an
  `assertFixtureEnvironment` hook that proves the data is fictitious (for example a
  marker in the database); without it the run refuses to start.
- "Application already running" mode: the same network policy and the same
  `assertFixtureEnvironment` hook apply. Provenance is recorded as `unverified` unless
  the provenance hook supplies proof, and `publish` refuses an unverified take unless
  the owner passes an explicit override.

### 5.3 Commands

One entry point, `tutocast <command> [id]`: `tts`, `audit`, `rehearse`, `record`,
`assemble`, `validate`, `build` (the chain), `posters`, `publish`, `youtube`,
`impact <label>` (lists videos whose narration or scenario mention a label), and the
narration repair commands that fix one sentence without a new take (`revise`, `recut`,
`align`, `locate-boundary`, `transcribe`). These belong to the core because validation
accepts the revision records they write (my call). The batch-specific `resume-*`
scripts are retired or stay in the project. `audit-audiovisual` (reads the benevol
database) and the final review evidence check stay in the project during stage 1; a
generic review command is later work (my call).
benevol keeps its `make video*` targets; they call these commands.

### 5.4 The skill

Plain Markdown, readable by any coding agent. One entry file with the stages and when
to stop for review, plus reference files loaded on demand:
1. Brief: audience, one task per video, length.
2. Scenario and narration: segments, one sentence per action, project vocabulary.
3. Demo data: fictitious identities, reset before every take, local services only.
4. Capture scenario: toolkit reference, anchoring actions to sentences.
5. Rehearsal without audio, then voice, audit, recording.
6. Assembly, validation, review checklist (sync of narration and actions, music 12 to
   20 LU under the voice and never inaudible, nothing technical on screen).
7. Posters, publishing, render inventory, YouTube, bookkeeping (revision, changelog).
8. Maintenance: finding videos touched by a UI or documentation change.
9. Troubleshooting: failed voice split, drift, overrun scenes.

benevol's instructions keep a short pointer to the skill and its own rules (vocabulary
file, production context, who renders).

### 5.5 Stage 2: the tutocast repository

- Contents: the engine as a Node package with a `tutocast` binary, the skill, a Claude
  Code plugin manifest, a sample project, documentation.
- benevol depends on a tagged version of the package (my call: Git tag dependency
  first; publishing to npm when a second user needs it).
- History: filtering on `videos/core/` alone would keep history only from the day the
  files moved there. The procedure filters on the list of original paths of each core
  file, with renames to their final place, on a trial clone first. Check before the
  real move: `git log --follow` on sample files reaches the commits made before the
  move into `videos/core/`. If the check fails, the history stays in benevol and the
  tutocast repository starts from a single import commit that names the source
  commit.

### 5.6 Jahia: early trial, then exit test

A single project shapes interfaces to its own habits. Jahia therefore comes in twice.

- Early trial (iteration 5, before the commands are frozen): a scratch project outside
  benevol uses the core by path. One page, three actions, English narration, on a
  local Jahia in Docker. It exercises configuration, the scenario contract, the run
  contract, the network policy and a second language. Result: a list of boundary
  defects, fixed generically before the capture contract is frozen. The trial project
  is kept and run again at iteration 6 with one framing request and a provenance
  hook, before the assembly contract is frozen. The trial video is not published.
- Exit test (stage 3): one complete short demo video made with the packaged tool,
  data prepared through Jahia's own provisioning. Pass condition: no change to the
  engine other than generic fixes; every engine change needed is recorded as a
  boundary defect.

## 6. Tests

| Loop | What runs | When | Duration target |
|---|---|---|---|
| Fast | unit tests of the core; boundary test; sample project end to end with a fake voice provider (synthetic audio with known pauses) and a static demo page | every change, CI | under 2 minutes, no API key |
| Regression | re-assembly and validation of reference videos from stored captures and audio, compared by class (below) | every iteration | minutes, no API key |
| Full | fresh recording of the reference videos through the normal render workflow | end of each stage | hours |

- Reference videos: one desktop, one phone-framed, one with a mail focus effect
  (proposed: `GLOBAL_SEARCH`, `volunteer-register-mobile`, `LAST_MINUTE_CHANGES`).
- Baseline: narration audio and raw captures are not kept today. Git holds only JSON,
  captions and transcripts; the media server holds only the published files. On
  2026-11-24 the only complete sets (capture, audio, timeline) are four desktop videos
  in a temporary render copy (`email-delivery-failures`, `event-questions`,
  `event-reports`, `organizer-monitor-followup`). Step 0 copies them to a durable
  baseline folder outside Git and renders the phone-framed and mail-focus references
  once. A fresh render has a new voice; that is fine, the baseline only has to be
  consistent with itself.
- Comparison classes: strict (caption text and cue order, transcript, scene and anchor
  identifiers, structure of the mix description: any difference fails); tolerance
  (duration within one frame, loudness within 0.5 LU, cue times within a stated number
  of milliseconds); informative (encoder-dependent values: reported, never failing).
  Each compared value belongs to one class, listed in the test.
- Picture checks, blocking: on every re-assembled reference, (1) no black stretch, and no frozen stretch beyond a stated length outside the
  pauses the scenario declares (a still screen while the narration continues is
  legitimate and recorded in the timeline), (2) output size and the geometry of each framing
  effect (phone frame, detail frame, mail focus) equal to the baseline, (3) a set of
  chosen frames per reference (at least one per scene and one inside each framing
  effect) compared to the baseline frames with a perceptual tolerance. A difference
  above the tolerance fails the loop; the reviewer then either fixes the regression
  or, when the change is intended, accepts the new frames, which updates the baseline
  inventory with a note.
- Baseline inventory: the baseline folder carries an inventory file with a SHA-256 per
  file, the versions of the tools that produced it (Node, Playwright, Chromium
  revision, ffmpeg), the effective configuration, the source commit and a restore
  procedure. The regression loop verifies the checksums before use. A folder on one
  disk is fragile: a second copy goes to a backup location chosen by the owner.
- Records stability: tests prove that the voice cache key of every manifest is
  unchanged and that the committed audio metadata and audit files of all 71 videos
  still pass the core's checks.
- Who runs what: the fast and regression loops need no API key and run where the code
  is written. The full loop goes through the existing render workflow with the
  owner's go.
- Take archive: from now on the engine archives, for each published take, what a
  faithful re-assembly needs: narration audio, raw capture, timeline and the run
  record, with checksums, through an archive adapter configured by the project. The
  narration alone would allow sentence fixes but not re-assembly.
- New unit tests for what has none today: assembly filter graph (built by a pure
  function, compared to a snapshot), voice splitting, validation checks, scene and cue
  timing with a fake clock.

## 7. Iterations

Each iteration is one pull request in benevol, ends with green CI, the fast and
regression loops passing, and benevol able to render.

0. Baseline with inventory and second copy, reference fixtures, records-stability
   tests, boundary test (empty core).
1. Configuration file, paths, catalog rule; scenario contract and run contract written
   as types and contract tests.
2. Bucket A modules and their tests move to the core.
3. Narration: provider interfaces, language templates, normalisation hook.
4. Capture harness: `recordVideo`, toolkit, run contract and network policy in the
   core; the 66 inline scenarios stay in one benevol file behind the registry.
5. Early Jahia trial; boundary defects fixed; capture contract frozen.
6. Assembly and validation: frames hook, music settings, provenance hook, picture
   checks, new tests; trial project re-assembled; assembly contract frozen.
7. Orchestrator and `tutocast` commands, frozen after the trial; make targets call
   them; take archive.
8. Posters, publisher adapter, YouTube brand settings.
9. Skill and documentation; benevol instructions shortened. Full loop. End of stage 1.
10. Stage 2: history procedure on a trial clone, repository, package, plugin, sample
    project, benevol switches. Full loop.
11. Stage 3: Jahia exit test.
12. Later, optional: split the 66 inline scenarios into one file each.

## 8. Constraints

- benevol rules apply to its pull requests: changelog entry, tests for every change,
  one pull request at a time, English on GitHub, no attribution to an assistant.
- Videos are rendered from a clean copy of `origin/main`, never from the owner's
  checkout; processes and ports of other sessions are never touched.
- Secrets (voice API key, YouTube credentials) are read from the environment or a
  user directory and never written to outputs.
- Runtime: each engine version declares one supported combination: Node major, exact
  Playwright version with its Chromium revision, ffmpeg major. Today benevol runs
  Node 26, Playwright 1.65.0 (Chromium revision 1254) and ffmpeg 8.1. The versions
  really used are written to the run record and the timeline; a run outside the
  supported combination fails unless explicitly overridden, and the override is
  recorded.
- Per-video browser pins: the supported combination is the default for new videos. A
  video may pin another browser build in its catalog entry; that is a declared
  exception, not an override. The engine checks that the pinned build is installed,
  records it, and marks it "supported" (same Playwright version) or "legacy" (older
  build kept so a re-recording looks the same). Legacy pins are listed by a command
  so the project can retire them when those videos are next refilmed.

## 9. Decisions and open points

- Licence of tutocast: **MIT** (owner, 2026-11-24). The engine code comes from the
  AGPL benevol repository; all 50 commits touching it have a single author, the owner,
  who relicenses his own work. benevol itself stays under AGPL v3.
- Baseline folder: a local folder outside Git, on the owner's machine. The four complete
  sets were copied there on 2026-11-24 (`batch43-output/`, 907 MB, verified identical).
- Review of 2026-11-24 (second opinion, accepted): early Jahia trial, run contract,
  capture safety, baseline inventory and take archive, supported version combination,
  comparison classes, history procedure, catalog collision rule, scenario contract
  defined first.
- Second round, same day (accepted): resources registered at creation with
  cooperative cancellation, recovery after an abrupt end, blocking picture checks,
  contracts frozen in two steps, legacy browser pins.
- Open: subject of the early Jahia trial (proposed: sign in to jContent, open a page,
  edit and save one text) and of the exit-test video.
- Open: backup location for the second copy of the baseline and for the take archive.

## 10. Left to the builder

File names inside `videos/core/`, exact TypeScript signatures of providers and hooks,
the forbidden-token list, snapshot formats, and the content of the sample project.
