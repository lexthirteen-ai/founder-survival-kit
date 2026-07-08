# Clustering and scoring

How raw posts become 5-8 ranked themes. The point is to reward pains that recur and to refuse to be fooled by a single viral thread.

## Step 1: cluster into themes

A theme is a recurring pain, phrased as the problem the founder has, not the topic they posted about.

- Good theme: "ai coding tools lose context on large projects and silently break working code."
- Not a theme: "Cursor" (a topic), or one post titled "Cursor deleted my file" (a single incident).

Rules:
- Merge posts that describe the same underlying pain even when they name different tools.
- A theme needs at least two independent posts, or one very large post whose pain clearly echoes a pain seen in prior weeks or another community.
- Discard one-offs, launches, and flexes.

## Step 2: score each theme (0-10)

Sum three components, then a history bonus. Keep the arithmetic in the report so the number is honest.

**Frequency (0-4):** how much the pain recurs and how much heat it drew.
- 1: one post, modest engagement.
- 2: two or three posts, or one high-engagement post.
- 3: several posts, or clear repetition across a thread's comments.
- 4: the pain is all over the week, multiple high-engagement posts.

**Recency (0-3):** freshness inside the 7-day window, weighted toward "rising right now."
- 1: toward the older edge. 2: solidly within the week. 3: climbing in the last day or two.

**Cross-community recurrence (0-3):** the strongest signal that a pain is real and general.
- 0: one community only. 2: two communities. 3: three or more.

**History bonus (up to +2, cap total at 10):** check `data/theme-history.md`.
- +1 if it also appeared last week, +2 if it appeared two or more prior weeks.

## Step 3: rank and cut

- Sort by total, high to low. Keep the top 5-8.
- If fewer than 5 clear the "real recurring pain" bar, report fewer and say so. Do not pad with one-offs.
- Break ties with cross-community recurrence first, then recency.

## Anti-virality check

For any theme scoring high mostly on one post's engagement, ask: would this rank without that single thread? If not, drop its frequency by 1 and note it. Recurrence, not virality, earns a high rank.
