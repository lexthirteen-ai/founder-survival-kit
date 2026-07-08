# Retrieval

How to pull the past 7 days of pain from each community, read-only, no paid scraper.

## Order

Try each step; fall through only when a step is blocked or thin.

1. **Direct fetch of the public listing.** Many communities expose a read-only view with no login. For Reddit, the lightweight `old.reddit.com` view works well: `https://old.reddit.com/r/<community>/top/?t=week` and `/rising/`. Fetch the page and read the posts.
2. **Public JSON, where available.** Reddit exposes JSON by appending `.json`, e.g. `https://www.reddit.com/r/<community>/top.json?t=week&limit=50`, and any thread's comments via `<permalink>.json`. Cheaper to parse when it is not rate-limited.
3. **Web search to cross-check.** Use search to confirm a pain recurs and to catch threads the listing missed, e.g. `site:reddit.com/r/<community> <pain phrase>`.
4. **Browser connector (fallback).** When direct fetch is blocked (common), drive a Chromium browser (Chrome, Brave, or similar) through a browser tool: open the listing, read the page text, and extract post title, score, comments, and permalink. Do not log in, vote, or comment. Close the tab when done.

> Note: in some environments plain fetching of reddit is blocked outright and dated site-searches return little. If so, go straight to the browser connector for the listings and use web search only to cross-check recurrence.

## Courtesy rules

- Read-only. No voting, commenting, posting, or logging in.
- Keep request volume modest. Prefer one top-of-week call per community over dozens of thread calls. Fetch full comments only for posts that already look like theme candidates.
- Respect each community's rules and terms. If a page is login-walled, skip it rather than working around the wall.
- If you get rate-limited, back off and lean on search rather than hammering the endpoint.

## What to capture per post

For every post that clears the noise floor (more than a handful of upvotes or comments, and describes a problem rather than a launch or a flex):

- title
- full permalink
- upvotes and comment count
- date, to confirm it is inside the 7-day window
- the community it came from
- one or two short verbatim quotes where the person names the pain

Skip launches, revenue flexes, hiring posts, pure self-promotion, and memes. Those are not pain.
