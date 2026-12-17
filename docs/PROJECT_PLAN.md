# Project Plan

## Objective

Build a reusable library of Minecraft-style animation code and assets. Large code dumps should be organized into stable, independently understandable components so future scenes reuse proven work instead of starting from scratch.

## Workflow

### 1. Intake
- Receive the original code or file.
- Preserve a source copy before modifying it.
- Identify what it does, its runtime, dependencies, controls, and limitations.
- Record origin and licence when it came from an external source.

### 2. Architecture review
- Compare it against existing files and modules.
- Identify reusable systems, scene-specific logic, duplicated code, and dependencies.
- Decide whether it belongs as a standalone module, source reference, demo, or scene.
- Do not split tightly coupled code just to create more files.

### 3. Integration
- Keep a canonical implementation for each reusable system.
- Use stable IDs and explicit dependencies.
- Keep scene-specific composition separate from shared systems.
- Preserve a known-good original; experiments must not overwrite it.

### 4. Validation
- Check syntax and imports.
- Run or preview it in the intended browser/runtime where possible.
- Test key interactions and compatibility with existing modules.
- Mark untested code clearly; never claim it works merely because it was committed.

### 5. Documentation
For each accepted component, record:
- ID and name
- purpose and category
- repository path
- source/provenance and licence
- dependencies and integration interface
- controls/configuration
- test status and known limitations
- scenes or modules using it

## Working principles

1. Search before creating.
2. Preserve original source dumps.
3. One canonical reusable implementation; avoid duplicate variants.
4. Keep each genuinely independent system in its own file/module and category.
5. Do not force a framework or engine choice until incoming code establishes the actual compatibility requirements.
6. Separate reusable library code, scene composition, references, and experiments.
7. Record meaningful decisions and verified progress in the canonical Notion context page.

## Current phase

**Phase 0 — Repository and workflow initialized.** No user code has been ingested or tested yet.

## Next actions

1. Receive the first code dump.
2. Inventory its files and identify dependencies and reusable boundaries.
3. Compare it with the existing Notion reference files and repository contents.
4. Commit the original and a proposed module breakdown.
5. Validate the resulting structure before approving modules for reuse.
