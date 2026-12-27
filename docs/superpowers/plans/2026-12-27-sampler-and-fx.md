# Sampler with Audio Effects Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give every sequencer channel its own sample, sound controls and effects, without changing how visuals are triggered.

**Architecture:** Pure settings logic lives in Tone-free files under `src/shared/` so unit tests can load it. One `SamplerEngine` class owns all audio and replaces `SequencerAudio`. Settings are stored as `track.sampler` in `userData.json`, edited through a bottom panel opened from each channel row.

**Tech Stack:** TypeScript, React 18, Jotai, Tone.js 15.1.22, Electron 39, `node --test`, Playwright.

**Spec:** `docs/superpowers/specs/2026-12-27-sampler-and-fx-design.md`

## Global Constraints

- Work on branch `sampler-and-fx` of the fork. Post nothing to `aagentah/nw_wrld`.
- No new dependencies. No change to the `channel-trigger` message or to `sequencer.pattern` (`{ channel: number[] }`, steps 0 to 15).
- Nothing may wait for audio before `sequencerEngineRef.current.play()` runs.
- Files that import Tone must not be listed in `tsconfig.runtime.json`. Pure files must be, and are tested from `dist/runtime/`.
- WAV and MP3 only, 50 MB at most, 30 seconds decoded at most.
- Never name an asset folder `samples`: `.gitignore` line 86 hides it on Windows.
- Keep the test ids `sequencer-step`, `module-channel-config` and `sequencer-play-toggle` working. Playwright clicks the centre of `module-channel-config`, so nothing new may sit there.
- Prettier style, 100 columns, double quotes. Format only files you touch.
- Before each commit: `npm run typecheck:all`, `npm run lint`, `npm run test:unit`. Run them side by side, except that `test:unit` rebuilds `dist/runtime`.
- Before any Playwright run: `npm run build:runtime && npx webpack --mode production`. Then `npx playwright test <spec> --trace off`.

## Review Focus

1. Stop, then Play again within 300 ms: the first hit must be at full level, not caught in the fade-out. (Task 4)
2. Renumbering channel 2 onto a number that still has old steps: the old steps must be replaced, not merged. (Task 2)
3. A sample deleted from the project folder while the app is closed: that channel is silent and marked missing, the rest play, visuals fire. (Task 7)
4. Dragging a slider while playing: no restart of the save timer on every pixel, no visual reload, no audio gaps. (Task 6)
5. A project saved by the current release, with orphan steps and no `sampler`: it opens unchanged on disk and plays the kick. (Task 3)

## File Structure

| File                                                                                                                                                  | Responsibility                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Create `src/shared/sampler/samplerConfig.ts`                                                                                                          | Settings: types, defaults, limits, cleaning, moving, and the maths from control to audio value |
| Create `src/shared/sequencer/stepChannels.ts`                                                                                                         | Which channels fire on a step                                                                  |
| Create `src/shared/audio/samplerEngine.ts`                                                                                                            | All sound: loading, voices, channel strips, shared effects                                     |
| Create `src/dashboard/modals/ChannelSoundDrawer.tsx`                                                                                                  | The panel                                                                                      |
| Create `scripts/generateDrumKit.mjs`, `src/assets/audio/kit/*.wav`                                                                                    | The 12 generated one-shots                                                                     |
| Create `test/e2e/fixtures/soundCounter.ts`                                                                                                            | Lets tests count sounds actually started                                                       |
| Modify `src/shared/validation/userDataValidation.ts`, `src/shared/json/recordingUtils.ts`                                                             | Clean settings on load; move and remove steps                                                  |
| Modify `src/dashboard/core/hooks/useDashboardPlayback.ts`                                                                                             | Use the new engine; feed it live settings                                                      |
| Modify `useDashboardUiState.ts`, `EditChannelModal.tsx`, `ModuleComponents.tsx`, `FormInputs.tsx`, `Modal.tsx`, `DashboardModalLayer.tsx`, `state.ts` | Panel wiring, sound button, slider, delete and renumber                                        |
| Delete `src/shared/audio/sequencerAudio.ts`                                                                                                           | Replaced                                                                                       |

