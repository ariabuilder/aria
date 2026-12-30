# Changelog

## December 2026 · End of development

Aria Builder is no longer maintained. [A note from Andy](https://ariabuilder.io/) · [Export your site](https://ariabuilder.io/docs/tutorials/settings/import-export/)

## Final source changes · Unreleased

[15 commits after v0.5.9](https://github.com/ariabuilder/aria/compare/v0.5.9...cbcabe91545fd951a0a9c7355662b8084312dd8d) landed through August 3, 2026. The package version in the source stayed at `0.5.9`.

- Started the second rendering pipeline, including shared document generation, normalization, and checks for differences between render paths.
- Updated layer ordering and selection, collection publishing settings, global spacing controls, and the Studio activity timeline.
- Made draft saves and publishing atomic. Fixed public icon rendering and improved Cloudflare compatibility for UnoCSS and server rendering.
- Added database migrations for [published dependency versions](aria/migrations/0008_published_dependency_pins.sql) and [Studio presence sessions](aria/migrations/0009_studio_presence_sessions.sql).

The last [GitHub release](https://github.com/ariabuilder/aria/releases/tag/v0.5.9) was **v0.5.9**. The last version published to [npm](https://www.npmjs.com/package/@ariabuilder/aria) was **0.5.8**. Neither includes the changes above.

## 0.5.9

### Added

- Initial open source community docs.
- Security policy for pre-launch and pre-v1 vulnerability reporting.
- Discord announcements for published GitHub Releases, including the release name
  and link.

### Changed

- Refined Aria's admin controls, design settings, typography copy, and variable
  table layout for a more consistent editing experience.
- Improved the Stage markup preview with independent visibility, smooth
  transitions, and copy-confirmation feedback.

### Fixed

- Ensured release announcements post once to avoid duplicate Discord messages.
- Corrected Composer options-menu template syntax and related control sizing.
- Improved destructive-action text contrast and aligned French font-upload
  terminology.

### Security

- Disabled Discord mention parsing in release announcements.

## 0.5.8

### Changed

- npm scripts and tooling launchers are cross-platform on Windows Command Prompt,
  PowerShell, macOS, and Linux without WSL or shell-specific environment syntax.
- CI runs the full test, check, build, runtime-startup, and package smoke sequence
  on both Ubuntu and Windows.

### Fixed

- Windows runtime and script failures caused by shell-specific environment
  assignment, `rm -rf`, and `npx` wrappers in npm scripts.
- Wrangler D1 query execution so inline SQL returns results reliably via
  `--command`.

## 0.5.7

Initial commit. LFG.
