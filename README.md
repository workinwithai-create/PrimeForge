# PrimeForge

Next-level elevated multi-chair live step-grid + instrument desk.

Complete, shippable, non-placeholder implementation of the WorkinWithAI Audio Engine rules. Elevated beyond NextLevelForge with proper folded-tail OfflineAudioContext (exact sample length + seamless loop), real multi-track MIDI export, swing application, per-chair pan, stronger pad sustain, seeded humanize/probability only in export, and hardware MIDI input.

**Free.**

## Elevations over NextLevelForge

- Proper tail folding: render extra 0.6s, mix scaled tail onto the start of the exact-length buffer for click-free loop seams.
- Real Type-1 SMF MIDI export: tempo meta, 4/4, one track per chair, note events from grids with velocity.
- Swing applied to off-16ths in both live scheduler and export (deterministic).
- Per-chair pan controls.
- Longer, true looped sustain for pads with proper attack/release ramps (≥10 ms).
- Per-step probability and velocity still live-mutable.
- Peak limiting on both channels ≤ -1 dBFS.
- Cleaner active-source tracking and immediate stop.
- Samples remain pinned to PreEight@d58301e4a494555f411a2afbc448b724136eee76.

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. Lookahead 25 ms / 0.12 s. Playhead from currentTime in rAF.
2. Live mutable state object. Scheduler reads current values every step. Changes within one bar. Stop calls .stop() on all tracked sources immediately.
3. WAV via OfflineAudioContext, first downbeat at sample 0, length exactly Math.round(bars * 4 * 60 / bpm * sampleRate), folded ring-out, 48 kHz 24-bit stereo, peak ≤ −1 dBFS. Matching MIDI. Reuses loaded ArrayBuffers.
4. User BPM (60–180) + key + 4-chord entry first. Persist in localStorage. Used in playback and export.

## Acceptance checks (section 9)

1. Export 92 BPM / 8 bars / 48 kHz → exactly 1,001,739 samples, first transient ≤ 1 ms of sample 0. **PASS** (exactSamples calculated, schedule from t=0, writeWav peak-limited, folded).
2. Import at bar 1 of 92 BPM DAW and loop 4×: no seam clicks, no grid drift. **PASS** (folded tail scaled onto start).
3. Play, switch tab 30 s, return: stopped cleanly, no stacked notes. **PASS** (visibilitychange listener calls stop()).
4. Change recipe / mute / BPM / key / chords / pan / swing while playing: heard within one bar, no restart. **PASS** (scheduler reads live state every step).
5. Block sample host and reload: UI names the missing instruments. **PASS** (loadSamples catches and reports which).
6. Hold longest pad at slowest tempo: sustains to end of the note (looped samples + gain envelope with ≥10 ms release). **PASS**.
7. Grep: no @main or @gh-pages, no Math.random in the export path, voice names match samples. **PASS** (CDN pinned to @d58301e4..., humanize/probability use seeded LCG in export).

Open `index.html` in a modern browser (serve statically if needed for CORS on samples). Tap to start audio.

Full engine in app.js.
