# Gesture Recognition Test

A standalone, single-file prototype for testing real-time hand gesture recognition with **Google MediaPipe
Tasks Vision**, and for testing avatar-swap state changes driven by those gestures. It runs entirely in the
browser — no build step, no backend, no API key of any kind. Use it to validate camera access,
gesture-detection tuning, and swap logic before wiring a real avatar/agent-swap integration to it.

## Getting Started

Camera access requires a [secure context](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts)
— opening `index.html` directly as a `file://` URL will fail. Serve it over `localhost` instead:

```bash
npx serve .
# or: python3 -m http.server 8080
```

Then open the printed `http://localhost:...` URL and allow camera access when prompted.

## What It Tests

- **Camera access** — permission prompts, secure-context requirements, and camera-in-use/not-found errors
  are surfaced in the status badge with a Retry button, instead of failing silently.
- **Gesture detection logic** — the debug panel shows live FPS, the top-3 gesture candidates with confidence
  scores each frame, and a "stability" meter for the gesture currently being debounced.
- **Avatar-swap state changes** — the mock kiosk panel swaps `agent_*` IDs the same way a real integration
  would react to a gesture event. The **Manual Override** buttons trigger the exact same swap function
  directly, so you can test the swap UI/state independent of whether gesture detection is working.

## Supported Gestures

| Gesture             | Swaps To                          |
| -------------------- | ---------------------------------- |
| Victory / Peace (✌️) | `agent_vtuber_01` — VTuber Clerk   |
| Open Palm (🖐️)       | `agent_classic_01` — Classic Clerk |
| Thumbs Up (👍)        | `agent_mecha_01` — Cyber Robot     |

These come from MediaPipe's bundled `gesture_recognizer.task` model, which recognizes a fixed set of
categories (`None`, `Closed_Fist`, `Open_Palm`, `Pointing_Up`, `Thumb_Down`, `Thumb_Up`, `Victory`,
`ILoveYou`). Only three are wired to a mock avatar here; add more entries to `MOCK_AVATARS` in `index.html`
to use the rest.

## Accuracy Tuning

All detection tunables live at the top of the `<script type="module">` block in `index.html`:

| Constant                                                                | Purpose                                                                                     |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `MIN_CONFIDENCE`                                                        | Minimum classifier score (0–1) before a gesture is even considered. Raise to cut false positives, lower if real gestures aren't registering. |
| `STABILITY_FRAMES`                                                      | Consecutive frames the same gesture must win before the avatar swaps. Prevents single-frame misreads and flicker between two similar gestures (e.g. `Victory` vs `Pointing_Up`). Raise for stricter, slower swaps; lower for snappier response. |
| `HAND_DETECTION_CONFIDENCE` / `HAND_PRESENCE_CONFIDENCE` / `TRACKING_CONFIDENCE` | Passed straight to `GestureRecognizer` — controls how confidently a hand must be found/tracked before gesture classification even runs. |
| `CAMERA_CONSTRAINTS`                                                    | `getUserMedia` resolution request. Higher resolution can improve accuracy at the cost of CPU/GPU load. |

Watch the debug panel's candidate list while testing — if the correct gesture is consistently in the top 3
but below `MIN_CONFIDENCE`, that's a lighting/framing/threshold problem, not a detection failure.

## Notes on the Implementation

- **MediaPipe version is pinned** (`@mediapipe/tasks-vision@1.0.1`), not `@latest` — the CDN module path
  changed between major versions (`wasm/vision_bundle.js` → `vision_bundle.mjs` at package root), so
  tracking `@latest` can silently break the import. Bump the pin deliberately and re-verify both the
  bundle and `FilesetResolver` wasm paths resolve on jsDelivr before upgrading.
- **GPU delegate with CPU fallback** — `GestureRecognizer` is created with `delegate: "GPU"` first; if that
  throws (some browser/OS/driver combos don't support it), it retries with `delegate: "CPU"`.
- **Per-frame errors are guarded too, not just init** — `recognizeForVideo()` can throw *after* a successful
  init (observed as a WASM trap under a GPU/shared-image edge case during headless testing). The predict
  loop catches this per frame; after 5 consecutive failures it stops and surfaces a Retry-able error instead
  of silently stalling with a stale "active" status.
- **Hand landmarks are drawn on an overlay canvas** (toggle in the debug panel) so you can visually confirm
  tracking quality even when a gesture isn't classified confidently enough to trigger a swap.
- **The render loop pauses when the tab is hidden** (`visibilitychange`) and camera tracks / the recognizer
  are released on `pagehide`, so leaving this open in a background tab doesn't burn CPU or hold the camera.
- **Manual override buttons** call the same `updateMockAvatar()` used by the real detection path, so the
  swap UI can be exercised without a camera at all.

## Troubleshooting

- **"Camera requires HTTPS or localhost"** — you opened the file directly; serve it locally (see Getting
  Started).
- **"Camera permission denied"** — check the browser's site permissions (padlock icon) and retry.
- **"Camera is already in use by another application"** — close other apps/tabs holding the webcam.
- **Model never loads / stuck on "Loading MediaPipe model..."** — check the browser console for a network
  error reaching the jsDelivr CDN or `storage.googleapis.com`; both must be reachable.
- **Gestures detected but avatar never swaps** — check the debug panel's stability meter; it resets whenever
  the top candidate changes or drops below `MIN_CONFIDENCE`, so a shaky hand can keep resetting it before it
  fills. Hold the gesture steadier, or lower `STABILITY_FRAMES` / `MIN_CONFIDENCE` for testing.
- **"Gesture model stopped responding"** — the recognizer hit repeated runtime errors and stopped itself;
  click Retry to tear down and reinitialize it.
