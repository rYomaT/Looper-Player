# Dora Report — Time L∞per WAV Export v1: Gress Code Review Package

READ-ONLY package. No source edits, commits, pushes, GitHub writes, Space rebuilds, Pages deploys, or external writes were performed for this package. Implementation tests not actually run remain NOT RUN.

## 1. Source identity, diff verification, changed files

- Baseline: staging `~/workspace/github-push/looper-player/index.html`, SHA-256 `bea8a0856f97d5ec4fca36870366eae18ec5aa1aba5e3e65f143c19a4b9c8a0b`, 1,344,790 bytes, 11,034 lines, mtime 2026-12-08 14:23:12 UTC.
- Result: Space source `~/workspace/ts-spaces/gitalian-xi-pureiya-you-da-yong/index.html`, SHA-256 `d2906a7bd19b191494e76458321e583bee7bbc2c8de4692d81c2578a69e591c1`, 1,357,790 bytes, 11,281 lines, mtime 2026-12-10 05:57:33 UTC.
- Preserved baseline copy `hidden_files/wav-export-v1/index.before.html` also hashes to baseline.
- Verification performed for this package: copied baseline to /tmp, rewrote only the two diff header path lines to a/index.html and b/index.html, `patch -p1 --dry-run` succeeded, applied in /tmp, patched SHA-256 exactly equals result SHA and bytes equal result. Regenerated `diff -u baseline result` body is byte-identical to supplied diff body (292 body lines).
- Exact changed application-file list: `index.html` only (Space source). Staging index.html remains baseline. Other files in Space folder have mtimes on/before 2026-12-08, before implementation; only index.html is 2026-12-10. Evidence/test files under hidden_files/wav-export-v1 were created intentionally and are not app files.
- Limit: neither staging nor Space folder is a git working tree, so this is hash/mtime/diff evidence, not a git-status proof; transient changes outside these folders cannot be excluded from this evidence alone.

Complete unified diff is included verbatim in Appendix A and as `wav-export-v1.diff` beside this report. Full line-numbered code sections are in `code-sections.md` beside this report.

## 2. Code review map

- Entry/single-flight: `exportLoopWav` L4227-L4288; busy guard L4228, set L4230, reset in final then L4280. Captured song identity and saved bounds snapshot L4233-L4236.
- Identity: reuse only if `waBuffer && waSongId===captured.songId && currentSong===captured.songRef && mode==="audio"` in `getExportBuffer` L4173-L4218 (reuse branch near L4176). Captured buffer reference is passed through encode; global is not re-read for samples.
- Generation lifecycle: globals L3510; incremented at export start L4231 (`++exportGen`) and in `loadSong` L4715. Checks: after local/blob fetch and decode in getExportBuffer, after getExportBuffer, after confirm, encode chunk step start, after encode before object URL/download, after click before success toast; failToast itself checks currency. Stale therefore cannot reach download if it becomes stale at any await/chunk/confirm boundary, and cannot show success/failure toast. Switch away and back still increments generation in loadSong, so old token remains stale.
- Cleanup: final `.then` L4276-L4287 runs after success, handled failure, abort, and caught rejection: ownedBuffer reference dropped, object URL revoke scheduled, exportBusy=false, button restored if still connected. Note: this is finally-equivalent promise chaining, not a literal `finally` block.
- Private decode/rate: `privateDecodeRate` L4153 = `waCtx.sampleRate` if available else 44100. `decodeAudioPrivate` L4154-L4167 creates a new AudioContext requesting that rate (fallback default context on constructor error), copies input before decodeAudioData, closes context. WAV header rate is `plan.rate`, taken from decoded `buffer.sampleRate` in wavExportPlan L4098-L4112. Policy confirmed; native file rate is not claimed. Observation for review: implementation uses a private AudioContext, not OfflineAudioContext.
- PCM/header/RIFF: wavPcm16Sample L4080-L4084 (NaN/non-number 0, clamp, asymmetric scale); wavExportPlan rounding/clamp/reject and RIFF check `36+dataBytes>4294967295`; wavHeaderBytes L4113-L4127; encodeWavPcm16 L4130-L4152 frame-major interleave, subarray views, 1-second chunks, generation check each chunk.
- UI/YouTube/PAIRS: CSS L319-L321; PAIRS L2372-L2384; edit form L6390-L6398, YouTube disabled attribute + explanation, saved-interval/1.00x caption otherwise, click handler passes currentSong/sec/button.

