# Changelog

## 0.2.18

### Changed

- Bumped aho-corasick from 1.1.4 to 1.1.5.
- Bumped anyhow from 1.0.102 to 1.0.104.
- Bumped autocfg from 1.5.0 to 1.5.1.
- Bumped bitflags from 2.13.0 to 2.13.1.
- Bumped bumpalo from 3.20.2 to 3.20.3.
- Bumped bytemuck from 1.25.0 to 1.25.2.
- Bumped cc from 1.2.58 to 1.4.2.
- Bumped cfg_aliases from 0.2.1 to 0.2.2.
- Bumped clap from 4.6.1 to 4.6.6.
- Bumped clap_builder from 4.6.0 to 4.6.6.
- Bumped clap_derive from 4.6.1 to 4.6.4.
- Bumped compact_str from 0.9.0 to 0.9.1.
- Bumped crossbeam-deque from 0.8.6 to 0.8.7.
- Bumped crossbeam-epoch from 0.9.18 to 0.9.20.
- Bumped crossbeam-utils from 0.8.21 to 0.8.22.
- Bumped darling from 0.23.0 to 0.24.0.
- Bumped darling_core from 0.23.0 to 0.24.0.
- Bumped darling_macro from 0.23.0 to 0.24.0.
- Bumped either from 1.15.0 to 1.17.0.
- Bumped fastrand from 2.3.0 to 2.5.0.
- Bumped find-msvc-tools from 0.1.9 to 0.1.10.
- Bumped getrandom from 0.4.2 to 0.4.3.
- Bumped instability from 0.3.12 to 0.3.13.
- Bumped js-sys from 0.3.92 to 0.3.104.
- Bumped libc from 0.2.183 to 0.2.189.
- Bumped libredox from 0.1.15 to 0.1.19.
- Bumped line-clipping from 0.3.7 to 0.3.8.
- Bumped log from 0.4.29 to 0.4.33.
- Bumped lru from 0.18.0 to 0.18.2.
- Bumped memchr from 2.8.0 to 2.8.3.
- Bumped mio from 1.2.0 to 1.2.2.
- Bumped num-conv from 0.2.1 to 0.2.2.
- Bumped palette from 0.7.6 to 0.7.7.
- Bumped palette_derive from 0.7.6 to 0.7.7.
- Bumped pest from 2.8.6 to 2.8.8.
- Bumped pest_derive from 2.8.6 to 2.8.8.
- Bumped pest_generator from 2.8.6 to 2.8.8.
- Bumped pest_meta from 2.8.6 to 2.8.8.
- Bumped portable-atomic from 1.13.1 to 1.14.0.
- Bumped proc-macro2 from 1.0.106 to 1.0.107.
- Bumped quote from 1.0.45 to 1.0.47.
- Bumped rayon from 1.11.0 to 1.12.0.
- Bumped regex from 1.12.4 to 1.13.1.
- Bumped regex-automata from 0.4.14 to 0.4.18.
- Bumped rustversion from 1.0.22 to 1.0.23.
- Bumped semver from 1.0.27 to 1.0.28.
- Bumped serde from 1.0.228 to 1.0.229.
- Bumped serde_core from 1.0.228 to 1.0.229.
- Bumped serde_derive from 1.0.228 to 1.0.229.
- Bumped serde_json from 1.0.149 to 1.0.151.
- Bumped shlex from 1.3.0 to 2.0.1.
- Bumped siphasher from 1.0.2 to 1.0.3.
- Bumped smallvec from 1.15.1 to 1.15.2.
- Bumped thiserror from 2.0.18 to 2.0.19.
- Bumped thiserror-impl from 2.0.18 to 2.0.19.
- Bumped time from 0.3.47 to 0.3.55.
- Bumped time-core from 0.1.8 to 0.1.9.
- Bumped typenum from 1.19.0 to 1.20.1.
- Bumped unicode-segmentation from 1.13.2 to 1.13.3.
- Bumped uuid from 1.23.0 to 1.24.0.
- Bumped wasip2 from 1.0.2+wasi-0.2.9 to 1.0.4+wasi-0.2.12.
- Bumped wasm-bindgen from 0.2.115 to 0.2.127.
- Bumped wasm-bindgen-macro from 0.2.115 to 0.2.127.
- Bumped wasm-bindgen-macro-support from 0.2.115 to 0.2.127.
- Bumped wasm-bindgen-shared from 0.2.115 to 0.2.127.
- Bumped web-sys from 0.3.92 to 0.3.104.
- Bumped wit-bindgen from 0.51.0 to 0.57.1.
- Bumped zerocopy from 0.8.48 to 0.8.56.
- Bumped zerocopy-derive from 0.8.48 to 0.8.56.
- Bumped zmij from 1.0.21 to 1.0.23.

