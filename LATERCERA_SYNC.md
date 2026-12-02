# La Tercera Column Sync

Automates adding Javier Sajuria's La Tercera opinion columns to the Hugo site as Posts.

---

## How it works

Two files are needed:

- **`.github/scripts/sync_latercera.py`** — scrapes the author page, finds columns not yet on the site, extracts each column's text, and writes Hugo markdown posts.
- **`.github/workflows/sync_latercera.yml`** — GitHub Actions workflow that runs the script every Wednesday at 10:00 UTC (7am Chile time, in summer; 6am in winter) and commits any new posts back to the repo. It can also be run by hand from the repo's **Actions** tab (**Run workflow**).

Each new column becomes two files in `exampleSite/content/posts/`:
- `YYYY-MM-DD-SLUG.md`
- `YYYY-MM-DD-SLUG.es-cl.md`

Both have identical content, so the post appears in the English and Spanish versions of the site. `SLUG` is the last segment of the La Tercera URL. Posts use `categories = ["Press", "Spanish"]` and `tags = ["La Tercera"]`, and end with a reference-style link (`[1]`) back to the original article.

Commits made by the workflow are titled `Add new La Tercera columns [automated]`. Pushing to the repo triggers a Netlify rebuild.

---

## Script steps

1. **Existing slugs.** Reads `exampleSite/content/posts/*.es-cl.md`, strips the date prefix and suffix, and builds a set of slugs already on the site.
2. **Author page.** Fetches `https://www.latercera.com/autor/javier-sajuria/` and collects every link containing `/opinion/noticia/`.
3. **Skip known columns.** Any link whose slug is already on the site is skipped.
4. **Fetch each new article** (with a browser-like User-Agent, 1 second between requests):
   - Title, publication date and **author** come from the page's JSON-LD `NewsArticle` block.
   - **Byline check** (see below).
   - Body text comes from the Arc XP `content_elements` JSON embedded in the page, which keeps paragraph breaks. Links, bold and italics are converted to markdown. If that fails, it falls back to the `<p>` tags inside the article element.
5. **Write the posts** for any article that passed. If nothing new, it exits without changes and the workflow commits nothing.

---

## Byline check

The author page also lists recommended and most-read columns by **other writers**. The first version of the script assumed every `/opinion/noticia/` link was Javier's, and it published two columns by Michèle Labbé under his name (removed in November and December 2026).

`fetch_article` now reads the JSON-LD `author` field and skips the article unless it credits Javier. It accepts a match on either:
- the author-page slug `javier-sajuria` in the author's `url`, or
- the exact name `Javier Sajuria` (case-insensitive).

If an article lists several authors, it is accepted when any of them matches, so co-authored columns still pass. Skipped articles are logged as `SKIPPING <url> (by <name>)` in the Actions log.

Because skipped articles are not written to disk, they are re-fetched and re-checked on every run. That is harmless but expected to appear in the logs each week.

---

## Running locally

Dependencies are `requests` and `beautifulsoup4`. The repo's `.venv` is broken, so create a fresh one:

```bash
python3 -m venv /tmp/lt-venv
/tmp/lt-venv/bin/pip install requests beautifulsoup4
cd /path/to/website-github
/tmp/lt-venv/bin/python .github/scripts/sync_latercera.py
```

Run it from the repo root: `POSTS_DIR` is a relative path. The script only writes files; it does not commit or push.

---

## Troubleshooting

- **A wrong column appears on the site.** Check the article's JSON-LD author. If the check let it through, tighten `is_own_byline`. Then delete both `.md` and `.es-cl.md` files for that post and push.
- **A genuine column is missing.** La Tercera's author page only lists recent columns, so run the sync at least weekly. Run it locally to see why it was skipped: byline mismatch, missing title/date, or no extractable body text each print a `WARNING` or `SKIPPING` line.
- **Bodies come back empty or oddly formatted.** La Tercera may have changed its page structure (the Arc XP `content_elements` blob). Inspect the article HTML and adjust the extraction in `fetch_article`.
- **Workflow fails on push.** The workflow needs `permissions: contents: write`, already set in the YAML.
- **Pushing from your own computer** needs a GitHub personal access token (classic, `repo` scope) or the GitHub CLI; with the macOS keychain helper enabled, git remembers it after the first use.

---

## Backup

The documentation and the sync files are copied to `~/Documents/website-github-docs/` at the start of each Claude Code session in this project (see `.claude/sync-docs-backup.sh`), so a local copy exists outside Dropbox.
