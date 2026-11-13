# Sethmojis

Seth, drawn in the Gholson's Follies cast style, re-performing reaction memes as Slack emojis.
Each meme has a 128px emoji, a side-by-side with the original, and a full-size version.

The site is static and lives in `docs/`. GitHub Pages serves it.

## Add or change a meme

1. Put the files in `docs/` as `<name>-seth<suffix>`. The suffix `""` is the emoji (.gif or .png).
   The other suffixes are `-comparison`, `-full` and `-hires`. Any other suffix is an extra.
2. Run `python3 build.py`. It rebuilds `docs/index.html` and gives a new meme its date in `sethmojis.json`.
3. Commit and push.

`sethmojis.json` holds what the files cannot: the blurb, the notes, the `retired` list, the meme
generator `templates`, and `added` (the date of each meme, which sets the page order).
To retire a meme, add it to `retired`. Do not delete its files.

The render pipeline (`sethmoji.py`) lives in the-cast repo and needs the GPU worker.
