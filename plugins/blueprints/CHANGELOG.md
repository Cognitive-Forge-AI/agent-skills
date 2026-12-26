# Plugin changelog

Changes to the Blueprints plugin: its skills, packaging, and published metadata. The plugin has its own version, separate from the Blueprints suite it bundles. The [Blueprints changelog](skills/use-blueprints/references/blueprints/CHANGELOG.md) covers framework changes.

## 0.3.0

Bundles Blueprints 0.2.0-preview.1.

### Added

- Add this changelog.
- Add the Blueprints changelog to the packaged references.

### Changed

- Drop the `-preview` suffix from plugin versions, so a plugin version can't be mistaken for a suite version. New features, breaking changes, and new bundled suite versions now bump the minor version, and smaller changes bump the patch version.
- State the bundled Blueprints version in the public README and link both changelogs.

## 0.2.0-preview.4

### Changed

- Reposition the plugin description, README, and marketplace metadata around spec-driven graph memory.
- Update the opening statement of the packaged Core specification to match.

## 0.2.0-preview.3

### Added

- Add the `initialize-blueprints` skill, which asks its setup questions up front and creates a new store with a draft root Spec.
- Add a public plugin README for the marketplace package.

### Changed

- Rename the skills to imperative names: `blueprints` is now `use-blueprints`, `migrating-to-blueprints` is now `migrate-to-blueprints`, and `upgrading-blueprints` is now `upgrade-blueprints`. Update any prompts or instruction files that name the old skills.
- Stop Codex from starting `migrate-to-blueprints` implicitly.

## 0.2.0-preview.2

### Added

- Add the marketplace description and capabilities metadata.

## 0.2.0-preview.1 and earlier

These versions matched the suite version. See the Blueprints changelog.