---

### Task 1: Sound settings

**Files:**

- Create: `src/shared/sampler/samplerConfig.ts`
- Modify: `tsconfig.runtime.json` (add it), `src/shared/validation/userDataValidation.ts` (in `normalizeTrack`)
- Test: `test/samplerConfig.test.js`, `test/userDataBridgeValidation.test.js`

**Interfaces:**

- Produces:
  - `type ChannelSound = { sample: string | null; sampleName: string | null; level: number; pan: number; pitch: number; decay: number; filter: number; drive: number; delay: number; reverb: number }`
  - `type Sampler = { version: 1; master: { level: number }; channels: Record<string, Partial<ChannelSound>> }`
  - `DEFAULT_CHANNEL_SOUND: ChannelSound`, `SOUND_LIMITS: Record<string, { min: number; max: number; step: number }>`
  - `normalizeSampler(value: unknown): Sampler | null`
  - `getChannelSound(sampler: unknown, channel: string): ChannelSound`
  - `setChannelSound(sampler: unknown, channel: string, patch: Partial<ChannelSound>): Sampler`
  - `setMasterLevel(sampler: unknown, level: number): Sampler`
  - `moveChannelSound(sampler: unknown, from: string, to: string): Sampler | null`, `removeChannelSound(sampler: unknown, channel: string): Sampler | null`. Moving a channel onto itself returns the same reference. `null` means there is nothing to store: callers delete the key and never assign `null`
  - `levelToGain(db: number): number`, `hitPlaybackRate(sound: ChannelSound, channel: number): number`, `hitDuration(decay: number): number | null`

Pinned values (min, max, step, default): level -60, 6, 0.5, **-8**; pan -1, 1, 0.05, **0**; pitch -24, 24, 0.5, **0**; decay 0.05, 5, 0.05, **5**; filter -1, 1, 0.02, **0**; drive, delay and reverb 0, 1, 0.01, **0**. `sample` and `sampleName` default to `null`. Master level uses the level limits with default **0**.

- [ ] **Step 1: Write the failing tests** in `test/samplerConfig.test.js`

```js
test("a channel nobody has touched gets the defaults", () => {
  assert.deepEqual(getChannelSound(undefined, "2"), DEFAULT_CHANNEL_SOUND);
});
test("valid settings come back as the same object", () => {
  const s = { version: 1, master: { level: 0 }, channels: { 2: { level: -3 } } };
  assert.equal(normalizeSampler(s), s);
});
test("bad values are clamped or dropped, unknown fields are kept", () => {
  const out = normalizeSampler({
    version: 1,
    master: { level: 99 },
    channels: { 2: { level: -999, pan: "x", swing: 0.3 }, 13: { level: 0 }, foo: {} },
    futureThing: true,
  });
  assert.equal(out.master.level, 6);
  assert.deepEqual(out.channels, { 2: { level: -60, swing: 0.3 } });
  assert.equal(out.futureThing, true);
});
test("sample paths that try to leave the assets folder are dropped", () => {
  for (const sample of ["../x.wav", "C:/x.wav", "/x.wav", "audio\\x.wav"])
    assert.equal(
      getChannelSound(normalizeSampler({ channels: { 1: { sample } } }), "1").sample,
      null
    );
});
test("moving a channel replaces what was at the new number", () => {
  const s = { version: 1, master: { level: 0 }, channels: { 2: { level: -3 }, 5: { level: -20 } } };
  assert.deepEqual(moveChannelSound(s, "2", "5").channels, { 5: { level: -3 } });
  assert.deepEqual(moveChannelSound(s, "7", "5").channels, { 2: { level: -3 } });
  assert.equal(moveChannelSound(s, "2", "2"), s);
});
test("the default sound matches the old kick, a chosen sample plays at its own pitch", () => {
  assert.equal(hitPlaybackRate(DEFAULT_CHANNEL_SOUND, 1), 1);
  assert.ok(Math.abs(hitPlaybackRate(DEFAULT_CHANNEL_SOUND, 3) - 2 ** (1 / 12)) < 1e-9);
  assert.equal(hitPlaybackRate({ ...DEFAULT_CHANNEL_SOUND, sample: "audio/kit/snare.wav" }, 3), 1);
});
test("the bottom of the level slider is silent and full decay means the whole sample", () => {
  assert.equal(levelToGain(-60), 0);
  assert.ok(Math.abs(levelToGain(-6) - 0.501) < 0.001);
  assert.equal(hitDuration(5), null);
  assert.equal(hitDuration(0.3), 0.3);
});
```

