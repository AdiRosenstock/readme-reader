# README Preview

A single-file Markdown editor that shows you what your README will look like as a rendered file — for anyone who has ever pushed a commit just to see whether a table lined up.

Type or import Markdown on the left; the right pane renders it inside a replica of a repository file card, so you are previewing the README in roughly the context where people will actually read it.

## Getting started

There is no install, no build step, and no server.

1. **Download [`index.html`](index.html)** — one file, about 29 KB.
2. **Double-click it.** It opens in any modern browser.
3. Start typing, or click **Import .md** to load a file you already have.

That is the whole setup. If you would rather clone the repo:

```bash
git clone https://github.com/AdiRosenstock/readme-reader.git
cd readme-reader
open index.html        # macOS
# xdg-open index.html  # Linux
# start index.html     # Windows
```

> [!NOTE]
> Because it is a plain local file, you can keep a copy on a USB stick, email it to yourself, or drop it in a shared folder. It has no dependencies on the directory it sits in.

## Features

- **Live preview** — the rendered pane updates as you type
- **Import** — pick a `.md` file with the button, or drag and drop one anywhere on the page
- **Export** — copy the Markdown to your clipboard, or download it as `README.md`
- **Autosaved drafts** — your work is restored when you reopen the page
- **Light and dark themes** — toggled from the top bar, and remembered
- **Heading outline** — a dropdown in the file card header that jumps to any section
- **Alert callouts** — `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`
- **Task lists, tables, and code highlighting** — including the editable `owner / repo` breadcrumb above the card
- **Counts** — words, characters, lines, and estimated reading time

Markdown support covers the usual GitHub-flavored set:

| Feature | Supported | Notes |
| --- | :---: | --- |
| Headings, lists, emphasis | ✅ | With hover anchor links on headings |
| Tables | ✅ | Scroll horizontally when too wide |
| Fenced code blocks | ✅ | Syntax highlighting via highlight.js |
| Task lists | ✅ | Rendered as disabled checkboxes, as on a repo page |
| Alert callouts | ✅ | All five types |
| Inline HTML | ⚠️ | Sanitized — see [Privacy](#privacy) |
| Emoji shortcodes (`:tada:`) | ❌ | Not expanded; paste the emoji directly |

## How it works

The entire app is one HTML file with vanilla JavaScript — no framework, no bundler, no `package.json`. It pulls three libraries from [cdnjs](https://cdnjs.com) at runtime: **marked** parses your Markdown into HTML, **DOMPurify** sanitizes that HTML before any of it reaches the page, and **highlight.js** colors fenced code blocks. Your draft — along with the theme and the breadcrumb text — is written to `localStorage` under the key `readme-preview:draft`, which is why reopening the file brings your work back.

## Limitations

> [!IMPORTANT]
> The three libraries load from a CDN, so **the page needs an internet connection the first time it loads.** After that your browser will usually have them cached, but that is a cache, not a guarantee — clearing site data or a long gap between visits can require another online load. If the libraries fail to load, the editor still works and your text is safe; only the rendered preview is unavailable.

A few other things worth knowing:

- The preview is a close approximation of how a README renders, not a byte-exact reproduction.
- Emoji shortcodes are not expanded.
- Drafts live in one browser on one machine. They do not sync, and clearing site data clears them.

## Privacy

Everything happens in your browser. There is no server, no account, no analytics, and no telemetry — the app makes no network requests of its own beyond fetching those three libraries on load. Your Markdown is never uploaded anywhere; it goes from the textarea to the preview pane and into `localStorage` on your own machine, and nowhere else.

## Contributing

Issues and pull requests are welcome. One constraint shapes everything here: **this stays a single, dependency-light HTML file.**

Please do not propose changes that:

- split the file into separate `.css` / `.js` files
- add a build step, bundler, or `package.json`
- introduce a framework
- add analytics, tracking, or any outbound network calls

Adding a fourth runtime dependency is a real trade-off rather than a flat no — make the case in an issue first. Bug fixes, rendering-fidelity improvements, and accessibility work are all fair game. Before opening a PR, open `index.html` from your filesystem and confirm it still works with no server.

## License

Released under the [MIT License](LICENSE). © 2026 AdiRosenstock.

---

*Not affiliated with or endorsed by GitHub. "GitHub-flavored Markdown" refers to the [publicly documented spec](https://github.github.com/gfm/).*
