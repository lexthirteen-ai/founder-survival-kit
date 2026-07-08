# Dispositions and output

Every theme gets one disposition, then the report is written.

## The dispositions

Default to **content angle**. Escalate only when the rule is met.

### Content angle (default)
The pain is a good story or teaching angle. Draft a single opening hook, in your voice, that names the pain and promises a specific, non-hype take. Lead with the concrete incident from the evidence.

### Keyword idea
The pain is phrased the way a founder would type it into a search bar, so it is worth a page or article. Draft a keyword row (see below). Favor the long-tail, a real question with low competition, not a head term. A theme can be both a content angle and a keyword idea; when it is, lead with the angle in the report and still log the keyword.

### Promote your own thing (optional, off by default)
Only fires if you listed products in `config.md` and a theme clearly matches one. Draft a one-line, value-first note: the product, the pain it answers, and the soft angle. Never a hard sell. If you listed no products, this disposition never fires, which is the correct default for a shared tool.

### Propose a new skill
This is how the kit grows. Fires only when all three are true: the theme scores 7 or higher, it has recurred across two or more weekly runs (check `data/theme-history.md`), and no existing tier 2 or tier 3 skill covers the pain. When it fires, append a proposal row to `data/skill-proposals.md` (see below) and flag it in the report. A proposal is a note to the kit's owner, never an auto-built skill; a pain earns a tool by recurring, and a tool earns its place by being built deliberately. A theme with this disposition usually keeps a content angle too, because a pain worth a tool is a pain worth writing about.

## Skill proposal format

Append to `data/skill-proposals.md`, one line per proposal:

```
YYYY-MM-DD | working-name | the pain in one line | tier | evidence links | status
```

- `working-name`: lowercase, hyphenated, in the spirit of the existing skills (one pain, plainly named)
- `tier`: 2 or 3, whichever the pain belongs to
- `status`: starts at `proposed`; the owner moves it to `building`, `shipped`, or `declined`

## Keyword row format

Append to `data/keyword-tracker.csv`. The miner fills the first columns and leaves the rest blank for later research.

```
date_added,query,intent,cluster,evidence_link,frequency_score,status
```

- `intent`: one of definition, compare, best-for, question
- `cluster`: the theme it came from
- `status`: `needs-research` (fill volume and difficulty later before writing)

## Report template

Save to `data/reports/founder-pain-report-<YYYY-MM-DD>.md`.

```markdown
# Founder pain report - <YYYY-MM-DD>

Week of <start> to <end>. Communities: <list>. Posts scanned: <n>. Themes: <5-8>.

## What to write about this week
<the one topic to lead with, drawn from the top theme, one line>

## Ranked themes

### 1. <pain in one line> — score <x>/10
- Disposition: <content angle | keyword idea | promote your own thing | propose a new skill>
- Score: frequency <n> + recency <n> + cross-community <n> + history <n>, capped at 10. <one-line reason>
- Evidence:
  - "<short verbatim quote>" — <link>
  - "<short verbatim quote>" — <link>
- Recurrence: <which communities>; <new this week / seen before>.
- Drafted <angle | keyword | note>:
  > <the drafted artifact>

(repeat for the top 5-8)

## Notes
- Anti-virality adjustments: <which themes, if any>.
- Skill proposals this week: <working names, or none>.
- Watch next week: <optional>.
```

## Theme history

Append one line per theme to `data/theme-history.md`: `YYYY-MM-DD | theme | score/10 | communities`.