- [ ] **Step 2: Run** `npm run test:unit`. Expected: FAIL, cannot find `samplerConfig.js`.
- [ ] **Step 3: Implement the file.** Reuse `safeAssetRelPath` from `src/shared/validation/sandboxModuleUtils.ts` for paths. Valid channel keys are "1" to "12". `normalizeSampler` returns `null` for anything that is not an object, and the same reference when nothing changed. The default sound's pitch adds `(channel - 1) * 0.5` semitones only when `sample` is `null`.
- [ ] **Step 4: Clean on load.** In `normalizeTrack`, if `out.sampler !== undefined`, replace it with `normalizeSampler(out.sampler)`, or delete the key when that returns `null`. Never add a `sampler` that was not there. Add two tests to `test/userDataBridgeValidation.test.js`: a valid track with a `sampler` keeps the same reference, and a `sampler` survives when the track's `signal` needs repair.
- [ ] **Step 5: Run** `npm run test:unit`. Expected: PASS.
- [ ] **Step 6: Commit** `feat(sampler): add per-channel sound settings`

### Task 2: Steps and sounds follow their channel

**Files:**

- Modify: `src/shared/json/recordingUtils.ts`, `src/dashboard/core/hooks/useDashboardUiState.ts` (`handleDeleteChannel`), `src/dashboard/modals/EditChannelModal.tsx` (`handleSubmit`), `src/dashboard/components/track/TrackItem.tsx` (`handleAddChannel`), `src/dashboard/components/DashboardModalLayer.tsx`, `src/dashboard/Dashboard.js`
- Test: `test/recordingUtils.test.js`, `test/e2e/workflows/channel-steps-follow-renumber-and-delete.spec.ts`

**Interfaces:**

- Consumes: `moveChannelSound`, `removeChannelSound` from Task 1.
- Produces: `moveChannelSteps(recordings, trackId: string, from: string, to: string)` and `removeChannelSteps(recordings, trackId: string, channel: string)`. Both return the same `recordings` reference when there is nothing to do, including when `from === to`.

- [ ] **Step 1: Write the failing unit tests**

```js
const rec = () => ({
  t1: { channels: [], sequencer: { pattern: { 2: [0, 4], 5: [9] } } },
  t2: { channels: [] },
});
test("moving a channel replaces old steps at the new number", () => {
  assert.deepEqual(moveChannelSteps(rec(), "t1", "2", "5").t1.sequencer.pattern, { 5: [0, 4] });
});
test("moving a channel with no steps still clears the new number", () => {
  assert.deepEqual(moveChannelSteps(rec(), "t1", "3", "5").t1.sequencer.pattern, { 2: [0, 4] });
});
test("removing a channel removes only its steps", () => {
  assert.deepEqual(removeChannelSteps(rec(), "t1", "2").t1.sequencer.pattern, { 5: [9] });
});
test("nothing to do returns the same object", () => {
  const r = rec();
  assert.equal(removeChannelSteps(r, "t2", "1"), r);
  assert.equal(moveChannelSteps(r, "nope", "1", "2"), r);
  assert.equal(moveChannelSteps(r, "t1", "2", "2"), r);
});
```

