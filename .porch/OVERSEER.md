# Sethmojis: Overseer notes

## State

Created 2026-11-13 from `/home/wilson/artifacts/sethmojis/` (48 live memes, 1 retired, the drake template).

- Public repo heidihowilson/sethmojis. The site is `docs/`, built by `build.py`, served by GitHub Pages.
- The render pipeline is still `the-cast/local-comfy/sethmoji.py`; its `deliver` writes into this repo's `docs/`.
- `best-friends-jen` is NOT in this repo. It shows Jen, and family stays private until Seth says otherwise.
- Not imported: `candidates/` (raw Tenor source clips).

## Decisions

- Public repo, so the assets live on GitHub long term instead of on wilson's disk.
- Page order comes from `added` in `sethmojis.json`, because a git clone loses file mtimes.

## Next

- Seth decides on `best-friends-jen` (public or not).
- After the site is confirmed live, trash `/home/wilson/artifacts/sethmojis` and the old scratch renders.
