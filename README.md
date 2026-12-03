# Build Your Own Paid Internship Finder

A free, beginner-friendly guide by **AI with Unnati**. It shows how to make a KOOKO skill that finds paid internships, puts them in a spreadsheet and builds a dashboard.

Live: https://unnati-23.github.io/paid-internship-finder-guide/

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole guide: content, styles and the small script for the prompt builder, copy buttons and checklist |
| `config.js` | **The only place the KOOKO campaign link is set.** Every "Open KOOKO" button reads `kookoUrl` from here |

## Changing the KOOKO link

Open `config.js` and replace the value of `kookoUrl`. Paste it exactly as given, including all tracking parameters. If the value is empty or still says `PASTE_`, the buttons show "KOOKO link coming soon" instead of a broken link.

## Preview locally

From this folder, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

You can also open `index.html` directly. Copy buttons may fall back to "select the text" mode on `file://` pages, because some browsers only allow clipboard access on `https://` or `localhost`.

## Deploy to GitHub Pages

The site is plain static files with relative paths, so it works from the repo root with no build step.

1. Push to the `main` branch of `Unnati-23/paid-internship-finder-guide`.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then save.
4. Wait a minute or two, then open https://unnati-23.github.io/paid-internship-finder-guide/

Or with the GitHub CLI:

```bash
gh api -X POST repos/Unnati-23/paid-internship-finder-guide/pages -f "source[branch]=main" -f "source[path]=/"
```

## Privacy

No login, payment form, analytics, cookies or data collection. What visitors type in the prompt builder stays in their browser and is inserted as plain text.