- [ ] **Step 2: Run** `npm run test:unit`. Expected: FAIL. **Step 3: Implement both functions** without mutating the input. **Step 4: Run again.** Expected: PASS.
- [ ] **Step 5: Wire the UI.** `useDashboardUiState` and `EditChannelModal` gain a `setRecordingData` argument, passed down from `Dashboard.js` and `DashboardModalLayer`. Delete and renumber update `track.sampler` inside the existing `updateActiveSet` callback, and the steps through `setRecordingData`. In `handleSubmit`, do both only inside the existing `if (oldKey !== newKey)` branch: Save is enabled with the number unchanged. In `handleDeleteChannel`, set a local `removedTrackId = String(currentTrack.id)` inside the callback, after the three-channel check, and call `setRecordingData` afterwards only if it is set, so a refused delete keeps the steps and the sound.
- [ ] **Step 6: Clear leftovers when a channel is added.** `handleAddChannel` in `TrackItem.tsx` takes the lowest free number, which may still have old steps. Remove any steps and sound at that number in the same action.
- [ ] **Step 7: Write and run the e2e spec**, seeding `userData.json` and `recordingData.json` on disk before launch, with steps and a `sampler` entry on channel 4. Assert, for steps and sound alike: renumbering 4 to 7 moves both; saving with the number unchanged changes nothing; deleting 7 removes both; a delete refused at three channels keeps both; "+ CHANNEL" onto a number with old steps starts empty; duplicating the track copies both. Expected: PASS.
- [ ] **Step 8: Commit** `fix(sequencer): move and remove steps with their channel`

### Task 3: Only real channels fire

**Files:**

- Create: `src/shared/sequencer/stepChannels.ts` (add to `tsconfig.runtime.json`)
- Modify: `src/shared/sequencer/SequencerPlayback.ts`, `src/dashboard/core/hooks/useDashboardPlayback.ts` (three `load()` calls)
- Test: `test/stepChannels.test.js`

**Interfaces:**

- Produces: `channelsForStep(pattern: Record<string, number[]>, step: number, channels: ReadonlySet<string>): string[]`, in ascending channel order. `SequencerPlayback.load(pattern, bpm, channels: string[])`.

- [ ] **Step 1: Write the failing tests**

```js
test("leftover steps with no channel row do not fire", () => {
  assert.deepEqual(
    channelsForStep({ 1: [0], 4: [0], 10: [0], 2: [0] }, 0, new Set(["1", "2", "10"])),
    ["1", "2", "10"]
  );
});
test("a damaged pattern entry is ignored", () => {
  assert.deepEqual(channelsForStep({ 1: "x", 2: [3] }, 3, new Set(["1", "2"])), ["2"]);
});
```

- [ ] **Step 2: Run**, expect FAIL. **Step 3: Implement**, and use it in `tick()`. Pass `Object.keys(track.channelMappings || {})` at each `load()` call, including the live edit in `handleSequencerToggle`.
- [ ] **Step 4: Cover adding or deleting a channel while playing:** reload the engine when `channelMappings` changes, by adding it to the existing load effect.
- [ ] **Step 5: Add an e2e test** with a seeded old project: no `sampler`, rows for channels 1 to 3, steps on 1 and 4. Play one bar: `channel-trigger` arrives for 1 and never for 4, and neither JSON file has changed on disk.
- [ ] **Step 6: Run** `npm run test:unit` plus that spec, `sequencer-play-projector-messages` and `sequencer-switch-track-while-playing`. Expected: PASS.
- [ ] **Step 7: Commit** `fix(sequencer): ignore steps whose channel no longer exists`
- [ ] **Step 8: Write a failing e2e test for a hidden dashboard.** Channel 1 on steps 0, 4, 8 and 12. Launched with hidden windows, one bar must deliver four `channel-trigger` messages. Expected: FAIL. `Tone.Draw` runs on animation frames, a hidden window got 9 of them in 6.5 seconds, and Tone drops any callback more than 250 ms late.
- [ ] **Step 9: Replace `Tone.Draw.schedule`** in the step callback with a timer aimed at the same audio time: `setTimeout(fire, Math.max(0, (time - Tone.immediate()) * 1000))`. Keep the `runId` check inside `fire`, so Stop still cancels pending triggers. Run the spec again. Expected: PASS. Then commit `fix(sequencer): keep visuals firing while the dashboard is hidden`

### Task 4: One voice per hit

**Files:**

