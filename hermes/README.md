# Hermes Conventions

Platform-specific configuration stubs and conventions for Hermes agent profiles.

## Structure

```
hermes/
  config.yaml               — Base profile configuration template
  profiles/                 — Profile definition conventions
    PROFILES_INDEX.md       — Profiles directory overview
  skills/                   — Skills conventions
    SKILLS_INDEX.md         — Skills directory overview
  overrides/                — Platform-specific config overrides (provider-specific)
```

## Usage

These stubs define the shape that Rowan's profiles and guides will fill in. They're here so the CI quality gate has something to validate against before the content lands.
