# Changelog

Changes to the Blueprints specifications, by suite version. Through 0.2.0-preview.1, sections also cover the skills, which shared that version. The plugin now has its own version and changelog.

## 0.2.0-preview.1

### Added

- Add optional Working Memory with volatile Explorations, one-way `explores` and `informs` links, bounded incoming-link discovery, and distillation into durable memory before deletion.
- Define per-type durability and lifecycle, and stop a durable item from storing any relationship to a volatile one, including Core relationships and otherwise-required reciprocals.
- Let a Decision start as a `draft` for an unresolved problem, and be `withdrawn` while still a draft or proposal. Accepted, rejected, and superseded records are preserved.
- Validate Exploration structure, check new `informs` links against a trusted baseline, and confirm that cleanup leaves retained history untouched.
- Report an active item that records a version other than the suite version. Reference-only items keep the version they were retained with.
- Add worked module-definition examples and field constraints to the extension-authoring contract.
- Add an in-place upgrade catalog from 0.1.0-preview.6, with optional Working Memory adoption.

### Changed

- Extend everyday authoring and migration to optional Explorations, and let migration import an unresolved choice as a draft Decision.
- Remove `itemVersions` from module declarations. An item's adoption mode now determines which version it must record.
- Pin the modular upgrade catalog to frozen 0.1.0-preview.6 definitions, and default upgrades to 0.2.0-preview.1.

## 0.1.0-preview.6

### Added

- Introduce a type-independent Core, the Project Memory extension, and a separate extension-authoring contract.
- Declare project adoption with one suite version and active/reference-only extension modes; extension selections contain only identity and mode. Retained records keep their identities, versions, lifecycle, and links; active memory can add valid historical references.
- Derive effective relationship references from module-owned tables, with explicit ownership and a frozen compatibility contribution for existing execution links.
- Add focused composition/structural checks and repeatable agent behavior scenarios.
- Add an explicit in-place upgrade catalog from preview.4/preview.5, preserving supported memory and retaining historical items by default.

### Changed

- Focus everyday authoring on Specs and Decisions, with separate procedures for drafting and maintenance selected per item.
- Move memory-specific ancestry out of the generic Markdown binding, and concrete Git anchor resolution out of Core.
- Keep extension design and editorial guidance out of ordinary consumer loading.
- Synchronize consumer reference copies through a deterministic build/check command.
- Pin historical upgrade references to their original framework definitions; keep historical scripts scoped to preview.4.

### Removed from active authoring

- Remove execution-record creation requirements from the everyday and import workflows. Experimental definitions remain unpublished and are excluded from skill packages and generated references.

## 0.1.0-preview.5

### Added

- Add Spec context links with `related-to` and capability dependencies with `depends-on` / `required-by`.
- Add relationship `reason`, required for the new labels and optional for existing labels.
- Add the preview.4 → preview.5 upgrade catalog and route supported upgrades through the applicable catalogs.

### Changed

- Require Specs to be updated in place as intent evolves and use `removed` when intent is withdrawn.
- Include Spec connections and their reasons in discovery, authoring, and migration guidance.
- Update the framework specifications, bundled references, and skill package to `0.1.0-preview.5`.

### Removed

- Remove the Spec `replaced` status.

## 0.1.0-preview.4 - 2026-08-25

### Added

- Define a canonical `blueprint:<id>` URI for relationships between Blueprint
  items, backed by stable item IDs rather than file paths.
- Define the Blueprint item ID grammar and validation rules.
- Add explicit lifecycle and approval rules for Specs, Decisions, Plans, and
  Evidence.
- Add a canonical relationship matrix defining valid relationship directions,
  reciprocals, and requirement levels.
- Add immutable `anchored-to` relationships using repository-relative `file:`
  targets and full Git commit IDs.
- Add Y-statements as the standard format for architecture Decisions.
- Add bounded and defensive Blueprint discovery, including limits for file
  enumeration, frontmatter parsing, YAML complexity, item inspection, and
  external source fetching.
- Add validation for duplicate YAML keys and malformed identifiers.
- Require `.blueprints/` to hold at least one Spec at its root as the entry
  point for discovery.
- Require every Spec in a feature folder to record a `part-of` relationship to
  the nearest folder-level Spec above it, so an area stays reachable when an
  intermediate folder has no folder-level Spec.

### Changed

- Standardize the Markdown implementation on a feature-based folder structure.
- Integrate feature-folder rules directly into the Markdown implementation
  specification.
- Treat Specs as the backbone of project memory and require Decisions, Plans,
  and Evidence only when they carry meaningful information.
- Require Specs to describe current desired behavior in the present tense.
- Make Plans optional unless work spans sessions or agents, or requires handoff.
- Require Evidence only for validation that was actually executed.
- Limit Blueprint items to focused content and recommend splitting items that
  grow beyond roughly 400 words.
- Keep item IDs stable when files or feature folders move.
- Recommend a folder-level Spec only when the area owns shared intent or
  constraints that its children do not each own individually.
- Do not create a folder-level Spec whose only content would list or summarize
  the folder's children.
- Replace the unverifiable folder-level Spec validation rule with checks a
  validator can run.
- Tighten migration guidance to preserve source meaning without creating
  unnecessary Plans or Evidence.
- Strengthen discovery and migration trust boundaries for repository content
  and external sources.
- Move the authoring skill from `.claude/` to `.agents/`, while keeping
  `.claude` as a compatibility symlink.
- Update the Blueprints package and specifications to `0.1.0-preview.4`.

### Removed

- Remove the type-based folder structure from the Markdown implementation.
- Remove the standalone feature-based folder structure specification now that
  its rules are part of the main Markdown implementation specification.
- Remove the previous framework-version compatibility rules in favor of
  explicit item lifecycle and approval rules.
- Remove the requirement to create a Plan for every meaningful code change.
- Remove the assumption that every completed Plan requires Evidence regardless
  of whether validation was executed.

### Migration and Upgrades

- Add the `upgrading-blueprints` skill to upgrade existing `.blueprints/`
  stores between framework versions.
- Require upgrades to run only when explicitly requested by the user; agents
  must not upgrade project memory on their own.
- Add upgrade guidance and tooling for moving stores from
  `0.1.0-preview.1` to `0.1.0-preview.4`.
- Document that Blueprints specifications and bundled skills share the same
  version number and that changes between versions are tracked in the
  changelog.

## 0.1.0-preview.3 - 2026-08-02

Release of the `blueprints` and `migrating-to-blueprints` skills.

## 0.1.0-preview.2 - 2026-06-07

Mark the `blueprints-authoring` skill as internal.

## 0.1.0-preview.1 - 2026-06-01

First published draft of the Blueprints specifications.
