# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project overview

**Frequenzer** is a single-page **Binaural Beat Sequencer** — a browser-based
audio tool that plays binaural beats with amplitude modulation (AM) through a
sequence of preset "steps" (e.g. focus, meditation, sleep, lucid dreaming). The
entire application is the audio engine plus a small UI; there is no build step,
no framework, and no dependencies.

- **Language / stack:** plain HTML + CSS + vanilla JavaScript (ES6+), using the
  Web Audio API.
- **UI language:** German (the `<html lang="de">` and all user-facing strings).
  Keep new user-facing text in German for consistency.
- **Audience / safety:** this is **not a medical product**. The UI carries an
  explicit disclaimer. Do not add medical claims; preserve the existing
  disclaimer (`.warning` in `index.html`).

## Repository layout

The repo is intentionally minimal — essentially one file:

```
index.html      The entire application: markup, styles (<style>), and logic (<script>)
CLAUDE.md       This file
```

There is **no** `package.json`, bundler, test suite, or CI. Everything ships as
a static file.

> **Note:** `index.html` registers a service worker (`navigator.serviceWorker
> .register("service-worker.js")`) and labels itself a "PWA", but
> `service-worker.js` and a web app manifest are **not present** in the repo.
> Registration fails silently. If you implement offline/PWA support, add
> `service-worker.js` (and a manifest) at the repo root.

## Running and testing

There is no build or test command. To run:

- Open `index.html` directly in a browser, **or**
- Serve the folder over HTTP (recommended, and required if you add a working
  service worker, since SW registration needs a secure/localhost origin):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

**Manual testing checklist** (no automated tests exist):
- Audio requires a user gesture — click **▶ Start** to resume the
  `AudioContext`.
- Use **headphones** — binaural beats depend on each ear receiving a different
  frequency (left vs. right oscillator, hard-panned).
- Verify Start/Pause, Stop, Weiter (next), Schritt neu (reset step), and the
  Loop toggle.
- Verify the Lautstärke (volume) and Fade sliders, and that volume changes apply
  live while playing.
- Click a step card in the list to switch the active step.

## Architecture (all inside `index.html`)

### Data model
`steps` is the single source of truth: an array of step objects, each with:

| Field         | Meaning |
|---------------|---------|
| `nr`          | Display number |
| `section`     | Group heading (e.g. "I. Simulation", "IV. Schlaf") |
| `name`        | Step title |
| `beat`        | Target binaural beat frequency in Hz (= `right − left`) |
| `left`/`right`| Carrier frequencies in Hz for the left/right oscillators |
| `durationMin` | Duration in **minutes** |
| `amDepth`     | Amplitude-modulation depth, 0–1 (shown as %) |
| `amFreq`      | Amplitude-modulation frequency in Hz |
| `comment`     | Descriptive text shown on the card |

### Audio engine (`startAudio` / `stopAudio`)
Per step, a fresh `AudioContext` is built with this graph:

- Two sine `OscillatorNode`s (`leftOsc`, `rightOsc`) at `step.left` / `step.right`
  Hz, each through a `StereoPannerNode` hard-panned to `-1` / `+1`, into
  `outputGain`.
- Amplitude modulation is applied to `outputGain.gain` (not as a separate
  multiplier node): a `ConstantSourceNode` supplies the DC offset
  `volume * (1 - depth/2)`, and an `amOsc` sine at `amFreq` through `amScale`
  (`volume * depth/2`) adds the oscillating component. Both connect into
  `outputGain.gain`.
- `outputGain` → `ctx.destination`, with linear fade-in/out ramps over `fadeMs`.
- `stopAudio` ramps gain to 0 over the fade, then stops/closes nodes via
  `setTimeout` after the fade completes.

### State & control flow
- Module-level state: `currentIndex`, `remaining`, `isPlaying`, `loopMode`
  (default **true** — current beat loops endlessly), `volume`, `fadeMs`,
  `audio`, `timer`, `startedAt`, `remainingAtStart`.
- `play()` starts audio and a 250 ms `setInterval` countdown computed from
  wall-clock (`Date.now()`), so timing stays accurate even if the tab throttles
  intervals. On reaching zero it loops (if `loopMode`) or stops.
- `render()` updates the active-step panel, clock, progress bar, and button
  labels; `renderList()` builds the clickable step cards.
- Helpers: `minutesToSeconds()` (accepts comma or dot decimals), `clock()`
  (formats `h:mm:ss` / `mm:ss`), `el()` (= `getElementById`).

## Conventions

- **Single-file, no dependencies.** Keep markup, CSS, and JS inside
  `index.html` unless there's a strong reason to split (e.g. adding a real
  service worker, which must be its own file). Do not introduce a build step,
  framework, or npm dependencies without explicit request.
- **Vanilla DOM + Web Audio.** Match the existing terse, single-line-heavy
  style; reuse the `el()` helper and the existing state/render pattern.
- **German UI strings.** All user-facing text stays in German.
- **Versioning:** there's a visible version label in the header
  (`Version: AM Modulation v6`). Bump it when shipping notable audio/behaviour
  changes.
- **Tuning steps:** to add or change a preset, edit the `steps` array. Keep
  `right - left ≈ beat`, and `amDepth` within `0..1`. The UI re-renders from the
  array automatically — no other code changes needed.
- **Safety:** never remove or weaken the medical disclaimer; default to low
  volume (current default `0.18`, max slider `0.5`).

## Git workflow

- Active development branch for this work: `claude/claude-md-docs-kncaua`.
- Commit with clear, descriptive messages; push with
  `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.
