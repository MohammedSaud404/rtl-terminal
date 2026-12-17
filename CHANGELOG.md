# Changelog

All notable changes to rtl-terminal are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.8] - 2026-12-17

### Fixed

- From Claude Code 2.1.348, replies, the draft preview and your prompts showed `<U+200F><U+200E>` around numbers and Latin words: Claude Code now draws every direction mark (RLM, LRM, the isolates) as text. There the plugin writes no mark any more. A reply's or the preview's row is drawn as pieces side by side, in the order the eye meets them, and Claude Code turns each right-to-left piece on its own. In your prompt rows, which take plain text only, brackets are written mirrored where the row reads right to left, and punctuation that opens a Latin word (`/rtl`, `--model`, `~/notes`) is written after the word, where the algorithm draws it on the word's left. Up to 2.1.347 the plugin pins rows with marks as before. Checked on 2.1.347 and 2.1.351.
- In conhost, a prompt with a combining mark is left as typed: rewriting its row made Claude Code redraw the changed cells a row too low.
- In conhost (the classic Command Prompt and PowerShell window), a word with a combining mark, such as an Arabic shadda or a Hebrew niqqud point, or with Persian's zero-width non-joiner lost the space after it, and sometimes letters, to the next word: conhost draws each of those in a cell of its own, which Claude Code doesn't count when it places the next word. There the plugin now leaves combining marks out and draws the non-joiner as a no-break space. Windows Terminal and VS Code are unchanged.
- Punctuation that opens a Latin word also stays on the word's left after a Hebrew prefix, as in `ב-/rtl`, and after Arabic's tatweel, as in `بـ/rtl`.
- A no-break space in a right-to-left reply no longer breaks the row there.

## [1.0.7] - 2026-10-11

### Fixed

- Punctuation that opens a Latin word in a right-to-left reply stays on the word's left: the slash of a slash command written outside backticks (`/rtl off`), a flag (`--model`), a file type (`.env`) or a path (`~/notes`). Before, the Unicode Bidirectional Algorithm gave it the paragraph's direction and drew it on the word's far side, as in `rtl off/`. Punctuation inside a word, as in `and/or` or `ב-Windows`, is unchanged. Reported and fixed by noambrand.

## [1.0.6] - 2026-10-10

### Added

- The README and the installation guide explain what to do when rtl-terminal is installed from more than one source, such as an installer that bundles its own copy: Claude Code runs only the copy installed first.

### Fixed

- In terminals where Claude Code can't show clickable links, such as conhost (the old Windows console) and VS Code's terminal, a link in a right-to-left reply was printed twice and pushed the next row out of place. The plugin now writes such links out itself, as Claude Code does there: a web address once, and a named link as its text followed by the address in brackets. Windows Terminal is unchanged. Reported by noambrand.

## [1.0.5] - 2026-10-10

### Fixed

- While the preview of an RTL draft shows, the band above the input box keeps what Claude Code and other plugins draw there, with the preview under it. Before, the preview took the band's place and hid other plugins' rows, such as usage or warnings. Reported by karanb192.

## [1.0.4] - 2026-10-09

### Changed

- The directory listing's documentation link opens the README's usage section. Linking the installation guide made the directory hold the plugin for review, because the guide links the README and the README shows screenshots.

## [1.0.3] - 2026-10-09

### Added

- Links for the plugin directory's listing in `plugin.json`: documentation (the installation guide), support (this repository's issues), privacy (the README's privacy section) and terms (the MIT license). Claude Code itself doesn't read them, so nothing changes in use.

## [1.0.2] - 2026-10-09

Fixes every finding of Anthropic's plugin directory validation.

### Added

- A listing icon for the plugin directory.
- A README section describing every event the plugin hooks and what it does there.

### Changed

- bidi-js is now its original ES module source, unmodified, in place of its bundled build. Unicode conformance is unchanged: 91,707 of 91,707.
- The plugin keeps its settings in its own store and redraws when they change, so `plugin.json` no longer needs a `types` field.

### Removed

- The cross-platform CI jobs that needed a Claude Code token, and the `ci/` scripts. `checks.yml` keeps the strict validation, the tests and the conformance test, and uses no secrets.

## [1.0.1] - 2026-10-09

### Added

- A privacy and security section in the README: the plugin sends nothing, runs no commands, and stores only its own settings.
- `displayName`, `homepage`, `repository` and `keywords` in `plugin.json`, as Anthropic's plugin directory asks.

### Removed

- `.gitattributes`, whose line-ending rewrite the directory's validation refuses.

## [1.0.0] - 2026-10-09

The first release.

### Added

- Right-to-left layout for Claude Code replies in Arabic, Hebrew, Persian, Urdu and every other RTL script: right-aligned lines, bullets, numbers and quote bars on the right, and headings, bold, italics, code and links kept.
- Levels from the full Unicode Bidirectional Algorithm (bidi-js 1.0.3, which passes all 91,707 cases of Unicode 17's `BidiCharacterTest.txt`), with code spans and links isolated left-to-right.
- Brackets the right way round, including pairs typed backwards on RTL keyboard layouts.
- Character widths measured as Claude Code measures them, emoji sequences included, and text-style pictographs drawn two cells wide.
- The same layout for your own messages in the transcript.
- A live preview of an RTL draft above the input box (`/rtl input on|off`).
- `/rtl`, `/rtl on|off` and `/rtl mode auto|claude|terminal`, remembered across sessions.
- Automatic detection of where Claude Code reorders RTL text itself (Windows Terminal, conhost, VS Code's terminal); the plugin steps aside in other terminals.

[1.0.8]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.8
[1.0.7]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.7
[1.0.6]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.6
[1.0.5]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.5
[1.0.4]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.4
[1.0.3]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.3
[1.0.2]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.2
[1.0.1]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.1
[1.0.0]: https://github.com/MohammedSaud404/rtl-terminal/releases/tag/rtl-terminal--v1.0.0