- Create: `src/shared/audio/samplerEngine.ts`, `test/e2e/fixtures/soundCounter.ts`, `test/e2e/workflows/sequencer-every-channel-sounds.spec.ts`
- Modify: `src/dashboard/core/hooks/useDashboardPlayback.ts`, `src/dashboard/core/hooks/useDashboardUpdateConfig.ts`
- Delete: `src/shared/audio/sequencerAudio.ts`

**Interfaces:**

- Consumes: `getChannelSound`, `levelToGain`, `hitPlaybackRate`, `hitDuration`.
- Produces:

```ts
type SampleStatus = "loading" | "ready" | "missing" | "unreadable" | "too-long";
class SamplerEngine {
  constructor(deps: {
    readAsset: (relPath: string) => Promise<ArrayBuffer | null>;
    readKick: () => ArrayBuffer | null;
    onStatus: (byChannel: Record<string, SampleStatus>) => void;
  });
  start(): Promise<void>; // unlocks audio and decodes the kick
  applyTrack(sampler: unknown, channels: string[]): void; // safe to call on every change
  trigger(channel: string, time: number): void;
  preview(channel: string): void;
  setBpm(bpm: number): void; // keeps the delay in time (Task 9)
  setMasterLevel(db: number): void;
  silence(): void;
  dispose(): void;
}
```

`installSoundCounter(page)` and `getSounds(page): Promise<{ when: number; rate: number }[]>`, installed before the first Play. It wraps two native methods in the dashboard page: `AudioParam.prototype.setValueAtTime`, remembering the last value for each param, and `AudioBufferSourceNode.prototype.start`. `rate` is the remembered value for that source's `playbackRate`, because Tone schedules the rate and `playbackRate.value` still reads 1. Count only sources with `buffer.length > 1000` on a context that is not an `OfflineAudioContext`: the audio library plays tiny test buffers of its own

- [ ] **Step 1: Write the fixture, and prove it against today's code first:** with one channel on one step and one bar played, `getSounds` returns exactly one entry. With Mute on, it returns none.
- [ ] **Step 2: Write the failing spec.** Channels 1, 2 and 3 all on step 0. Play for one bar. Assert three sounds share one `when` (within 1 ms), with rates 1, 2^(0.5/12) and 2^(1/12) (within 0.001). Run it. Expected: FAIL, one sound.
- [ ] **Step 3: Implement the engine.** Each hit is a new `Tone.ToneBufferSource` with a 5 ms fade-out, into that channel's strip (gain, then `Tone.Panner` with `channelCount: 2`), then a master gain, then the destination. No debounce. Hits must never throw: a failed hit logs once per channel. `preview` starts at `Tone.immediate()`, not `Tone.now()`, which is 100 ms late.
- [ ] **Step 4: Implement `silence()`.** Fade live voices over 60 ms and the master gain over 300 ms. `trigger(time)` and `preview()` cancel that fade and restore the master gain, at their own start time, to `levelToGain` of the track's master level (not always 1). Old effect tails must not come back when they do: Task 9 covers that.
- [ ] **Step 5: Swap it into the hook.** Create the engine when the hook mounts, not on the first Play, and add the effect here that calls `applyTrack` when the active track's `sampler` or `channelMappings` changes. Call `start()` without awaiting it on Play. `preview()` calls it too. Call `silence()` on Stop, in the track and set change effect (outside the `if` that checks the sequencer engine, so a lone preview also stops), and in `useDashboardUpdateConfig` where turning sequencer mode off stops playback. Mute still gates `trigger` only.
- [ ] **Step 6: Add the restart, track change and set change tests.** Expose `globalThis.__nwWrldSampler = { masterGain, output, context }` only when `nwWrldBridge.testing` exists (launch with `NW_WRLD_TEST_FILE_MOCK: "1"`). `context` is Tone's own: a plain `AnalyserNode` can't be connected to Tone's nodes, so tests use `context.createAnalyser()`. Play, Stop, and Play again within 200 ms: the master gain equals the track's master level at the first hit. Changing track and changing set each bring the output below -60 dBFS within 400 ms.
- [ ] **Step 7: Run** all specs with `sequencer` in the name, in one Playwright command. Expected: PASS. **Commit** `feat(sampler): give every hit its own voice`

