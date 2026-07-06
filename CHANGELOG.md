# Changelog

## v1.1 — 2026-07-06

### Fixed
- Corrected author attribution and repository URLs in the README and LICENSE
- Made the Quick Start real: `/discover` through `/monitor` now work as Claude Code slash commands via `.claude/commands/` wrappers
- Labeled the ButterflyMX case study as an illustrative, public-information-only exercise; converted its timeline to relative quarters
- Reconciled the case study's tier assignments with the scoring rubric via the new tier-deviation rule
- Removed committed tool cache files (`.claude-flow/`) and gitignored them

### Changed
- Renamed `.bmad/` to `framework/`; the methodology now stands on its own, with the agent-persona structure credited as inspired by [BMAD-METHOD](https://github.com/bmadcode/BMAD-METHOD)
- Reframed per-interaction cost guidance from fixed dollar thresholds to cost-to-value ratios, which survive model price changes

### Added
- Scale anchors (1/3/5) for all five Business Opportunity dimensions, including an explicit direction note for Risk Tolerance
- Tier-deviation rule: portfolio judgment may move a candidate one tier from its score band, with documented rationale
- Security & Isolation design step in the Architect phase (prompt-injection surfaces, least-privilege tool scoping, tenant isolation, secrets handling) with matching checklist items and design-spec template section
- This changelog

## v1.0 — 2026-02-14

- Initial release: six-phase lifecycle, six agent personas, Five Discovery Lenses, 45-point opportunity scoring, autonomy gradient, four-layer evaluation framework, ring-based deployment model, three-layer monitoring, ButterflyMX case study
