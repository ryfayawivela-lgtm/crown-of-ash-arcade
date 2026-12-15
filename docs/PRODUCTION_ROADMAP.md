# Production Roadmap

## Phase 0 — Repository and engine audit
- Confirm exact Godot version required by upstream.
- Verify Git LFS objects are available in the fork.
- Open and run the unmodified template.
- Map player, enemy, combat, animation, level, UI, and save systems.
- Identify third-party plugins and their licenses.
- Record a known-good baseline before edits.

**Exit gate:** original template runs locally without new errors and project structure is documented.

## Phase 1 — Browser deployment foundation
- Select a Godot 4 version compatible with the template.
- Install matching Web export templates in CI.
- Add and validate a Web export preset.
- Configure a lightweight HTML shell and responsive canvas.
- Disable Web threading unless hosting provides required cross-origin isolation headers.
- Add GitHub Actions to export/deploy only after a successful build.
- Test Chromium and Firefox; test mobile touch behavior separately.

**Exit gate:** reproducible playable browser build deploys from the project branch, with no blank canvas, missing assets, or fatal console errors.

## Phase 2 — CROWN OF ASH identity
- Rename project metadata and title/menu presentation.
- Create original logo, UI theme, palette, and typography rules.
- Replace template placeholder content in a controlled order.
- Preserve upstream attribution and license notices.
- Create an asset manifest with source, license, and attribution for every imported asset.

**Exit gate:** game is visually identifiable as CROWN OF ASH and all retained third-party assets are credited.

## Phase 3 — Vertical slice combat
- Complete the Ashen Vanguard.
- Tune movement, lane depth, attack timing, hitboxes, hit-stop, knockback, and recovery.
- Implement readable enemy telegraphs and hit reactions.
- Add three enemy archetypes and encounter sequencing.
- Build the Oathbreaker Warden boss with two distinct phases.
- Add health/resource/potion HUD, rewards, XP, and completion state.

**Exit gate:** one stage can be completed from start to finish and is fun in repeated playtests.

## Phase 4 — Painted art and audio
- Create character turnaround and animation requirements.
- Produce consistent hand-painted character sprites/animations.
- Paint the Fallen Bastion environment and foreground layers.
- Create original combat, ambience, UI, and boss audio.
- Optimize texture sizes, atlases, audio formats, and browser memory use.

**Exit gate:** no placeholder art in the vertical slice; visual readability and performance pass review.

## Phase 5 — Progression and content expansion
- Add equipment slots and item data.
- Add class skill progression.
- Add loot and reward balancing.
- Add additional stages and enemy variants only after the core loop is stable.

## Phase 6 — Release preparation
- Browser compatibility and accessibility checks.
- Keyboard/controller/touch QA.
- Save/load testing and recovery behavior.
- Performance and loading-time optimization.
- Credits, screenshots, trailer, itch.io page, and release notes.
- Publish only builds that pass the release checklist.

## Automation policy
AI may generate implementation drafts, data, placeholder art, tests, and documentation. Every code change must be reviewed against the existing Godot architecture and tested in-engine. AI-generated output is not verified until build and gameplay checks pass.
