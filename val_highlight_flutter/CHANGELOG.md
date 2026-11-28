## Unreleased

* Package links point to useval.ai: homepage, documentation and README links.

## 1.0.0

The API is now stable: from here on, breaking changes only come with a new
major version. `docs/upgrading.mdx` shows each change below with before
and after code.

### Breaking

* **Material is optional.** The main library needs only Flutter's widgets
  layer, so `CodeView`, `HighlightTextController` and `CodeTheme` work in
  apps built on `package:flutter/material.dart`, `material_ui`, Cupertino
  or anything else. 0.1.2 threw in a `flutter/material.dart` app.
  `CodeField`, built on `material_ui`, moved to
  `package:val_highlight_flutter/material.dart`, which also exports
  everything else.
* **`CodeTheme` is an inherited widget** holding a `CodeThemeData`, instead
  of a `ThemeExtension`. It picks the light or dark theme by
  `CodeThemeData.brightness`, or the platform's brightness; set it from
  your app's theme in `MaterialApp.builder` to follow the app's mode.
* **`CodeView` is selectable inside a `SelectionArea`** you provide; it no
  longer adds its own, and `selectable` is gone.
* **`CodeView.textStyle` is `style`**, as on `CodeField`.
* **`gutterBuilder` and `lineBuilder` take a `CodeLineDetails`** (`line`,
  `lineNumber`, `highlighted`) instead of positional arguments.
* **`CodeField.margin` is `styleMargin`**, and `CodeField.lineNumbers`
  falls back to `CodeThemeData.lineNumbers`.
* **`HighlightTextController.window` is no longer public.** Use `CodeField`
  for long text.
* **`CodeEditingFormatter.editing` and `indent` are final.** The formatter
  keeps its state on the controller, so creating one in `build` works.
* **Final classes:** `CodeToken`, `CodeEditing`, `CodeHighlighter`,
  `CodeEditingFormatter`, `CodeThemeData` and the three intents.
* Requires `val_highlight` 1.0.0.

### Fixed

* `CodeView` rows were cut off at large text scales.
* Code was laid out right to left in a right-to-left app; `CodeView` and
  `CodeField` now always lay it out left to right.
* Edits made by `CodeField` shortcuts, such as Tab, skipped
  `inputFormatters`.
* Screen readers read `CodeView`'s line numbers.
* A `CodeEditingFormatter` created in `build` lost track of the closers it
  inserted, so typing `)` after an auto-closed `(` added a second one.
* A failed background highlight is reported to `FlutterError` instead of
  being dropped.
* `CodeField.defaultShortcuts` returns the same map each time, so a
  rebuild no longer rebinds the shortcuts.

## 0.1.2

* Migrated from `package:flutter/material.dart` to `material_ui`.
* Requires Flutter 3.44.0 (Dart 3.12) or later.

## 0.1.1

### Added

* **Editing essentials in `CodeField`**, configured with `CodeEditing`:
  * brackets and quotes close themselves, a typed closer steps over an
    automatic one, and Backspace deletes an empty automatic pair. Quotes
    stay single after a letter or digit and inside strings and comments;
  * typing a bracket or quote over a selection wraps it;
  * Enter between brackets, as in `{|}`, moves the closer onto its own
    line;
  * Ctrl+/ (Cmd+/ on Apple platforms) comments and uncomments lines, with
    the language's markers, or wraps a block comment where a language has
    no line comments. Doc comments (`///`, `//!`) and shebangs are
    commented out like code rather than stripped;
  * the bracket at the caret and its match are outlined.

  Brackets, quotes and comment markers come from the language's
  `EditingSyntax`. Typing is handled as text changes, so it works on
  on-screen keyboards and voice input as well as hardware keyboards, and
  text an input method is composing is never changed.
* **Line numbers in `CodeField`** — `lineNumbers`, `firstLineNumber` and
  `gutterStyle`, plus `highlightedLines`, `highlightCurrentLine` and their
  colors. They are painted from the text's own layout, so wrapped lines
  line up, only visible lines are painted, and they follow the text when
  a font finishes loading late.
* **Shortcuts as intents** — `IndentCodeIntent`, `OutdentCodeIntent` and
  `ToggleCommentIntent`. Rebind keys with `CodeField.shortcuts` (defaults in
  `CodeField.defaultShortcuts`), or override an intent with an `Actions`
  widget above the field.
* **`CodeEditingFormatter`** — the same typing behaviour for a plain
  `TextField` driven by a `HighlightTextController`.
* **`toggleComment`** — the comment toggle as a function on a
  `TextEditingValue`.
* **`CodeField.inputFormatters`** — more formatters, applied after the
  editing behaviour.
* **`CodeField.undoController`** — the field's undo history. Each edit the
  field makes itself is one undo step.

### Changed

* Typing in `CodeField` now auto-closes brackets and quotes, and Enter
  between brackets splits them across lines. Pass
  `editing: CodeEditing.none` for 0.1.0's behaviour, or turn off single
  behaviours with `CodeEditing`.
* Enter keeps the indentation on on-screen keyboards too, not only on
  hardware keyboards.
* Requires `val_highlight` 0.1.1 (`EditingSyntax` and the bracket and
  context queries on `HighlightResult`).

## 0.1.0

First release.

`val_highlight_flutter` shows and edits syntax-highlighted code in Flutter,
using the `val_highlight` engine.

### Added

* **`CodeView`** — highlighted code with line numbers, highlighted lines,
  wrapping or horizontal scrolling, selection that never copies line
  numbers, a header slot, and custom gutter and line builders. Large files
  render lazily and are highlighted in a background isolate.
* **`CodeField`** — a code editor. Tab and Shift+Tab indent and outdent,
  Enter keeps the indentation, and large documents stay fast by colouring
  only the visible lines.
* **`HighlightTextController`** — highlights any `TextField` as you type,
  re-scanning only what each edit can affect.
* **Tappable tokens** — `CodeView.onTokenTap` and `CodeView.spanBuilder`.
* **`CodeTheme`** — app-wide defaults through `ThemeData.extensions`; follows
  light and dark mode.
* **`CodeHighlighter`** — result caching, isolate threshold, and `preload`
  to compile languages during idle frames.
* **Language detection and a generic fallback** when no language is given.
