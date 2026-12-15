# CROWN OF ASH

**A dark-fantasy arcade action RPG**  
Browser-first · Godot 4 · 2D side-scrolling beat-'em-up

CROWN OF ASH is an original dark-fantasy action RPG inspired by the pacing and cooperative arcade feel of classic fantasy beat-'em-ups. It aims to modernize that formula with hand-painted visual direction, readable combat, character progression, equipment, magic, and memorable boss encounters.

> This project uses the open-source Downtown Beatdown Godot template by Quiver as its initial gameplay foundation. The template is being adapted; this repository is not yet the finished game.

## Current production status

- [x] Forked the Godot beat-'em-up template.
- [x] Established the project identity and design direction.
- [ ] Audit the template's Godot compatibility, asset dependencies, and gameplay systems.
- [ ] Create a reproducible browser export.
- [ ] Replace placeholder/template presentation with original CROWN OF ASH art direction.
- [ ] Build the first complete playable vertical slice.
- [ ] Test the exported build in desktop and mobile browsers.
- [ ] Publish the verified build to GitHub Pages and itch.io.

## Creative direction

- **Genre:** 2D side-scrolling fantasy beat-'em-up / action RPG.
- **Visuals:** hand-painted 2D fantasy illustration, textured materials, atmospheric lighting, strong silhouettes, restrained VFX.
- **Combat:** real-time melee, heavy attacks, dodge/guard, magic, hit reactions, enemy telegraphs, boss phases.
- **Progression:** character classes, XP, skills, equipment, consumables, and loot.
- **Platform:** browser first; desktop builds may follow.
- **Multiplayer:** a later milestone, not a promise for the first vertical slice.

## First vertical slice

The first milestone is one polished playable stage containing:
1. A title/menu flow and one playable hero.
2. A compact ruined-fortress or dungeon route.
3. Three distinct enemy archetypes.
4. One boss with readable attack telegraphs and at least two phases.
5. Health, resource, potion, XP, and reward feedback.
6. Keyboard/controller support, followed by responsive touch controls.
7. A browser export that can be hosted as a static site.

## Repository structure

The current source structure originates from the Quiver template. New project documentation is kept in `docs/`. Existing combat and actor systems should be audited before being replaced; avoid rewriting working template systems without a tested reason.

## Development

1. Install a compatible Godot 4 release and the matching export templates.
2. Clone this repository with Git LFS support enabled.
3. Open `project.godot` in Godot.
4. Run the project and inspect the existing template demo before changing gameplay.

The exact Godot version and browser export settings will be recorded after the compatibility audit. Do not assume the current template already has a working Web export preset.

## Licensing and attribution

The original template's README identifies it as a free, open-source Godot 4 template by Quiver and requires Git LFS for binary assets. The template and included assets may have different license terms. Preserve all upstream notices and asset attribution. See [ASSET_CREDITS.md](docs/ASSET_CREDITS.md). Do not remove or relicense upstream files.

CROWN OF ASH's original characters, story, art, music, sound, and level designs will be authored specifically for this project. No proprietary game assets are to be copied.