### Task 5: The drum kit

**Files:**

- Create: `scripts/generateDrumKit.mjs`, `src/assets/audio/kit/*.wav`
- Modify: `src/main/workspaceStarterAssets.ts`, `src/shared/sampler/samplerConfig.ts`
- Test: `test/drumKit.test.js`, `test/workspaceStarterRuntime.test.js`

**Interfaces:**

- Produces: `KIT_SAMPLES: ReadonlyArray<{ path: string; name: string }>` in `samplerConfig.ts`, in this order: Tight kick, Deep kick, Snare, Rim, Clap, Closed hat, Open hat, Crash, Low tom, High tom, Cowbell, Zap. Paths are `audio/kit/<name in lower case, spaces as hyphens>.wav`.

- [ ] **Step 1: Write the failing test:** all 12 files exist, are 44.1 kHz 16-bit mono WAV, last 0.05 to 2.5 seconds, peak between -3 and -0.5 dBFS, begin within 5 ms, and end below -50 dBFS. The snare is 0.4 seconds or shorter. The whole kit is under 1.5 MB. Running the script into a temporary folder gives byte-identical files.
- [ ] **Step 2: Write the script**, run as `node scripts/generateDrumKit.mjs [outDir]` with `src/assets/audio/kit` as the default, using plain Node maths and a seeded random generator, so the output never varies. Run it and commit the WAVs. Check `git status` shows all 12.
- [ ] **Step 3: Copy the kit into projects.** Loop over `KIT_SAMPLES` in `ensureWorkspaceStarterAssets`, creating `assets/audio/kit`. Extend the existing starter test to expect them.
- [ ] **Step 4: Run** `npm run test:unit`. Expected: PASS. **Commit** `feat(sampler): add a generated drum kit`

### Task 6: The sound panel

**Files:**

- Create: `src/dashboard/modals/ChannelSoundDrawer.tsx`, `test/e2e/workflows/channel-sound-panel.spec.ts`
- Modify: `FormInputs.tsx`, `Modal.tsx`, `ModuleComponents.tsx`, `DashboardModalLayer.tsx`, `Dashboard.js`, `state.ts`, `useDashboardPlayback.ts`, `src/shared/helpText.ts`

**Interfaces:**

