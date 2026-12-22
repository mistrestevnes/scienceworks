# scienceworks handover (public sims repo)

Public site scienceworks.xyz (CC BY-NC-SA 4.0). Static HTML, no build. Never put quiz answers, keys, tokens or student data here: the repo is public.

## Layout
- Root `index.html`: card list, one `<a class="card" href="/<folder>/">` per sim (first card is a "folder-name" template).
- One folder per sim with `index.html` (and `preview.png`): lunar-lander, parabolic-target-practice, fnet-ma, ke-wall-smasher (+ `/phone/` landscape-only), forces-and-dot-diagrams, ion-shooter, free-fall-tracker, mass-and-weight.
- free-fall-tracker and parabolic-target-practice share `aerolab.css`.

## Deploy
Cloudflare Pages project "scienceworks-site" builds from GitHub `main`; push to main = live. Each sim has its own folder, so one can change without touching the others. Work on a `claude/` branch; push to main only when Joseph says "deploy" (or "now" for non-risky fixes). Check the Cloudflare checks after.

## Working rules (Joseph's)
- Read the shared notes (Claude Doc "ScienceWorks website shared notes", and `claude/sync-notes.md` + `claude/class-live-handover.md` in class-live) before work and before deploying.
- Build nothing until "go". Numbered questions only. Do only what is asked: no unasked features, instructions or hint text.
- Double-check in a real browser before saying done (3 sizes 980x599, 1366x599, 900x500 only for big changes). Say honestly if a solution would not work for a real class.
- Any message for another project goes in a code block.

## Sim UI rules
- Opens straight into the activity (no info page for new sims). No Google fonts or outside CDNs.
- Compact UI: number boxes hug digits, game-size controls, fits one screen with no scroll; nothing interactive in the bottom 60px; no sim borders.
- Labels normal size, black/white, never outlined. Pictures never stretched. Objects click-drag and fall. The same element behaves the same across sims. Paused sims desaturated 50%.
- FBD arrows start at the object center; only same-direction forces stack. Colors: Fg green, normal orange, applied blue, friction red.
- No answer keys inside sims.

## Class Live integration
- Each sim has `<meta name="classlive-states" content="a,b,c">`, a `classlive-events` JSON `commands` object, and handles `window` message `{classliveCommand:"name"}`.
- Command names start with the state name; stateless commands (freeze, ff-on) show in every state.
- Sims report work-complete and classlive-events. Protocol: `docs/sim-events.md` in class-live.
- Command lists are confirmed only in Elevator Slime (not in this repo); older sims still lack them.

## Other sims (kept elsewhere, not in this repo)
Elevator Slime, Mass vs Weight Graphing, Density and Fall Time, Gravity Cubes, Lunar Orbit Insertion, Kinetic and GP Energy, Motion Grapher (motiongrapher.pages.dev), Earth Tunnel, Sim Layout Editor. Mac source of truth: Desktop "Physics Lessons/", one folder per sim, version in file name.

## Open
- Universal gravitation sim awaits "go".
- Info-page/Class Live triggers not yet applied to old sims.
- Lunar lander break-time plan parked.

Notes may be stale; verify before relying on them.
