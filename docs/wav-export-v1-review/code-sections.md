# WAV Export v1 — Code Sections (result file, line-numbered)

### CSS export row (result index.html L316-L325)

```js
316: .loop-edit .edit-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:2px}
317: .loop-edit .edit-actions .btn{flex:1}
318: .loop-edit .edit-actions .btn.primary{flex:1.2}
319: .loop-edit .edit-export{display:flex;flex-direction:column;gap:6px}
320: .loop-edit .edit-export .btn{width:100%;min-height:3rem}
321: .loop-edit .edit-export-note{margin:0;font-size:.8rem;color:var(--ink2);line-height:1.5}
322: 
323: /* Library */
324: .library{margin-bottom:18px}
325: .song-list{display:flex;flex-direction:column;gap:8px}
```
### PAIRS JA/EN (result index.html L2369-L2386)

```js
2369: /* Japanese phrase -> English phrase, for every literal the page
2370:    renders (static HTML text, placeholders, aria-labels, toasts…). */
2371: var PAIRS = [
2372: ["ループ音源を書き出す（WAV）", "Export loop audio (WAV)"],
2373: ["書き出しは保存済みの区間を、練習速度に関係なく元の速度（1.00×）で書き出します", "Exports the saved interval at original speed (1.00×), regardless of practice speed"],
2374: ["YouTubeの音源は書き出せません。ループ設定だけ共有できます", "YouTube audio can't be exported. Only the loop settings can be shared."],
2375: ["この音源はブラウザから取得できないため書き出せません。MP3をダウンロードしてローカル追加してください", "This audio can't be fetched by the browser, so it can't be exported. Download the MP3 and add it locally."],
2376: ["ローカル音源ファイルが見つかりません。再追加してください", "Local audio file not found. Please add it again."],
2377: ["ループ区間が正しくないため書き出せません", "The loop interval is invalid, so it can't be exported."],
2378: ["書き出しサイズが上限を超えるため書き出せません", "The export is too large to write as a WAV file."],
2379: ["WAVの書き出しに失敗しました", "Failed to export the WAV file."],
2380: ["WAVを書き出しました（元の速度 1.00×）", "Exported WAV (original speed 1.00×)"],
2381: ["書き出し中…", "Exporting…"],
2382: ["書き出しファイルは約", "The export file will be about "],
2383: ["MBになります。続けますか？", " MB. Continue?"],
2384: ["書き出す", "Export"],
2385: ["設定：各種設定と使い方・解説です。", "Settings and how-to guide"],
2386: ["例：Hotel California Eagles", "e.g. Hotel California — Eagles"],
```
### Generation/single-flight globals (result index.html L3507-L3512)

```js
3507: var AC = window.AudioContext || window.webkitAudioContext || null;
3508: var waCtx = null, waBuffer = null, waSrc = null, waGain = null;
3509: var waStartCtx = 0, waStartOff = 0, waPlaying = false, waSongId = null, waDur = 0, seamless = false;
3510: var exportGen = 0, exportBusy = false; // WAV loop export: generation token + single-flight
3511: var lastYtLoopAt = 0;
3512: 
```
### Export implementation complete: PCM, filename, plan/RIFF, header, encode, private decode, buffer acquisition, confirm, entry/orchestrator/cleanup (result index.html L4060-L4290)

