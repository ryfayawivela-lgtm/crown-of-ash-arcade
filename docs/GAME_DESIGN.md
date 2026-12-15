# CROWN OF ASH — Game Design Brief

## High concept
A modern dark-fantasy arcade action RPG that captures the immediacy of classic side-scrolling fantasy brawlers while adding deeper character progression, equipment, magic, and boss encounters.

## Player experience pillars
1. **Immediate arcade readability:** movement, attack ranges, hit reactions, enemy intent, and danger must be readable at a glance.
2. **Weighty combat:** attacks need anticipation, impact, hit-stop, recovery, knockback, and clear audio/visual feedback.
3. **Hand-painted atmosphere:** richly textured environments and characters, dramatic light, deep shadows, controlled highlights, and coherent materials.
4. **Meaningful progression:** rewards change player options through skills, equipment, and consumables.
5. **Memorable encounters:** enemy groups create tactical pressure; bosses teach patterns and reward timing.

## Camera and movement
- 2D side-scrolling presentation with a shallow depth lane.
- Movement supports left/right and movement into/out of the lane.
- Jumping and dodge/evade are combat tools, not substitutes for positioning.
- Camera framing keeps the hero and nearby threats visible.
- Encounter boundaries control combat space without making exploration feel like a flat corridor.

## Combat verbs
- Quick melee: fast, low commitment, combo starter.
- Heavy melee: slower, higher impact, guard-break or knockdown potential.
- Dodge: short reposition with a limited invulnerability window; tune cost/cooldown through playtesting.
- Guard: defensive timing and stamina trade-off, if supported cleanly by base systems.
- Class skill: signature ability with resource cost or cooldown.
- Consumable: limited healing or utility item.
- Interact: loot, doors, switches, and NPCs.

## Initial playable class
**The Ashen Vanguard** — a grounded melee fighter with sword and shield. Complete this class before starting others.

Future candidates: Arcane Scholar (elemental magic), Wild Ranger (bow/traps), Stone Warden (heavy weapon/crowd control).

## First-slice enemies
- **Ashbound Thrall:** basic melee enemy; teaches spacing and timing.
- **Cinder Adept:** ranged caster; forces movement and target prioritization.
- **Ironbound Brute:** slow armored enemy; tests dodge, guard, and heavy attacks.
- **Oathbreaker Warden (boss):** multi-phase encounter with clear telegraphs, punish windows, and escalating pressure.

Enemy designs, names, silhouettes, and behavior must be original to CROWN OF ASH.

## First stage
**The Fallen Bastion** — a ruined fortress approach descending into a sealed subterranean hall.

Encounter flow:
1. Safe opening to establish world and controls.
2. Introduce Ashbound Thralls in a small group.
3. Add a Cinder Adept behind a frontline threat.
4. Use an Ironbound Brute to test defensive play.
5. Short recovery/reward moment.
6. Boss arena: Oathbreaker Warden.
7. Reward screen and clear completion state.

## UI requirements
- Health and class resource are always readable.
- Potion count and cooldown/resource state are clear.
- Boss health bar appears only during boss encounters.
- Damage numbers and status effects must not obscure combat.
- Menus should support keyboard, controller, and touch where feasible.

## Visual art direction
- Hand-painted 2D fantasy, not pixel art or generic flat vector art.
- Painterly texture with intentional brush variation; crisp silhouettes for gameplay readability.
- Muted charcoal, iron, ash, desaturated blue-green, and ember accents.
- Warm directional highlights against cool ambient shadows.
- Materials read distinctly: worn leather, forged steel, cloth, stone, bone, and flame.
- Restrained VFX: impact sparks, dust, ember trails, magic glyphs, and boss telegraphs.
- Character proportions and scale remain consistent across animation frames.

## Scope discipline
The first release is a single-player vertical slice. Four classes, online co-op, procedural dungeons, large loot tables, and a long campaign are later goals. Do not advertise features until implemented and tested.
