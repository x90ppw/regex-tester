# Regex Tester

A single-file, dependency-free regular expression tester that runs entirely in the browser. Type a pattern and some test text — matches are highlighted live, with a detail table showing each match's position and capture groups.

## Features

- Live match highlighting (alternating colors for adjacent matches)
- Flags: `g` global, `i` ignore case, `m` multiline, `s` dot-all, `u` unicode
- 8 built-in pattern presets: email, URL, date, time, US phone, hashtag, IPv4, hex color
- Match detail table with index and capture groups
- Copy pattern / copy matches buttons
- Invalid patterns show the JavaScript engine's own error message
- Works offline — no build step, no dependencies, no data leaves the page

## Usage

Open `index.html` in any modern browser, or serve it with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

1. Type (or pick a preset for) a regular expression.
2. Toggle flags as needed.
3. Paste or type test text — matches highlight instantly.

Empty matches (e.g. `\b` or `x*`) are shown as `∅` so zero-width matches stay visible.

## Notes

Patterns use the JavaScript `RegExp` engine of the browser running the page, so syntax follows the ECMAScript standard (e.g. lookbehind `(?<=...)` works in modern browsers).
