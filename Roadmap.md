# Roadmap

Items are priority ordered, but not promised dates.

## In Progress

### `codex-dev` Pull Request Review

The current `codex-dev` branch includes guild roster pagination and README visual updates. It should be reviewed before Neil merges it into `main`.

### Mobile Intro Smoke Test

The cinematic intro has desktop and mobile responsive video assets. It still needs a real-device smoke test on iPhone Safari and Android Chrome after deployment.

## Planned

### Hard Upload Size Enforcement

The upload UI references a 1 GB limit. The server should enforce a matching byte limit before large uploads can consume parser or web resources.

### Upload Rate Limiting

Add app-level or platform-level controls for repeated upload attempts.

### Absorbs

Power Word: Shield and other absorbs should become a first-class metric after the parser behavior is validated against Skada evidence.

### Parser Evidence Expansion

Add more encounter-specific useful-damage exclusions only when real Skada comparison data proves they are needed.

### Warmane Sync Automation

The current roster and gear path is browser-assisted. A local sync agent or addon-based import path may replace that later if it can avoid Warmane server-side blocking.

## Considering

- Per-boss spell breakdowns on leaderboard pages.
- Raid composition graphs.
- A weekly guild summary.
- Better role detection than the current rough upload-time heuristic.

## Not Planned

| Feature | Reason |
|---|---|
| Cross-guild rankings | Data is scoped to PizzaWarriors |
| Live during-raid tracking | The product is built around post-raid uploads |
| Railway-side Warmane bypass | Browser-assisted imports are safer and simpler |