Potential review notes / gaps found in this read-only pass:
1. Download click and generation check are synchronous with no await between post-encode check, object-URL creation, and `a.click()`; a switch cannot interleave in ordinary JS execution there. The post-click check only gates success toast, as download has already been initiated by then.
2. Owned-buffer cleanup drops the reference for GC; there is no explicit buffer free API. Private decode context is closed.
3. Generic PAIRS entry `書き出す -> Export` L2384 could translate any future/other exact substring occurrence; current grep shows only confirm button plus longer export strings.
4. Browser evidence file contains two FAIL-labelled assertions (see T19/T25) caused by expected language being opposite to observed language; observed payloads themselves show disabled YouTube button in both languages. This package does not hide those FAIL labels.

## 3. Test matrix T1-T27

Evidence: `../unit-results.txt` (27/27 unit assertions), `../browser-results.txt` (headless Chromium), `../report.md`, screenshots `../390-youtube-edit.png`, `../1280-youtube-edit.png`, test scripts `../test.mjs`, `../browser-test.mjs`, `../browser-test2.mjs`.

| ID | Status | Evidence / distinction |
|---|---|---|
| T1 boundary/frames | PASS | Unit frames 4410 for 0.1-0.2s @44100; browser 10.000s WAV 1,764,044B |
| T2 rounding/clamp | PASS (unit) | clamp, a>=duration reject, half-round |
| T3 invalid | PASS (unit) | invalid intervals; orchestrator invalid no download |
| T4 PCM16 | PASS (unit) | pcm vectors |
| T5 mono/stereo interleave | PASS (unit) | interleave sequence; mono rate |
| T6 header | PASS | Unit header; browser header/duration rate44100 |
| T7 buffer unchanged | PASS (unit) | unchanged assertion |
| T8 0.5x/2x -> 1.00x | PASS (unit-simulated orchestrator) | equal sizes/toasts both speeds; not a browser practice-speed export |
| T9 identity | PASS (unit) | reuse match; mismatch no reuse |
| T10 stale generation | PASS (unit-simulated); browser race NOT RUN | Unit stale no download/toast, encode abort, busy reset. Exact browser switch-away mid-decode test NOT RUN |
| T11 single-flight | PASS (unit) | single-flight assertion |
| T12 no fade | PASS (code inspection + exact-slice unit) | No fade code/UI in diff |
| T13 RIFF reject | PASS (unit) | reason riff |
| T14 >10MB warning | PASS (browser) | 10.1MB warning, cancel no download, accept 10,584,044B |
| T15 allocation failure | NOT RUN | No simulation evidence |
| T16 CORS/decode failure | PASS (unit-level); browser remote NOT RUN | Unit fetch throw reaches orchestrator; no browser remote CORS test |
| T17 CORS-ok remote | NOT RUN | No successful remote fetch/decode evidence |
| T18 playback unchanged | PARTIAL PASS | Unit/browser state+toast checked; real playback position was NOT measured |
| T19 YouTube disabled | PASS functionally in browser, with harness FAIL label | Browser payload disabled=true with EN explanation in one run and JA in another; assertion expected opposite language |
| T20 filename | PASS (unit); Android NOT RUN | Sanitization/cap/Japanese/empty unit; report notes headless shell dropped non-ASCII name to download; Android Chrome behavior not inferred |
| T21 download | PASS headless Chromium; other browsers NOT RUN | Local loop download; Edge/Firefox/Safari NOT RUN |
| T22 390px | PASS | 390px screenshot evidence |
| T23 Android real device | NOT RUN | Space/Pages not published with new code |
| T24 Space iframe download | NOT RUN | Space not rebuilt per boundary |
| T25 JA/EN | PASS functionally, with harness FAIL label | Both JA and EN label/note payloads observed; automated assertion language expectation inverted, so not a clean automated PASS |
| T26 YouTube lifecycle regression | NOT RUN | Unpublished local build; headless YouTube not playing; only no page exceptions |
| T27 existing flows | PARTIAL PASS | Browser loop create/edit/save/export; complete delete/setlist regression NOT RUN |

No FAIL of product behavior is recorded; the two FAIL labels in browser-results.txt are language-expectation assertion failures described above and are preserved in evidence.

## 4. Confirmations requested

