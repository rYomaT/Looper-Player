# Dora Report — WAV Export v1: Fetch/Decode Error Propagation Fix (local only)

Local source edit + local testing only. No commit, push, merge, GitHub write,
Space rebuild, Pages deployment, or review-branch update was performed.
Staging remains at baseline `bea8a085…`, untouched.

## Source identity

- Starting point verified: `index.html` SHA-256
  `d2906a7bd19b191494e76458321e583bee7bbc2c8de4692d81c2578a69e591c1`,
  1,357,790 bytes, 11,281 lines.
- Result: `~/workspace/ts-spaces/gitalian-xi-pureiya-you-da-yong/index.html`
  SHA-256 `91be7158f01ac4bcbaa1923ccb274993671e0ce9593ade74e032cb102d884732`,
  1,358,628 bytes, 11,299 lines.
- Changed application files: `index.html` only.
- Diffs: `fix-fetch-decode.diff` (from `d2906a7b…`, 58 lines) and
  `wav-export-v1-full.diff` (from baseline `bea8a085…`, 312 lines) in this folder.

## Fix

Root cause: `decodeFrom()` let fetch/decode rejections throw through to
`exportLoopWav()`'s catch, which read `err.__exportReason` — a property
nothing ever set — so both failures showed the generic error toast.

- `getExportBuffer()`/`decodeFrom()` now returns typed results for both
  phases: acquisition (fetch incl. HTTP error status, or Blob read) failure
  → `{ok:false, reason:"fetch"}`; `decodeAudioData` failure (incl.
  synchronous private-decode throw) → `{ok:false, reason:"decode"}`.
  No reliance on `err.__exportReason` (zero occurrences remain).
- Stale generation at failure time → `reason:"aborted"`, so neither a
  failure toast nor a success toast nor a download occurs after switching
  away and back.
- `exportLoopWav()` messages: `fetch` keeps the existing
  「この音源はブラウザから取得できないため書き出せません。MP3をダウンロードしてローカル追加してください」;
  `decode` uses the existing decode message
  「音声データを再生できる形式に変換できませんでした。ファイルの形式が、このブラウザで対応していない可能性があります。」
  (both already in PAIRS with EN translations; no UI scope change).
- The catch in `exportLoopWav()` now only handles unexpected
  encode/download errors as generic `"error"`.
- Preserved: cleanup/finally-equivalent path, generation cancellation,
  identity triple-check, single-flight, playback state, WAV format,
  sample-rate policy, UI scope. No unrelated code changed.

## Tests

Evidence in this folder: `test-fix.mjs` + `unit-fix-results.txt` (13/13),
`test-suite.mjs` + `unit-suite-results.txt` (existing suite 27/27, with the
one outdated T16 expectation updated from "throws" to typed fetch result),
`browser-fix-test.mjs` + `harness.html` + `browser-fix-results.txt` (5/5),
`downloads/Synth_riff_0.00-0.50.wav`.

Unit (Node, extracted code, mocked fetch/AC):
- PASS fetch rejection → reason `fetch`, fetch toast, no download/success, cleanup (busy/button restored).
- PASS fetch HTTP 404 → reason `fetch`.
- PASS decode rejection → reason `decode`, decode toast, no download/success, cleanup.
- PASS local Blob decode rejection → decode toast.
- PASS success regression: WAV bytes identical before/after fix
  (60 B, SHA-256 `eeaa47bce7d20a8d4ae66c388a3e3a11b9adcca0a14847a3a12badc1d40ee37f` both).
- PASS stale generation during slow decode failure, slow fetch failure, and
  slow decode success (switch away+back): no download, no toast, cleanup;
  single-flight preserved.
- PASS existing unit suite 27/27.

Browser (headless Chromium; app code is IIFE-scoped, so the export section
was extracted verbatim into a harness page — real fetch/Response,
real `decodeAudioData`, real Blob download; this is browser-environment
testing of the extracted code, not full-app UI driving):
- PASS fetch rejection → fetch toast, no success, cleanup.
- PASS garbage bytes → real `decodeAudioData` rejection → decode toast, no success, cleanup.
- PASS both failures produced no download; subsequent success downloaded
  exactly one WAV (96,044 B, RIFF, 48000 Hz, stereo) with success toast.
- PASS no page exceptions.

Previously NOT RUN items remain NOT RUN: T10 browser mid-decode song-switch
race in the full app, T15 allocation-failure simulation, T17 CORS-ok remote,
T23 Android real device, T24 Space iframe download, T26 YouTube lifecycle
regression, T27 complete delete/setlist regression, T20 Android non-ASCII
filename, T18 real playback-position measurement, Edge/Firefox/Safari.

Awaiting Gress re-review and Ryoma's separate authorization for any
commit/push/publication.