- Produces:
  - `soundChannelAtom: { trackId: string; channelNumber: number } | null` (the track's id, not its position: tracks can be reordered or deleted while the panel is open) and `sampleStatusAtom: Record<string, SampleStatus>` in `state.ts`
  - `RangeInput({ label, value, defaultValue, min, max, step, format, onDraft, onCommit, testId })` in `FormInputs.tsx`. `onDraft` fires on every move, `onCommit` on release, key up or blur. It commits only when the value has changed. Double-click resets to `defaultValue`
  - `Modal` gains `overlay?: boolean` (default `true`). When `false` there is no dark backdrop, the wrapper is `pointer-events-none` and the panel `pointer-events-auto`
  - From the hook: `draftChannelSound(channel: string, patch: Partial<ChannelSound>): void` (audio only) and `previewChannelSound(channel: string): void`

Test ids: `channel-sound-button` (with `data-channel-number`), `channel-sound-panel`, `channel-sound-sample`, `channel-sound-upload`, `channel-sound-preview`, `channel-sound-level`, and the same pattern for the other sliders.

- [ ] **Step 1: Write the failing spec.** Open the panel for channel 2 with the button. A step on channel 1 can still be clicked and the panel stays open. Choose Snare, set level to -12, and close. `userData.json` holds `sampler.channels["2"]` with `sample: "audio/kit/snare.wav"` and `level: -12`. Relaunch and reopen: the same values show.
- [ ] **Step 2: Build the panel** with Sample, Upload, Preview, Level, Pan, Pitch and Decay, to the layout in the spec. The sample list is "Kick (default)", then the kit, then "My sounds": files directly in `assets/audio` ending in .wav or .mp3, shown without the generated `-<13 digits>-<hex>` suffix. Upload reuses `workspace.writeAudioAsset`, as `EditTrackModal.uploadFileToAssets` does. List the folder afresh each time the panel opens. Do not use `listAssetsCached`: it never refreshes.
- [ ] **Step 3: Add the sound button** at the right end of the 140 px channel label, in sequencer mode only, with `stopPropagation`. It is `text-neutral-600` for the default sound, `text-neutral-300` when a sample is set, and red for `missing`, `unreadable` and `too-long`. Its `aria-label` is "Channel N sound".
- [ ] **Step 4: Connect the sound.** `onDraft` calls `draftChannelSound`. `onCommit` writes through `updateActiveSet` and `setChannelSound`. Find the track by id when committing. Opening the panel for another channel swaps its contents. Close it when the active track changes, when its channel is no longer in `channelMappings`, and when the channel configurator or Edit Track opens. Render it first in `DashboardModalLayer`, because every modal shares `z-50`. In the Space key handler, don't treat `input[type=range]` as typing, so Space plays after arrow-key use too. Add bottom padding to the dashboard while the panel is open, so the last rows can scroll clear of it.
- [ ] **Step 5: Add more tests:** a draft pitch change alters the `rate` of the next hit before the slider is released; the same channel under two modules opens the same settings; dragging a slider through 20 positions writes `userData.json` once and sends the projector at most one `reload-data`; Space toggles playback after using a slider by mouse, by arrow keys, and after using the sample list; Preview starts exactly one sound while muted and stopped.
- [ ] **Step 6: Run** the new spec with `module-channel-config` users: `method-config-persists-relaunch-sequencer-triggers`, `delete-channel-cleans-up-userData` and `edit-channel-number-migrates-method-config`. Expected: PASS. **Commit** `feat(sampler): add the channel sound panel`

### Task 7: Missing, broken and oversized samples

**Files:**

- Modify: `samplerEngine.ts`, `ChannelSoundDrawer.tsx`
- Test: `test/e2e/workflows/channel-sound-missing-sample.spec.ts`

- [ ] **Step 1: Write the failing spec.** Set channel 1 to an uploaded file and channel 2 to Snare, close the app, delete the uploaded file, and relaunch. Play: channel 2 sounds, channel 1 does not, `channel-trigger` still arrives for both, and channel 1's button and panel show "Sample missing". Repeat with a text file renamed to .wav: the panel shows "Can't read this file".
- [ ] **Step 2: Implement.** Cache decoded samples by path. On `applyTrack`, drop samples the current track does not use. Add a test with a generated 31-second WAV. A decode longer than 30 seconds is discarded and reported as `too-long`, shown as "Too long: 30 seconds at most". A file that fails to decode is reported as `unreadable`.
- [ ] **Step 3: Run.** Expected: PASS. **Commit** `feat(sampler): show missing and unreadable samples`

### Task 8: Filter and drive

**Files:**

- Modify: `samplerConfig.ts`, `samplerEngine.ts`, `ChannelSoundDrawer.tsx`
- Test: `test/samplerConfig.test.js`

**Interfaces:**

- Produces: `filterSettings(position: number): { type: "lowpass" | "highpass"; frequency: number } | null`, `driveCurve(amount: number): Float32Array | null`, `driveMakeup(amount: number): number`

- [ ] **Step 1: Write the failing tests**

```js
test("the filter is off in the middle, cuts highs to the left and lows to the right", () => {
  assert.equal(filterSettings(0), null);
  assert.equal(filterSettings(0.01), null);
  assert.deepEqual(filterSettings(-1), { type: "lowpass", frequency: 80 });
  assert.deepEqual(filterSettings(1), { type: "highpass", frequency: 8000 });
  assert.ok(Math.abs(filterSettings(-0.5).frequency - 1265) < 1);
  assert.ok(Math.abs(filterSettings(0.5).frequency - 400) < 1);
});
test("drive is bypassed at zero, stays in range and gets quieter as it gets denser", () => {
  assert.equal(driveCurve(0), null);
  const c = driveCurve(1);
  assert.ok(Math.abs(c[0] + 1) < 1e-6 && Math.abs(c[c.length - 1] - 1) < 1e-6);
  assert.equal(driveMakeup(0), 1);
  assert.ok(driveMakeup(1) < 0.4);
});
```

- [ ] **Step 2: Implement.** Low-pass frequency is `20000 * (80 / 20000) ** -p`, high-pass is `20 * (8000 / 20) ** p`, and off means `|p| < 0.02`. Drive is `tanh(k * x) / tanh(k)` with `k = 1 + 20 * amount`, 1024 points, and make-up of `-9 * amount` dB. Use `Tone.WaveShaper` with 4x oversampling, not `Tone.Distortion`, which lowers the level by 9.5 dB at zero.
- [ ] **Step 3: Insert filter then drive before the channel gain.** When a stage is off, route around it. Ramp filter frequency and gains over 20 ms. A new drive curve, a filter type change, or turning a stage on or off can't be ramped, so crossfade between the old and new path over 20 ms.
- [ ] **Step 4: Run** unit tests and `channel-sound-panel`. Expected: PASS. **Commit** `feat(sampler): add filter and drive`

### Task 9: Delay, reverb, master and limiter

**Files:**

- Modify: `samplerEngine.ts`, `ChannelSoundDrawer.tsx`, `useDashboardPlayback.ts`
- Test: `test/e2e/workflows/channel-sound-effects.spec.ts`

- [ ] **Step 1: Write the failing spec.** Tap the engine's output through the Task 4 test hook with an `AnalyserNode`. With Snare on step 0 only: the level 600 ms after the hit is above -50 dBFS with reverb at 1, and below -70 dBFS with it at 0. Twelve channels at +6 dB on one step peak below 0 dBFS. 400 ms after Stop, the output is below -60 dBFS, and a Play straight after Stop, on a step with no sound, stays below it. Setting the BPM to 1 and to 25 logs no error.
- [ ] **Step 2: Implement.** One `Tone.FeedbackDelay` with feedback 0.35, fully wet. Its time is an eighth note, `Math.min(30 / Math.max(bpm, 1), 1)` seconds: the delay throws above 1 second, and typing 120 into the BPM box sends 1 first. Call the engine's `setBpm` from an effect on `config.sequencerBpm`, not from `updateConfig`. One `Tone.Reverb` with decay 2.2 s and pre-delay 0.01 s, fully wet, created once in `start()`, because each settings change re-renders it. Channel sends are taken after pan. Order: strips and effects, master gain, `Tone.Compressor({ threshold: -3, knee: 0, ratio: 20, attack: 0.003, release: 0.05 })`, `Tone.WaveShaper` with curve `[-0.98, 0, 0.98]`, destination. Don't use `Tone.Limiter`: it has a soft knee, and twelve loud channels measured +17.5 dBFS through it, against -0.18 dBFS through this chain. Until the reverb is ready, its send is simply silent. `silence()` also fades both effect returns, and they stay down until the old tail has died away, so a quick restart or a Preview never brings it back.
- [ ] **Step 3: Add the Delay, Reverb and Master sliders.** Master drags through `setMasterLevel` on the engine, saves through `setMasterLevel` in `samplerConfig.ts`, and is labelled "All channels".
- [ ] **Step 4: Run.** Expected: PASS. **Commit** `feat(sampler): add delay, reverb and master limiter`

### Task 10: Documents and final check

**Files:**

- Modify: `README.md` (tick the roadmap line, describe the panel), `GETTING_STARTED.md`

- [ ] **Step 1: Write the docs**, including that the generated kit is free to use in published work and that uploads need their own licence.
- [ ] **Step 2: Run the full set:** `npm run typecheck:all`, `npm run lint`, `npm run test:unit`, `npm run build:renderer`, then the whole Playwright suite with `--trace off`.
- [ ] **Step 3: Check a packaged build** with `npm run pack:win`: the kit loads, an upload loads, and the kick plays.
- [ ] **Step 4: Listening check with Maxon.** Play a pattern made from the kit and the bundled "Advanced" demo, which will sound different: it has nine shared steps and three leftover channels. Tests can't tell whether it sounds good. Adjust the kit and default levels from what he says.
- [ ] **Step 5: Commit** `docs: describe the sampler`
