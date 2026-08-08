# Repository Guidelines

**Gesture Recognition Test** is a standalone, single-file browser prototype for testing real-time hand
gesture recognition with Google MediaPipe Tasks Vision, and the avatar-swap state changes a real
integration would drive from those gestures. See `README.md` for setup, gesture list, and tuning constants.

## Architecture

Everything lives in one file, `index.html` — no build step, no package manager, no framework. This is
intentional: the point of the prototype is to isolate gesture-detection behavior from any app/framework
concerns, and to stay trivially diffable when tuning detection constants.

### Detection pipeline

`initGestureTracking()` loads the MediaPipe WASM runtime via `FilesetResolver.forVisionTasks`, then
`createRecognizer()` builds a `GestureRecognizer` in `VIDEO` running mode, trying `delegate: "GPU"` first
and falling back to `"CPU"` if that throws. `predictLoop()` runs on `requestAnimationFrame`, calling
`recognizeForVideo()` with a strictly monotonically increasing timestamp (guarded against `performance.now()`
producing a duplicate/lower value across two rAF ticks).

### Confidence + debounce

Raw per-frame classifications are noisy — a single frame's top category can flicker between visually similar
gestures. `handleGestureResult()` applies two filters before committing a swap:

1. **`MIN_CONFIDENCE`** — the top candidate's score must clear this before it's considered at all.
2. **`STABILITY_FRAMES`** — the same gesture must win `MIN_CONFIDENCE` for this many *consecutive* frames
   (tracked in `pendingGesture`/`pendingCount`) before `updateMockAvatar()` is actually called.

Any frame where the top candidate changes, drops out of `MOCK_AVATARS`, or falls below `MIN_CONFIDENCE`
resets the pending counter. This is the core logic worth testing/tuning here — see `README.md`'s Accuracy
Tuning table for what each constant does.

### Error handling

Two separate layers, because MediaPipe can fail at two separate times:

- **Init-time** (`initGestureTracking`'s try/catch) — secure-context check, `getUserMedia` failures
  (permission denied/not found/in use), and model/WASM load failures are all caught and surfaced in the
  status badge with a Retry button.
- **Per-frame** (`predictLoop`'s try/catch around `recognizeForVideo`) — the recognizer can throw *after* a
  successful init (a WASM trap was observed under a GPU/shared-image edge case during headless testing).
  `consecutiveErrors` counts these; after `MAX_CONSECUTIVE_ERRORS` the loop pauses itself and surfaces a
  Retry-able error instead of silently stalling forever with a stale "active" status. Retry
  (`initGestureTracking`) fully tears down the old recognizer/stream before rebuilding, so it recovers
  cleanly from this state too.

### Rendering / debug feedback

`drawLandmarks()` draws the recognizer's hand landmarks onto a `<canvas>` overlaid on the (CSS-mirrored)
`<video>`, using `DrawingUtils` + `GestureRecognizer.HAND_CONNECTIONS` from the same MediaPipe bundle — this
gives visual confirmation that hand tracking is working even when no gesture clears the confidence/stability
bar. `renderCandidates()` and `trackFps()` feed the debug panel (top-3 candidate scores, FPS, stability
meter) so detection quality is observable, not just inferred from whether the avatar swapped.

### Lifecycle

The rAF loop is paused on `visibilitychange` (tab hidden) and resumed when visible again; camera tracks and
the recognizer are released in `cleanup()` on `pagehide`. There is no cleanup-on-navigation concern beyond
that, since this is a single static page.

### Avatar swap (mock)

`MOCK_AVATARS` maps a MediaPipe gesture category name to a fake `agent_*` ID, label, and CSS class.
`updateMockAvatar()` is the single function that mutates the "kiosk" panel — both the real detection path
(`handleGestureResult`) and the manual override buttons (`wireManualOverrides`) call it, so the swap UI/state
can be exercised with or without a working camera.

## Getting Started

See `README.md` — serve the directory locally (`npx serve .`) and open it in a browser; `file://` will not
work because `getUserMedia` requires a secure context.

## Coding Style

Vanilla JS ES modules, no framework, no build tooling — keep it that way. Tunable constants belong at the
top of the `<script type="module">` block, not scattered through the functions that use them.

## Configuration

None — no `.env`, no API key. The only external dependencies are two CDN fetches at load time
(`cdn.jsdelivr.net` for the MediaPipe WASM bundle, `storage.googleapis.com` for the gesture model); both
must be reachable for the prototype to run.
