# Rising Repos Tracker

Daily GitHub stats for rising open source repos. Runs only on GitHub Actions and Pages: no server, no database, no build step. `README.md` explains setup, workflows and forking. This repo is **public**.

## Generated files: never edit by hand

A workflow overwrites them, or a hand edit breaks the history.

| File | Written by |
|---|---|
| `data/<owner>/<repo>/history.json` | `scripts/collect.js`, daily |
| `dashboard.json` and the `AUTOGEN` blocks in `README.md` | `scripts/update-readme.js`, daily |
| `reports/YYYY-Www.md` and the report index | `scripts/weekly-report.js`, once per ISO week |
| `preview.png` | `.github/workflows/screenshot.yml` |

`repos.json` is the watch list. Adding an entry by hand is fine; `scripts/discover.js` appends more every Monday, and the collect run writes `status`.

To change generated text, change the script.

## Commands

```sh
node --test scripts/*.test.js   # all tests, no install needed
```

`collect.js` and `discover.js` call the GitHub API and write files: run them only in Actions, or in a throwaway copy with `GITHUB_TOKEN` set.

## Rules

- Node built-ins only. Puppeteer is installed in the screenshot workflow and nowhere else.
- Past snapshots stay as collected. No backfill, no smoothing, no deleting of repos that disappeared: they get a `status`.
- Headings and table columns in `reports/` are read by other tools. Changing them needs the owner's yes.
- New logic gets a test in `scripts/*.test.js`.
- Code or doc changes get a line in `CHANGELOG.md` under `Unreleased`; daily data commits do not.
- The bot commits to `main` several times a day. Work on a branch and rebase before merging; never commit data files on it.
- Everything here is public: no names of private repos, no local paths, no keys.