## 0.2.17

### Added
- `mirror_scene_numbers` config option and `--mirror-scene-numbers` CLI flag: scene numbers can now be mirrored to the right margin instead of page numbers (`always`, `export`, `off`); default is `export` (mirror only during export)
- Cyrillic-style scene headings with dot notation (e.g. `НАТ. МЕСТО. ДЕНЬ`) now recognised as scene headings when the remainder contains ` - `, ` – `, ` — `, or `. `
- Autocomplete now works for scene headings using non-standard dot notation (e.g. `ИНТ. `, `НАТ. `) by falling back to splitting on `. ` when no known prefix matches

### Fixed
- Tab cycling on Action lines starting with `.` now correctly advances to `>` (Transition) instead of prepending `@` again, preventing infinite `@.` loops
- Config path on non-Windows now respects `XDG_CONFIG_HOME` instead of using the platform project directories crate

### Changed
- Version bump to 0.2.17

## 0.2.16

### Added
- Smart auto-pairing for double quotes (`"`) and single quotes (`'`) with parity tracking: inserting a quote creates a matching pair when outside a string, and steps over the closing quote when inside one
- Apostrophe detection: single quote immediately following an alphanumeric character is treated as an apostrophe and not paired
- Alphanumeric boundary rule: `(`, `"`, and `'` are not auto-paired when the next character is alphanumeric
- Step-over logic for `)`, `"`, `'`, and `]`: typing a closing character over an existing one advances the cursor instead of inserting
- Backspace and forward-delete now remove both characters of an empty `""` and `''` pair in a single keystroke
- `grey` accepted as an alias for `gray` in note colour keywords

### Fixed
- `get_marker_color` now matches only the first word of a note instead of scanning with `contains()`, preventing false positives such as `"this is yellow"` being coloured yellow

### Changed
- Version bump to 0.2.16

## 0.2.15

### Added
- Dual dialogue layout: `DualDialogueCharacter`, `Dialogue`, `Parenthetical`, and `Empty` lines inside a dual dialogue block now receive a +10 column indent offset, correctly positioning two characters' lines side by side on the page

### Changed
- Version bumped to 0.2.15

### Removed
- Removed `assets/demo.gif`

## 0.2.14

### Added
- Explicit scene numbers: scenes can now be tagged with `#5#`, `#6A#`, `#B#` etc.; the counter syncs to numeric tags and continues from there
- Tab autocomplete now correctly forces `@` prefix for character names ending with a dot (e.g. `R.C.`) and `.` prefix for locations not already prefixed

### Fixed
- Scene number display now uses Unicode-aware width calculation instead of byte length
- Autocomplete suggestion acceptance no longer drops the sigil for names that require `@` or `.` to parse correctly

### Changed
- `scene_num` field type changed from `Option<usize>` to `Option<String>` to support alphanumeric scene numbers
- Scene number regex replaced with `^(.*?)\s*#([^#]+)#\s*$` — anchored, simpler, no character class issues
- `rust-version` bumped to `1.94`
- Version bump to 0.2.14

## 0.2.13

### Added
- Tab autocomplete for character names without `@` prefix: pressing Tab on an Action line now shows ghost text if a match exists, falling back to `@` if not
- Accepting a suggestion via Tab now uppercases the typed prefix automatically

### Fixed
- Exit cleanup no longer clears the screen on non-Linux terminals; screen clear on exit is now limited to `TERM=linux`