```js
4060: }).catch(function(){ /* CORS等で読めない場合は通常のaudio再生のまま */ });
4061: }
4062: 
4063: 
4064: /* ---------- WAV loop export (v1) ----------
4065:    Exports the SAVED loop interval [a, b] of a local / permitted
4066:    audio song as 16-bit PCM WAV at source speed 1.00x, whatever the
4067:    practice speed is. YouTube audio is never extracted: YouTube
4068:    songs get a disabled button with an explanation. No fade, no
4069:    sidecar, no checksum in v1.
4070:    Sample-rate policy (deterministic): a reused waBuffer keeps its
4071:    decoded rate; a private decode requests waCtx.sampleRate when a
4072:    playback context exists, otherwise 44100 Hz. The WAV header
4073:    always carries the actual decoded AudioBuffer.sampleRate, which
4074:    is not claimed to be the original file's native rate.
4075:    Race safety: exportGen is incremented in loadSong and at export
4076:    start; a stale generation (including switch away and back)
4077:    prevents both the download and any success UI. Cleanup runs in
4078:    finally on every path. Source buffers, loop definitions and
4079:    playback state are never mutated. */
4080: function wavPcm16Sample(x){
4081: if (typeof x !== "number" || isNaN(x)) return 0;
4082: var s = x < -1? -1: (x > 1? 1: x);
4083: return s < 0? Math.round(s * 0x8000): Math.round(s * 0x7FFF);
4084: }
4085: function sanitizeFilenamePart(v, fallback){
4086: var t = String(v == null? "": v).replace(/[\/\\:*?"<>|\u0000-\u001f\u007f]/g, " ").replace(/\s+/g, " ").trim().replace(/^\.+/, "").trim();
4087: return t || fallback;
4088: }
4089: function exportWavFilename(song, sec){
4090: var base = sanitizeFilenamePart(song && song.title, "song") + "_" +
4091: sanitizeFilenamePart(sec && sec.name, "loop") + "_" +
4092: Number(sec.a).toFixed(2) + "-" + Number(sec.b).toFixed(2);
4093: if (base.length > 76) base = base.slice(0, 76).replace(/[\s.]+$/, "");
4094: return (base || "loop") + ".wav";
4095: }
4096: /* Validate interval + RIFF limits and compute exact frame range.
4097:    Returns {ok:true,...} or {ok:false, reason:"invalid"|"riff"}. */
4098: function wavExportPlan(buffer, a, b){
4099: if (!buffer || typeof a !== "number" || typeof b !== "number" ||
4100: !isFinite(a) || !isFinite(b) || a < 0 || b <= a) return { ok:false, reason:"invalid" };
4101: var rate = buffer.sampleRate, channels = buffer.numberOfChannels;
4102: if (!rate || !channels || !buffer.length) return { ok:false, reason:"invalid" };
4103: var start = Math.round(a * rate), end = Math.round(b * rate);
4104: start = Math.max(0, Math.min(start, buffer.length));
4105: end = Math.max(0, Math.min(end, buffer.length));
4106: if (end <= start) return { ok:false, reason:"invalid" };
4107: var frames = end - start;
4108: var dataBytes = frames * channels * 2;
4109: if (36 + dataBytes > 4294967295) return { ok:false, reason:"riff" };
4110: return { ok:true, start:start, end:end, frames:frames, channels:channels,
4111: rate:rate, dataBytes:dataBytes, totalBytes:44 + dataBytes };
4112: }
4113: function wavHeaderBytes(plan){
4114: var buf = new ArrayBuffer(44), dv = new DataView(buf);
4115: function tag(off, str){ for (var i = 0; i < 4; i++) dv.setUint8(off + i, str.charCodeAt(i)); }
4116: tag(0, "RIFF"); dv.setUint32(4, 36 + plan.dataBytes, true);
4117: tag(8, "WAVE"); tag(12, "fmt ");
4118: dv.setUint32(16, 16, true); dv.setUint16(20, 1, true);
4119: dv.setUint16(22, plan.channels, true); dv.setUint32(24, plan.rate, true);
4120: dv.setUint32(28, plan.rate * plan.channels * 2, true);
4121: dv.setUint16(32, plan.channels * 2, true); dv.setUint16(34, 16, true);
4122: tag(36, "data"); dv.setUint32(40, plan.dataBytes, true);
4123: return new Uint8Array(buf);
4124: }
4125: /* Chunked encode (1-second blocks, yielding between chunks so the
4126:    UI stays responsive and the generation can be re-checked).
4127:    Chunking bounds the temporary working set; the retained Blob
4128:    parts still sum to the complete output size. Returns a Blob, or
4129:    null when the generation went stale mid-encode. */
4130: function encodeWavPcm16(buffer, plan, isCurrent){
4131: var parts = [wavHeaderBytes(plan)];
4132: var chans = [];
4133: for (var c = 0; c < plan.channels; c++) chans.push(buffer.getChannelData(c).subarray(plan.start, plan.end));
4134: var chunkFrames = Math.max(1, Math.round(plan.rate));
4135: var pos = 0;
4136: function step(){
4137: if (!isCurrent()) return Promise.resolve(null);
4138: if (pos >= plan.frames) return Promise.resolve(new Blob(parts, { type:"audio/wav" }));
4139: var n = Math.min(chunkFrames, plan.frames - pos);
4140: var out = new Uint8Array(n * plan.channels * 2);
4141: var dv = new DataView(out.buffer);
4142: var o = 0;
4143: for (var i = 0; i < n; i++){
4144: for (var ch = 0; ch < plan.channels; ch++){
4145: dv.setInt16(o, wavPcm16Sample(chans[ch][pos + i]), true); o += 2;
4146: }
4147: }
4148: parts.push(out); pos += n;
4149: return new Promise(function(res){ setTimeout(res, 0); }).then(step);
4150: }
4151: return step();
4152: }
4153: function privateDecodeRate(){ return (waCtx && waCtx.sampleRate)? waCtx.sampleRate: 44100; }
4154: function decodeAudioPrivate(arrayBuffer){
4155: if (!AC) return Promise.reject(new Error("no AudioContext"));
4156: var ctx = null;
4157: try { ctx = new AC({ sampleRate: privateDecodeRate() }); }
4158: catch(e){ ctx = new AC(); }
4159: var copy = arrayBuffer.slice(0); // decodeAudioData detaches its input
4160: return ctx.decodeAudioData(copy).then(function(decoded){
4161: if (ctx.close) ctx.close().catch(function(){});
4162: return decoded;
4163: }, function(err){
4164: if (ctx.close) ctx.close().catch(function(){});
4165: throw err;
4166: });
4167: }
4168: function localAudioGetP(songId){
4169: return new Promise(function(res){ localAudioGet(songId, function(blob){ res(blob || null); }); });
4170: }
4171: /* Acquire a decoded buffer for the captured song only.
4172:    Result: {ok:true, buffer, owned} | {ok:false, reason}. */
4173: function getExportBuffer(captured, isCurrent){
4174: if (captured.type === "youtube") return Promise.resolve({ ok:false, reason:"youtube" });
4175: if (waBuffer && waSongId === captured.songId &&
4176: currentSong === captured.songRef && mode === "audio"){
4177: return Promise.resolve({ ok:true, buffer:waBuffer, owned:false });
4178: }
4179: function decodeFrom(blobOrUrl){
4180: var p = (typeof Blob !== "undefined" && blobOrUrl instanceof Blob)?
4181: blobOrUrl.arrayBuffer():
4182: fetch(blobOrUrl).then(function(r){ if (!r.ok) throw new Error("fetch " + r.status); return r.arrayBuffer(); });
4183: return p.then(function(ab){
4184: if (!isCurrent()) return { ok:false, reason:"aborted" };
4185: return decodeAudioPrivate(ab).then(function(decoded){
4186: if (!isCurrent()) return { ok:false, reason:"aborted" };
4187: return { ok:true, buffer:decoded, owned:true };
4188: });
4189: });
4190: }
4191: if (captured.type === "local"){
4192: return localAudioGetP(captured.songId).then(function(blob){
4193: if (!isCurrent()) return { ok:false, reason:"aborted" };
4194: if (blob) return decodeFrom(blob);
4195: if (captured.playUrl) return decodeFrom(captured.playUrl);
4196: return { ok:false, reason:"missing" };
4197: });
4198: }
4199: var url = captured.playUrl || captured.url;
4200: if (!url) return Promise.resolve({ ok:false, reason:"fetch" });
4201: return decodeFrom(url);
4202: }
4203: function askExportConfirm(msg){
4204: return new Promise(function(resolve){
4205: var ov = document.createElement("div");
4206: ov.className = "confirm-overlay";
4207: ov.innerHTML = '<div class="confirm-card" role="alertdialog" aria-modal="true">' +
4208: '<p class="confirm-msg"></p><div class="confirm-actions">' +
4209: '<button class="btn export-confirm-cancel" type="button">キャンセル</button>' +
4210: '<button class="btn confirm-ok export-confirm-ok" type="button">書き出す</button></div></div>';
4211: ov.querySelector(".confirm-msg").textContent = msg;
4212: document.body.appendChild(ov);
4213: var done = false;
4214: function finish(v){
4215: if (done) return; done = true;
4216: document.removeEventListener("keydown", onKey, true);
4217: ov.remove(); resolve(v);
4218: }
4219: function onKey(e){ if (e.key === "Escape") finish(false); }
4220: document.addEventListener("keydown", onKey, true);
4221: ov.querySelector(".export-confirm-ok").addEventListener("click", function(){ finish(true); });
4222: ov.querySelector(".export-confirm-cancel").addEventListener("click", function(){ finish(false); });
4223: ov.addEventListener("click", function(e){ if (e.target === ov) finish(false); });
4224: ov.querySelector(".export-confirm-cancel").focus();
4225: });
4226: }
4227: function exportLoopWav(song, sec, btn){
4228: if (exportBusy) return Promise.resolve(false);
4229: if (!song || !sec) return Promise.resolve(false);
4230: exportBusy = true;
4231: var myGen = ++exportGen;
4232: function isCurrent(){ return myGen === exportGen; }
4233: var captured = { songRef:song, songId:song.id, type:song.type,
4234: title:song.title, playUrl:song.playUrl || null, url:song.url || null };
4235: var saved = { id:sec.id, name:sec.name, a:sec.a, b:sec.b };
4236: var ownedBuffer = null, objectUrl = null;
4237: var btnLabel = btn? btn.textContent: null;
4238: if (btn){ btn.disabled = true; btn.textContent = "書き出し中…"; }
4239: function failToast(reason){
4240: if (!isCurrent()) return;
4241: if (reason === "youtube") toast("YouTubeの音源は書き出せません。ループ設定だけ共有できます");
4242: else if (reason === "missing") toast("ローカル音源ファイルが見つかりません。再追加してください");
4243: else if (reason === "invalid") toast("ループ区間が正しくないため書き出せません");
4244: else if (reason === "riff") toast("書き出しサイズが上限を超えるため書き出せません");
4245: else if (reason === "fetch" || reason === "decode") toast("この音源はブラウザから取得できないため書き出せません。MP3をダウンロードしてローカル追加してください");
4246: else if (reason !== "aborted") toast("WAVの書き出しに失敗しました");
4247: }
4248: return getExportBuffer(captured, isCurrent).then(function(got){
4249: if (!isCurrent() || !got.ok){ failToast(got.reason); return false; }
4250: if (got.owned) ownedBuffer = got.buffer;
4251: var plan = wavExportPlan(got.buffer, saved.a, saved.b);
4252: if (!plan.ok){ failToast(plan.reason); return false; }
4253: var proceed = Promise.resolve(true);
4254: if (plan.totalBytes > 10 * 1024 * 1024){
4255: var mb = (plan.totalBytes / (1024 * 1024)).toFixed(1);
4256: proceed = askExportConfirm("書き出しファイルは約" + mb + "MBになります。続けますか？");
4257: }
4258: return proceed.then(function(yes){
4259: if (!yes || !isCurrent()) return false;
4260: return encodeWavPcm16(got.buffer, plan, isCurrent).then(function(blob){
4261: if (!blob || !isCurrent()) return false;
4262: objectUrl = URL.createObjectURL(blob);
4263: var a = document.createElement("a");
4264: a.href = objectUrl;
4265: a.download = exportWavFilename(captured, saved);
4266: document.body.appendChild(a); a.click();
4267: setTimeout(function(){ a.remove(); }, 2000);
4268: if (!isCurrent()) return false;
4269: toast("WAVを書き出しました（元の速度 1.00×）");
4270: return true;
4271: });
4272: });
4273: }).catch(function(err){
4274: failToast(err && err.__exportReason? err.__exportReason: "error");
4275: return false;
4276: }).then(function(result){
4277: /* finally-equivalent cleanup on every path */
4278: ownedBuffer = null;
4279: if (objectUrl){ var u = objectUrl; objectUrl = null; setTimeout(function(){ URL.revokeObjectURL(u); }, 2000); }
4280: exportBusy = false;
4281: if (btn && btn.isConnected){ btn.disabled = false; if (btnLabel != null) btn.textContent = btnLabel; }
4282: return result;
4283: });
4284: }
4285: 
4286: /* ---------- Player abstraction ---------- */
4287: function getTime(){
4288: try{
4289: if (waActive()) return waTime();
4290: if (mode === "youtube" && ytPlayer && ytPlayer.getCurrentTime) return ytPlayer.getCurrentTime() || 0;
```
### loadSong generation increment context (result index.html L4705-L4722)