- Sample-rate policy confirmed in code L4153 and header plan.rate from decoded buffer: private decode requests waCtx.sampleRate when available, otherwise 44100 Hz; WAV header uses actual decoded AudioBuffer.sampleRate.
- Stale export confirmation: generation token increments on loadSong and export start; checks at async/chunk/confirm/pre-download boundaries prevent stale download, failToast/success toast are currency-gated, cleanup final-then always resets busy/button and releases owned/object-URL references. Browser mid-decode race remains NOT RUN (T10), so this confirmation is code+unit evidence, not browser race evidence.

## Appendix A — Complete unified diff

```diff
--- index.before.html	2026-12-10 05:52:58.826761722 +0000
+++ /home/hatch/workspace/ts-spaces/gitalian-xi-pureiya-you-da-yong/index.html	2026-12-10 05:57:33.389506467 +0000
@@ -316,6 +316,9 @@
 .loop-edit .edit-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:2px}
 .loop-edit .edit-actions .btn{flex:1}
 .loop-edit .edit-actions .btn.primary{flex:1.2}
+.loop-edit .edit-export{display:flex;flex-direction:column;gap:6px}
+.loop-edit .edit-export .btn{width:100%;min-height:3rem}
+.loop-edit .edit-export-note{margin:0;font-size:.8rem;color:var(--ink2);line-height:1.5}
 
 /* Library */
 .library{margin-bottom:18px}
@@ -2366,6 +2369,19 @@
 /* Japanese phrase -> English phrase, for every literal the page
    renders (static HTML text, placeholders, aria-labels, toasts…). */
 var PAIRS = [
+["ループ音源を書き出す（WAV）", "Export loop audio (WAV)"],
+["書き出しは保存済みの区間を、練習速度に関係なく元の速度（1.00×）で書き出します", "Exports the saved interval at original speed (1.00×), regardless of practice speed"],
+["YouTubeの音源は書き出せません。ループ設定だけ共有できます", "YouTube audio can't be exported. Only the loop settings can be shared."],
+["この音源はブラウザから取得できないため書き出せません。MP3をダウンロードしてローカル追加してください", "This audio can't be fetched by the browser, so it can't be exported. Download the MP3 and add it locally."],
+["ローカル音源ファイルが見つかりません。再追加してください", "Local audio file not found. Please add it again."],
+["ループ区間が正しくないため書き出せません", "The loop interval is invalid, so it can't be exported."],
+["書き出しサイズが上限を超えるため書き出せません", "The export is too large to write as a WAV file."],
+["WAVの書き出しに失敗しました", "Failed to export the WAV file."],
+["WAVを書き出しました（元の速度 1.00×）", "Exported WAV (original speed 1.00×)"],
+["書き出し中…", "Exporting…"],
+["書き出しファイルは約", "The export file will be about "],
+["MBになります。続けますか？", " MB. Continue?"],
+["書き出す", "Export"],
 ["設定：各種設定と使い方・解説です。", "Settings and how-to guide"],
 ["例：Hotel California Eagles", "e.g. Hotel California — Eagles"],
 ["例：スタジオ録音 2026-11-15", "e.g. Studio recording 2026-11-15"],
@@ -3491,6 +3507,7 @@
 var AC = window.AudioContext || window.webkitAudioContext || null;
 var waCtx = null, waBuffer = null, waSrc = null, waGain = null;
 var waStartCtx = 0, waStartOff = 0, waPlaying = false, waSongId = null, waDur = 0, seamless = false;
+var exportGen = 0, exportBusy = false; // WAV loop export: generation token + single-flight
 var lastYtLoopAt = 0;
 
 /* ---------- Sample-data loading control (管理画面「設定」10) ----------
@@ -4043,6 +4060,229 @@
 }).catch(function(){ /* CORS等で読めない場合は通常のaudio再生のまま */ });
 }
 
+
+/* ---------- WAV loop export (v1) ----------
+   Exports the SAVED loop interval [a, b] of a local / permitted
+   audio song as 16-bit PCM WAV at source speed 1.00x, whatever the
+   practice speed is. YouTube audio is never extracted: YouTube
+   songs get a disabled button with an explanation. No fade, no
+   sidecar, no checksum in v1.
+   Sample-rate policy (deterministic): a reused waBuffer keeps its
+   decoded rate; a private decode requests waCtx.sampleRate when a
+   playback context exists, otherwise 44100 Hz. The WAV header
+   always carries the actual decoded AudioBuffer.sampleRate, which
+   is not claimed to be the original file's native rate.
+   Race safety: exportGen is incremented in loadSong and at export
+   start; a stale generation (including switch away and back)
+   prevents both the download and any success UI. Cleanup runs in
+   finally on every path. Source buffers, loop definitions and
+   playback state are never mutated. */
+function wavPcm16Sample(x){
+if (typeof x !== "number" || isNaN(x)) return 0;
+var s = x < -1? -1: (x > 1? 1: x);
+return s < 0? Math.round(s * 0x8000): Math.round(s * 0x7FFF);
+}
+function sanitizeFilenamePart(v, fallback){
+var t = String(v == null? "": v).replace(/[\/\\:*?"<>|\u0000-\u001f\u007f]/g, " ").replace(/\s+/g, " ").trim().replace(/^\.+/, "").trim();
+return t || fallback;
+}
+function exportWavFilename(song, sec){
+var base = sanitizeFilenamePart(song && song.title, "song") + "_" +
+sanitizeFilenamePart(sec && sec.name, "loop") + "_" +
+Number(sec.a).toFixed(2) + "-" + Number(sec.b).toFixed(2);
+if (base.length > 76) base = base.slice(0, 76).replace(/[\s.]+$/, "");
+return (base || "loop") + ".wav";
+}
+/* Validate interval + RIFF limits and compute exact frame range.
+   Returns {ok:true,...} or {ok:false, reason:"invalid"|"riff"}. */
+function wavExportPlan(buffer, a, b){
+if (!buffer || typeof a !== "number" || typeof b !== "number" ||
+!isFinite(a) || !isFinite(b) || a < 0 || b <= a) return { ok:false, reason:"invalid" };
+var rate = buffer.sampleRate, channels = buffer.numberOfChannels;
+if (!rate || !channels || !buffer.length) return { ok:false, reason:"invalid" };
+var start = Math.round(a * rate), end = Math.round(b * rate);
+start = Math.max(0, Math.min(start, buffer.length));
+end = Math.max(0, Math.min(end, buffer.length));
+if (end <= start) return { ok:false, reason:"invalid" };
+var frames = end - start;
+var dataBytes = frames * channels * 2;
+if (36 + dataBytes > 4294967295) return { ok:false, reason:"riff" };
+return { ok:true, start:start, end:end, frames:frames, channels:channels,
+rate:rate, dataBytes:dataBytes, totalBytes:44 + dataBytes };
+}
+function wavHeaderBytes(plan){
+var buf = new ArrayBuffer(44), dv = new DataView(buf);
+function tag(off, str){ for (var i = 0; i < 4; i++) dv.setUint8(off + i, str.charCodeAt(i)); }
+tag(0, "RIFF"); dv.setUint32(4, 36 + plan.dataBytes, true);
+tag(8, "WAVE"); tag(12, "fmt ");
+dv.setUint32(16, 16, true); dv.setUint16(20, 1, true);
+dv.setUint16(22, plan.channels, true); dv.setUint32(24, plan.rate, true);
+dv.setUint32(28, plan.rate * plan.channels * 2, true);
+dv.setUint16(32, plan.channels * 2, true); dv.setUint16(34, 16, true);
+tag(36, "data"); dv.setUint32(40, plan.dataBytes, true);
+return new Uint8Array(buf);
+}
+/* Chunked encode (1-second blocks, yielding between chunks so the
+   UI stays responsive and the generation can be re-checked).
+   Chunking bounds the temporary working set; the retained Blob
+   parts still sum to the complete output size. Returns a Blob, or
+   null when the generation went stale mid-encode. */
+function encodeWavPcm16(buffer, plan, isCurrent){
+var parts = [wavHeaderBytes(plan)];
+var chans = [];
+for (var c = 0; c < plan.channels; c++) chans.push(buffer.getChannelData(c).subarray(plan.start, plan.end));
+var chunkFrames = Math.max(1, Math.round(plan.rate));
+var pos = 0;
+function step(){
+if (!isCurrent()) return Promise.resolve(null);
+if (pos >= plan.frames) return Promise.resolve(new Blob(parts, { type:"audio/wav" }));
+var n = Math.min(chunkFrames, plan.frames - pos);
+var out = new Uint8Array(n * plan.channels * 2);
+var dv = new DataView(out.buffer);
+var o = 0;
+for (var i = 0; i < n; i++){
+for (var ch = 0; ch < plan.channels; ch++){
+dv.setInt16(o, wavPcm16Sample(chans[ch][pos + i]), true); o += 2;
+}
+}
+parts.push(out); pos += n;
+return new Promise(function(res){ setTimeout(res, 0); }).then(step);
+}
+return step();
+}
+function privateDecodeRate(){ return (waCtx && waCtx.sampleRate)? waCtx.sampleRate: 44100; }
+function decodeAudioPrivate(arrayBuffer){
+if (!AC) return Promise.reject(new Error("no AudioContext"));
+var ctx = null;
+try { ctx = new AC({ sampleRate: privateDecodeRate() }); }
+catch(e){ ctx = new AC(); }
+var copy = arrayBuffer.slice(0); // decodeAudioData detaches its input
+return ctx.decodeAudioData(copy).then(function(decoded){
+if (ctx.close) ctx.close().catch(function(){});
+return decoded;
+}, function(err){
+if (ctx.close) ctx.close().catch(function(){});
+throw err;
+});
+}
+function localAudioGetP(songId){
+return new Promise(function(res){ localAudioGet(songId, function(blob){ res(blob || null); }); });
+}
+/* Acquire a decoded buffer for the captured song only.
+   Result: {ok:true, buffer, owned} | {ok:false, reason}. */
+function getExportBuffer(captured, isCurrent){
+if (captured.type === "youtube") return Promise.resolve({ ok:false, reason:"youtube" });
+if (waBuffer && waSongId === captured.songId &&
+currentSong === captured.songRef && mode === "audio"){
+return Promise.resolve({ ok:true, buffer:waBuffer, owned:false });
+}
+function decodeFrom(blobOrUrl){
+var p = (typeof Blob !== "undefined" && blobOrUrl instanceof Blob)?
+blobOrUrl.arrayBuffer():
+fetch(blobOrUrl).then(function(r){ if (!r.ok) throw new Error("fetch " + r.status); return r.arrayBuffer(); });
+return p.then(function(ab){
+if (!isCurrent()) return { ok:false, reason:"aborted" };
+return decodeAudioPrivate(ab).then(function(decoded){
+if (!isCurrent()) return { ok:false, reason:"aborted" };
+return { ok:true, buffer:decoded, owned:true };
+});
+});
+}
+if (captured.type === "local"){
+return localAudioGetP(captured.songId).then(function(blob){
+if (!isCurrent()) return { ok:false, reason:"aborted" };
+if (blob) return decodeFrom(blob);
+if (captured.playUrl) return decodeFrom(captured.playUrl);
+return { ok:false, reason:"missing" };
+});
+}
+var url = captured.playUrl || captured.url;
+if (!url) return Promise.resolve({ ok:false, reason:"fetch" });
+return decodeFrom(url);
+}
+function askExportConfirm(msg){
+return new Promise(function(resolve){
+var ov = document.createElement("div");
+ov.className = "confirm-overlay";
+ov.innerHTML = '<div class="confirm-card" role="alertdialog" aria-modal="true">' +
+'<p class="confirm-msg"></p><div class="confirm-actions">' +
+'<button class="btn export-confirm-cancel" type="button">キャンセル</button>' +
+'<button class="btn confirm-ok export-confirm-ok" type="button">書き出す</button></div></div>';
+ov.querySelector(".confirm-msg").textContent = msg;
+document.body.appendChild(ov);
+var done = false;
+function finish(v){
+if (done) return; done = true;
+document.removeEventListener("keydown", onKey, true);
+ov.remove(); resolve(v);
+}
+function onKey(e){ if (e.key === "Escape") finish(false); }
+document.addEventListener("keydown", onKey, true);
+ov.querySelector(".export-confirm-ok").addEventListener("click", function(){ finish(true); });
+ov.querySelector(".export-confirm-cancel").addEventListener("click", function(){ finish(false); });
+ov.addEventListener("click", function(e){ if (e.target === ov) finish(false); });
+ov.querySelector(".export-confirm-cancel").focus();
+});
+}
+function exportLoopWav(song, sec, btn){
+if (exportBusy) return Promise.resolve(false);
+if (!song || !sec) return Promise.resolve(false);
+exportBusy = true;
+var myGen = ++exportGen;
+function isCurrent(){ return myGen === exportGen; }
+var captured = { songRef:song, songId:song.id, type:song.type,
+title:song.title, playUrl:song.playUrl || null, url:song.url || null };
+var saved = { id:sec.id, name:sec.name, a:sec.a, b:sec.b };
+var ownedBuffer = null, objectUrl = null;
+var btnLabel = btn? btn.textContent: null;
+if (btn){ btn.disabled = true; btn.textContent = "書き出し中…"; }
+function failToast(reason){
+if (!isCurrent()) return;
+if (reason === "youtube") toast("YouTubeの音源は書き出せません。ループ設定だけ共有できます");
+else if (reason === "missing") toast("ローカル音源ファイルが見つかりません。再追加してください");
+else if (reason === "invalid") toast("ループ区間が正しくないため書き出せません");
+else if (reason === "riff") toast("書き出しサイズが上限を超えるため書き出せません");
+else if (reason === "fetch" || reason === "decode") toast("この音源はブラウザから取得できないため書き出せません。MP3をダウンロードしてローカル追加してください");
+else if (reason !== "aborted") toast("WAVの書き出しに失敗しました");
+}
+return getExportBuffer(captured, isCurrent).then(function(got){
+if (!isCurrent() || !got.ok){ failToast(got.reason); return false; }
+if (got.owned) ownedBuffer = got.buffer;
+var plan = wavExportPlan(got.buffer, saved.a, saved.b);
+if (!plan.ok){ failToast(plan.reason); return false; }
+var proceed = Promise.resolve(true);
+if (plan.totalBytes > 10 * 1024 * 1024){
+var mb = (plan.totalBytes / (1024 * 1024)).toFixed(1);
+proceed = askExportConfirm("書き出しファイルは約" + mb + "MBになります。続けますか？");
+}
+return proceed.then(function(yes){
+if (!yes || !isCurrent()) return false;
+return encodeWavPcm16(got.buffer, plan, isCurrent).then(function(blob){
+if (!blob || !isCurrent()) return false;
+objectUrl = URL.createObjectURL(blob);
+var a = document.createElement("a");
+a.href = objectUrl;
+a.download = exportWavFilename(captured, saved);
+document.body.appendChild(a); a.click();
+setTimeout(function(){ a.remove(); }, 2000);
+if (!isCurrent()) return false;
+toast("WAVを書き出しました（元の速度 1.00×）");
+return true;
+});
+});
+}).catch(function(err){
+failToast(err && err.__exportReason? err.__exportReason: "error");
+return false;
+}).then(function(result){
+/* finally-equivalent cleanup on every path */
+ownedBuffer = null;
+if (objectUrl){ var u = objectUrl; objectUrl = null; setTimeout(function(){ URL.revokeObjectURL(u); }, 2000); }
+exportBusy = false;
+if (btn && btn.isConnected){ btn.disabled = false; if (btnLabel != null) btn.textContent = btnLabel; }
+return result;
+});
+}
+
 /* ---------- Player abstraction ---------- */
 function getTime(){
 try{
@@ -4472,6 +4712,7 @@
 hideYtError(); hideAudioError(); clearAudioWatchdog();
 clearYtLoadWatchdog(); ytStalled = false; ytLoadRetries = 0;
 editingLoopId = null; loopEditDraft = null;
+exportGen++; // any in-flight WAV export is now stale
 waTeardown(); rulerKey = "";
 clearAB(false);
 stampTime = null; updateStampView();
@@ -6146,9 +6387,15 @@
 '<input type="hidden" class="edit-speed" value="' + curSpeedVal.toFixed(2) + '">' +
 '</div>' +
 '<div class="edit-setpick"><button class="btn edit-setpick-btn" type="button">ループセットを選択</button><span class="edit-setpick-summary">' + loopSetTagsHtml(sec) + '</span></div>' +
+'<div class="edit-export"><button class="btn edit-export-wav" type="button"' + (currentSong && currentSong.type === "youtube"? ' disabled': '') + '>ループ音源を書き出す（WAV）</button>' +
+(currentSong && currentSong.type === "youtube"?
+'<p class="edit-export-note">YouTubeの音源は書き出せません。ループ設定だけ共有できます</p>':
+'<p class="edit-export-note">書き出しは保存済みの区間を、練習速度に関係なく元の速度（1.00×）で書き出します</p>') +
+'</div>' +
 '<div class="edit-actions"><button class="btn primary edit-save" type="button">保存する</button><button class="btn edit-cancel" type="button">キャンセル</button></div>';
 item.appendChild(editDiv);
 editDiv.querySelector(".edit-setpick-btn").addEventListener("click", function(){ openLoopSetPopup(currentSong.id, sec.id); });
+editDiv.querySelector(".edit-export-wav").addEventListener("click", function(ev){ exportLoopWav(currentSong, sec, ev.currentTarget); });
 function syncDraftFromInputs(){
 if (!loopEditDraft || loopEditDraft.id !== sec.id) return;
 /* The name input / note textarea exist only after their text in
```