### Changed
- `parse_formatting` returns early for lines without markup characters (fast path via byte scan)
- `build_layout` skips `parse_formatting` entirely for lines without markup, reusing a shared empty `LineFormatting`
- `is_pure_space` and `get_visual_width` merged into single-pass `token_metrics` returning trimmed width, total width, and purity flag
- `current_line` buffer hoisted out of the per-line loop to avoid repeated allocations
- `display` and `final_display` use `Cow<str>` to avoid cloning when no transformation is needed
- Note-stripping for scene headings/sections/synopses now guarded by `display.contains("[[")` check
- Scene number regex now pre-checked with `ends_with('#')` before invoking the regex engine
- Version bump to 0.2.13

## 0.2.12

### Added
- Criterion benchmarks for parser and layout engine

### Changed
- `name = "lottie"` added to clap command for consistent `--version` output
- Homepage and repository URLs updated in `Cargo.toml`
- `TokenizeText` zero-allocation iterator replaces `tokenize_text` (vec-based)
- `Rc<LineFormatting>` shared across visual rows of the same logical line instead of cloning
- `is_scene_heading` avoids `to_uppercase()` allocation using `eq_ignore_ascii_case`
- `find_pairs` in formatting parser takes `&[char]` instead of allocating `Vec<char>`
- `build_layout`: 21.6ms → 12.6ms (+41.6%), `Parser::parse`: 2.55ms → 2.39ms (+6.1%) on 10,000 lines
- Version bump to 0.2.12, closes #6

## 0.2.11

### Added
- Sponsors section in README

### Fixed
- Shot lines now render in uppercase in editor and export
- Enhanced TTY support

### Changed
- Undo history limit increased to 640
- Logo files corrected for light/dark theme
- Repository URL updated to lottie.rs

## 0.2.10

### Added

- API documentation for all public items
- Doc-tests for `StringCaseExt::to_uppercase_1to1`, `strip_sigils`, `Parser::is_transition_format`, and `Parser::is_uppercase_content`
- `rust-version = "1.90"` in `Cargo.toml`

### Fixed

- Autocomplete now works for forced scene headings (`.HEADING`) and prefixes without a dot (`INT `, `INT/EXT.` etc.)
- Visual width calculation now correctly respects `hide_markup` and active line state, fixing wrapping of lines with inline markup
- Page navigation (`PageUp`/`PageDown`) now uses correct single-jump logic instead of repeated single-row moves

### Changed

- `main.rs` now imports from the `lottie` crate instead of local modules
- Updated project description and README links

## 0.2.9

### Added

- Workflow to mirror repository to Codeberg
- Workflow for automated releases
- SECURITY.md

### Fixed

- Prevent wide unicode characters from exceeding line width limit
- Fix CI permissions in mirror workflow

### Changed

- Bump `clap` from 4.5.60 to 4.6.0
- Bump `actions/checkout` from v3 to v6

## 0.2.8

### Added

- Multi-buffer support

## 0.2.7

### Added

- `goto_end` flag support

### Changed

- README clarifications for Fountain editor usage

## 0.2.6

### Fixed

- Add `LineType::Centered` and `LineType::PageBreak` to `breaks_paragraph`

## 0.2.5

### Added

- Strict typewriter mode
- Active action highlighting in UI

### Fixed

- Fix `test_draw_active_action_highlight` for CI/CD

## 0.2.4

### Added

- Ensure trailing newline on save
- Page navigation

### Fixed

- Fix rendering artifacts
- Fix cursor position reporting

## 0.2.3

### Added

- Search highlighting with regex and wrap-around detection
- Config flags: `--no-color`, `--no-formatting`, `--force-ascii`, `--force-ansi`

## 0.2.2

### Fixed

- Preserve spaces on empty lines
- Add UX tests

## 0.2.1

### Added

- Focus mode
- Export to stdout
- Refactored `render_inline`

## 0.2.0

### Added

- Export support

## 0.1.3

### Changed

- Release housekeeping

## 0.1.2

### Fixed

- Correct typewriter centering
- Use compile-time version in draw

## 0.1.1

### Added

- Initial commit
- License notices added to source code

### Fixed

- Hard-wrap long words exceeding line width
