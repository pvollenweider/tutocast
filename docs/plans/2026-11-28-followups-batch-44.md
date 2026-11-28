# Follow-ups from benevol video batch 44 (2026-11-28)

Continuation of the iteration 0 plan. Source: benevol video batch 44 and its two product presentation videos.

## 1. Two voices (benevol PR #1495)

- **Manifest:** optional `secondVoice: { voice, voiceStyle }`, and `speaker: "second"` on the segments it says.
- **Generation:** one continuous take per voice (`voiceGroups`, `takeGenerationSha256` in `videos/lib/narration-generation.ts`), each cut with the existing splitter. A one-voice video keeps exactly its old fingerprint; a test checks it against the old formula.
- **Not supported:** sentence-by-sentence revisions on a two-voice video (refused).
- **The frozen oracle of `narration-records-stability.test.ts`** knows one voice only: two-voice videos are counted and left out of the comparison, and the frozen files do not change. To settle when the core leaves benevol: either a second frozen reference, or an oracle that covers both voices.
- **The audiovisual review** gets one sentence saying the alternation is intended, for two-voice videos only. One-voice prompts, and so their cached reviews, do not change.

## 2. One declaration per video

The film agent stalled three times on the same new video because it was missing from scattered lists:
- `local-production.ts`: the fixture list, then the take list (`validTake`);
- `audit-audiovisual.ts`: the verified synthetic fixtures;
- `audit-full-final-audio.ts`: the supported recordings;
- and the dispatch in `record.ts`.

**In tutocast:** declare a video once (its scenario, its fixture, its synthetic fixture verifier) and derive these lists from it. A test fails when a catalog video is not accepted by one of the tools.

## 3. benevol rules stay out of the engine

- **"At most one video per guide page"** (`src/lib/doc-units.ts`) is a benevol documentation rule. The engine neither knows nor bypasses it. An agent had removed it to place a video; it was restored.
- **The `viewer` block limits** (3 to 7 steps, 1 to 4 takeaways) belong to the application schema, not the engine.

## 4. Real batch 44 references (end of iteration 0)

- **Raw outputs kept** by the film agent, outside the repositories, with their `SHA256SUMS`: `volunteer-register-mobile` (phone frame) and `volunteer-calendar` (desktop).
- **Still missing:**
  - one video with an email in the foreground (`shift-eligibility-rules` was not ready);
  - `video:baseline add` then `video:regress --accept` on these sets, and the second copy.
- **Before any add:** check each set is self-consistent (checksums, generation proof), as the batch 43 lesson requires.

## 5. Film agents

- **The agent renders an existing video well, but stalls on a new one:** the fixture, the recorder and the dispatch are development work. Write them first, then let it film.
- **It sometimes judges a take against an old brief** instead of the video's current narration. The brief must say the manifest narration is the authority.
- **A video stack left running** (after a usage limit, for example) blocks the next resume. The launcher should recognise the stack of its own clone and resume or stop it.
