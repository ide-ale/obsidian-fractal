# Changelog

All notable changes to **Fractal** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.7] - 2026-12-25

### Fixed
- **Drag & drop reliability:** Fixed duplicate drag-and-drop listeners accumulating on reused column containers when switching parent branches.
- **Active editor protection during sync:** Prevented background file sync events (`setViewData`) from unnecessarily re-rendering or discarding unsaved text while editing a card, introduction, or YAML properties.
- **Complete auto-save on navigation:** Saving active edits now also persists in-progress changes to YAML frontmatter, note introduction, and Mind-Map root title when switching nodes, visualization modes, or returning to Markdown view.
- **Cancel on newly inserted cards:** Initialized original title/content state when inserting a card so canceling reverts cleanly.
- **Zen Mode cleanup:** Automatically restored saved Obsidian left/right sidebar state when closing a Fractal view while Zen Mode is active.
- **Safer YAML frontmatter parsing:** Handled UTF-8 BOM prefixes and validated `---` blocks with Obsidian's native `parseYaml` so leading Markdown horizontal rules are never mistaken for frontmatter.
- **Code block & toolbar polish:** Prevented task checkbox post-processing from running inside `<pre>`, `<code>`, or math blocks; fixed the editing toolbar Save button to always target the actively edited card; cleaned up Mind-Map root render components on refresh.

### Changed
- Updated plugin description and README opening for immediate clarity across Obsidian and GitHub.

## [1.0.6] - 2026-11-28

### Added
- **Synchronized / Independent Text Sizing:** Added a `Sync edit size` option under **Layout** to match reading and editing font sizes automatically or configure `View text size` and `Edit text size` independently.

### Changed
- Reorganized the **Custom** theme color palette into coherent tonal scales and removed duplicate swatch selection in the `Canvas` tab.
- Aligned inline editor font family and typography size with Reading mode so cards no longer shift style when entering edit mode.

### Fixed
- **Custom theme readability:** Fixed inline editor background/text contrast, fenced and inline code block styling, card action button contrast, and Mind-Map root node styling in `Custom` mode.
- **Custom callout visibility:** Reset Obsidian's callout blend mode (`mix-blend-mode: normal`) in `Custom` theme mode so callout body text stays clearly readable on colored cards in both dark and light Obsidian modes without affecting `Obsidian theme`.

## [1.0.5] - 2026-11-28

### Added
- **Mind-Map View:** Added a full-outline Mind-Map visualization (`Root note title` → `H1`–`H6`) accessible via the `MindMap` toolbar button, command palette, or **Default visualization** setting.
- **In-Place Mind-Map Reading & Editing:** Added a 3-step keyboard and mouse flow (`Enter` to expand reading view with automatic zero-overlap layout reflow, `Enter` again to edit inline, `Esc` to return/collapse), plus editable Root title, YAML properties, and note introduction.
- **Orthogonal Rounded Connectors:** Added optional SVG branch connectors with active-branch glow (`Show connections` toggle in Settings and Layout popover).
- **Updated Documentation & Visual Showcase:** Added compressed animated demos and screenshots for Mind-Map mode, native/community themes, and Custom palettes.

### Changed
- Improved illuminated ancestor path contrast in `Obsidian theme` mode across Default and community themes.
- Updated `minAppVersion` to `1.4.5` and brought TypeScript and CSS into full Obsidian Community plugin linter compliance.

## [1.0.4] - 2026-11-23

### Fixed
- Replaced remaining static inline style assignments with CSS classes and resolved Obsidian review lint warnings.

## [1.0.3] - 2026-11-23

### Changed
- Refined inline card editing UX and addressed Obsidian community review feedback and lint warnings.

## [1.0.2] - 2026-11-23

### Fixed
- Replaced `Menu.showAtPosition` with `showAtMouseEvent` for broader Obsidian API compatibility.
- Cleaned up ESLint and Stylelint warnings while maintaining full behavioral parity.

## [1.0.1] - 2026-11-21

### Changed
- Replaced static style assignments, cleaned up build/lint warnings, and enabled GitHub Actions build provenance attestation for release assets (`main.js`, `manifest.json`, `styles.css`).

## [1.0.0] - 2026-11-21

### Added
- Initial public release of **Fractal** under the GNU AGPL-3.0 license.
- Column-based card tree visualization and editing mapped 1:1 to standard Markdown headings (`#` through `######`).
- Multi-column navigation with keyboard shortcuts, drag-and-drop reordering/reparenting, inline Markdown editing, undo/redo, YAML properties & introduction panel, per-card color accents, branch folding, Zen Mode, and zoom/layout customization.
- Vault image embed support, image preview modal, Ko-fi support link, and Obsidian Community Plugin guideline alignment.

[1.0.7]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.6...1.0.7
[1.0.6]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.5...1.0.6
[1.0.5]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.4...1.0.5
[1.0.4]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.3...1.0.4
[1.0.3]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/ide-ale/obsidian-fractal/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/ide-ale/obsidian-fractal/releases/tag/1.0.0
