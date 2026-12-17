# Minecraft Animation — Reusable Asset & Code Library

A structured home for the project's reusable HTML, JavaScript, Three.js, animation, environment, effects, and production code.

## Core rule

**Reuse before rebuilding.** Before adding or writing code, inspect the existing library. Prefer a tested shared component or module over copying the same logic into another scene.

## How incoming code is handled

1. Preserve the original dump unchanged under `sources/` when it is a standalone reference or full project.
2. Inspect its purpose, dependencies, licence/provenance (when external), and overlap with existing code.
3. Split reusable systems into their own category only when the boundaries are clear.
4. Keep demos and experiments separate from approved reusable modules.
5. Test integration before marking anything reusable/approved.
6. Record stable IDs and dependencies in the catalog; scenes should reference those IDs.

## Planned structure

- `sources/` — original supplied code and complete reference projects, preserved as received.
- `src/core/` — shared runtime, utilities, loaders, common interfaces.
- `src/characters/` — character rigs, controllers, reusable character logic.
- `src/animation/` — movement, combat/action clips, timing and animation systems.
- `src/environments/` — terrain, structures, modular city/building/room systems.
- `src/props/` — blocks, furniture, tools, interactable objects.
- `src/effects/` — particles, elemental/anime VFX, impact and atmosphere effects.
- `src/materials/` — textures, shaders, lighting and post-processing.
- `src/camera/` — camera rigs, framing and cinematic movement presets.
- `src/audio/` — sound and ambience systems.
- `scenes/` — scene compositions that reference shared assets.
- `demos/` — isolated previews and integration tests.
- `docs/` — architecture, catalog, setup, provenance and project decisions.

Directories will be created when they receive real content; this plan is not a claim that modules already exist.

## Status labels

- **Inbox** — received, not reviewed.
- **Candidate** — inspected, not integrated.
- **Tested** — runs in its intended context.
- **Approved** — reusable and safe to build on.
- **Rejected / Replaced** — retained for traceability where useful, but not used.

See [the project plan](docs/PROJECT_PLAN.md) and [asset catalog](docs/ASSET_CATALOG.md).
