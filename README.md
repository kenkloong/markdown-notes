# Markdown Notes

A tiny, dependency-free Markdown notes app in a **single HTML file**. Write on the left, see a live preview on the right. No server, no account, no build step.

## Features

- Live Markdown preview (headings, lists, code fences, blockquotes, links, bold/italic)
- Multiple notes, with search/filter
- Auto-save to the browser via `localStorage`
- Export any note as a `.md` file
- Works fully offline once opened

## Usage

Open `index.html` in any modern browser, or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

- **+ New note** — create a note
- **Export .md** — download the current note as a Markdown file
- **Delete** — remove the current note (with confirmation)

Notes are stored locally in your browser under the key `markdown-notes-v1`.

## License

MIT
