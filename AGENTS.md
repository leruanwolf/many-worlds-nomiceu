# AGENTS.md

## Project Overview

This repository contains a **Minecraft 1.12.2 modpack** configuration intended for distribution via PrismLauncher / MultiMC format.

It is **not a traditional source code project**. The primary artifacts are:

- `mmc-pack.json` – Instance metadata (Minecraft version, modloader, components).
- `modlist.html` – Generated mod list for reference/distribution.
- `CHANGELOG.md` – Human-readable version history.
- `docs/` – All long-form documentation for design decisions, progression, balance, and technical notes.

Agents working in this repository must treat it as a **modpack configuration and curation project**, not a compiled software project.

---

## Target Platform

- **Minecraft Version:** 1.12.2
- **Modloader:** Forge (1.12.2 branch)
- **Launcher Format:** PrismLauncher / MultiMC instance

Minecraft 1.12.2 has unique ecosystem constraints:

- Uses legacy Forge (pre-ModLauncher era)
- Coremods and ASM transformers are common
- Sponge Mixin is not universal
- Many mods are no longer maintained
- JEI is the standard recipe viewer
- CraftTweaker is commonly used for scripting

Agents must account for these constraints when proposing changes.

---

## Repository Structure Expectations

Typical modpack repositories for 1.12.2 may include:

- `config/` – Mod configuration files
- `scripts/` – CraftTweaker scripts (`.zs` files)
- `resources/` – Modpack resources (textures, scripts, etc.)
- `overrides/` – Files copied into instance at export
- `docs/` – Design documentation (REQUIRED location for written documentation)

If these folders are introduced, agents should:

- Keep structure clean and consistent
- Avoid mixing generated and hand-written files
- Document non-obvious decisions inside `docs/`

---

## Documentation Rules

All documentation must live inside:

```
docs/
```

Recommended documentation categories:

- `docs/design.md` – Core vision and gameplay philosophy
- `docs/progression.md` – Tech/magic progression flow
- `docs/balance.md` – Recipe and difficulty decisions
- `docs/performance.md` – Optimization notes
- `docs/compatibility.md` – Known conflicts and patches

Agents should update documentation when making systemic changes.

---

## Modpack Development Best Practices (1.12.2)

### Stability First

- Prefer widely used, battle-tested versions of mods
- Avoid mixing multiple large coremods unless necessary
- Check for duplicate libraries
- Ensure Forge version matches mod requirements exactly

### Reproducibility

- Lock specific mod versions
- Avoid "latest" references
- Keep mod additions and removals documented in `CHANGELOG.md`

### Performance

- Limit worldgen-heavy mods
- Audit tile entities and ticking blocks
- Use performance mods compatible with 1.12.2
- Avoid excessive recipe spam in CraftTweaker

### Progression Control

- Use CraftTweaker for recipe gating
- Use GameStages / similar gating mods when needed
- Ensure no progression-breaking alternate recipes remain
- Always validate via JEI search pass

### Compatibility

- Check OreDictionary overlaps
- Validate item ID conflicts (rare but possible)
- Test mod interactions in a clean world
- Watch for server-client desync issues

### Clean Configuration

- Do not commit crash logs
- Do not commit runtime-generated folders
- Only commit intentional config changes
- Keep configs deterministic

---

## Agent Behavior Guidelines

When modifying this repository, agents must:

1. Treat it as a curated modpack, not a codebase.
2. Prefer minimal, controlled changes.
3. Avoid automatic bulk updates of mod versions.
4. Never introduce incompatible Minecraft versions.
5. Document reasoning for balance or progression changes.
6. Preserve backward compatibility with existing worlds when possible.

If a change may break existing saves, it must be clearly documented.

---

## What Agents Should NOT Do

- Do not upgrade to a different Minecraft version.
- Do not convert to Fabric or newer Forge branches.
- Do not auto-update all mods without compatibility review.
- Do not remove mods that affect worldgen without warning.
- Do not delete configuration files without analysis.

---

## Change Management

All meaningful changes should:

- Update `CHANGELOG.md`
- Reference affected mods
- Describe gameplay impact
- Note save compatibility impact

---

## Summary

This project is a **curated Minecraft 1.12.2 Forge modpack** distributed via PrismLauncher format.

Agents should prioritize:

- Stability
- Compatibility
- Reproducibility
- Clear documentation in `docs/`
- Controlled progression design

Treat this repository as a long-term maintained modpack, not a rapid iteration software project.