```js
4705: try{ if (autoplay) ytPlayer.loadVideoById(vid); else ytPlayer.cueVideoById(vid);}catch(e){}
4706: armYtLoadWatchdog(vid, autoplay);
4707: }
4708: 
4709: /* ---------- Load a song ---------- */
4710: function loadSong(song, autoplay){
4711: currentSong = song;
4712: hideYtError(); hideAudioError(); clearAudioWatchdog();
4713: clearYtLoadWatchdog(); ytStalled = false; ytLoadRetries = 0;
4714: editingLoopId = null; loopEditDraft = null;
4715: exportGen++; // any in-flight WAV export is now stale
4716: waTeardown(); rulerKey = "";
4717: clearAB(false);
4718: stampTime = null; updateStampView();
4719: $("nowTitle").textContent = dispSongTitle(song.title);
4720: $("nowArtist").textContent = song.artist || "";
4721: setDockTitle(dispSongTitle(song.title), song.artist);
4722: var nowCenterEl = document.querySelector(".now-center"); if (nowCenterEl) nowCenterEl.title = song.artist? dispSongTitle(song.title) + " / " + song.artist: dispSongTitle(song.title);
```
### Loop edit-form UI + handler (result index.html L6380-L6405)

```js
6380: '</div>' +
6381: '<button class="btn primary edit-preview edit-preview-big" type="button">▶ プレビュー再生</button>' +
6382: '<div><label>再生倍率（速度） <span class="edit-speed-val mono">' + curSpeedVal.toFixed(2) + '×</span></label>' +
6383: '<div class="speed-presets-edit">' +
6384: SPEED_PRESETS.map(function(v){ return '<button class="btn edit-speed-preset" type="button" data-v="' + v + '">' + v.toFixed(2) + '×</button>';}).join("") +
6385: '</div>' +
6386: '<div class="fader-row"><span class="fl">25%</span><input type="range" class="edit-speed-fader" min="0.25" max="2" step="0.01" value="' + curSpeedVal + '" aria-label="再生倍率フェーダー（25%から200%）"><span class="fl">200%</span></div>' +
6387: '<input type="hidden" class="edit-speed" value="' + curSpeedVal.toFixed(2) + '">' +
6388: '</div>' +
6389: '<div class="edit-setpick"><button class="btn edit-setpick-btn" type="button">ループセットを選択</button><span class="edit-setpick-summary">' + loopSetTagsHtml(sec) + '</span></div>' +
6390: '<div class="edit-export"><button class="btn edit-export-wav" type="button"' + (currentSong && currentSong.type === "youtube"? ' disabled': '') + '>ループ音源を書き出す（WAV）</button>' +
6391: (currentSong && currentSong.type === "youtube"?
6392: '<p class="edit-export-note">YouTubeの音源は書き出せません。ループ設定だけ共有できます</p>':
6393: '<p class="edit-export-note">書き出しは保存済みの区間を、練習速度に関係なく元の速度（1.00×）で書き出します</p>') +
6394: '</div>' +
6395: '<div class="edit-actions"><button class="btn primary edit-save" type="button">保存する</button><button class="btn edit-cancel" type="button">キャンセル</button></div>';
6396: item.appendChild(editDiv);
6397: editDiv.querySelector(".edit-setpick-btn").addEventListener("click", function(){ openLoopSetPopup(currentSong.id, sec.id); });
6398: editDiv.querySelector(".edit-export-wav").addEventListener("click", function(ev){ exportLoopWav(currentSong, sec, ev.currentTarget); });
6399: function syncDraftFromInputs(){
6400: if (!loopEditDraft || loopEditDraft.id !== sec.id) return;
6401: /* The name input / note textarea exist only after their text in
6402:    the row has been tapped active; until then the draft simply
6403:    keeps the values it started with, so guard both lookups. */
6404: var nameEl = item.querySelector(".edit-name");
6405: if (nameEl) loopEditDraft.name = nameEl.value;
```
