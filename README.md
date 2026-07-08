# Founder Survival Kit

Skills for the hard parts of building, now that ai made the building easy.

A pack of small, focused skills for the moments a founder actually gets stuck. Each one answers a single recurring problem, and together they cover the lifecycle of shipping something with ai and getting people to use it.

## The idea

Every pain in here is the same shift wearing different clothes. ai made writing the code trivial, so the founder's real work moved to everything around the code: knowing what is worth building, not losing it, understanding it, securing it, testing it, getting the first users, launching it, and staying hard to copy.

That is not eight problems. It is one, and this kit is organized around it in four tiers.

```
1 · sense      what founders actually need        (founder-pain-miner)
2 · build safe build it without losing or breaking it
3 · get users  the first users, and a real moat
4 · grow       turn every step into build-in-public proof
                                   │
        trust compounds into the one moat a clone cannot copy
                                   ▼
                         (loops back to tier 1)
```

See [docs/system-map.md](docs/system-map.md) for the full walkthrough and diagram.

## The skills

### Tier 1 · sense
- **[founder-pain-miner](skills/founder-pain-miner)** — weekly, reads founder subreddits, ranks the recurring pains, and turns them into content angles and keyword ideas. The sensor that tells you what to work on, and when it keeps finding a pain nothing in the kit covers, it proposes the kit's next skill.

### Tier 2 · build it without losing or breaking it
- **[save-your-work](skills/save-your-work)** — a fifteen-minute safety net so a bad afternoon never costs you a project.
- **[make-ai-code-legible](skills/make-ai-code-legible)** — understand and document the code an ai wrote for you, before the day it breaks.
- **[prelaunch-security-pass](skills/prelaunch-security-pass)** — a plain-language security check for vibe-coded apps before real users and real logins arrive.
- **[ship-it-for-real](skills/ship-it-for-real)** — turn "it worked when I tried it" into a repeatable check that survives real users.

### Tier 3 · get the first users, and a real moat
- **[first-ten-users](skills/first-ten-users)** — a distribution habit that runs alongside the build, so the thing you ship has somewhere to land.
- **[launch-that-converts](skills/launch-that-converts)** — plan the month before the launch, because that is what decides launch day.
- **[moat-finder](skills/moat-finder)** — a defensibility audit that separates what a clone can copy from what it cannot, and tells you where to spend.

### Tier 4 · grow
- **[build-in-public-engine](skills/build-in-public-engine)** — turn each of the steps above into honest build-in-public content, which is how the audience and trust get built in the first place.

## How to use it

These are [Claude skills](https://docs.claude.com/en/docs/claude-code/skills). Each skill is a folder with a `SKILL.md` that Claude reads and follows.

```
git clone https://github.com/lexthirteen-ai/founder-survival-kit.git
```

- **In Claude Code or the desktop/web app:** install the skills through Settings, Capabilities, or point a skill installer at this folder.
- **On their own:** every `SKILL.md` is readable as a plain playbook. You can run one by hand by opening it and following the steps.

Nothing here needs an api key, a paid scraper, or an account. Storage defaults to a local file, so you can clone this and run it in a few minutes.

## Design principles

- **One pain per skill.** A skill you can explain in a sentence is a skill people use.
- **Thin, not clever.** Each one does the smallest useful thing. No frameworks to learn before you get value.
- **Product-free and portable.** Nothing here sells you anything or locks you in. Where a skill could point at your own product, that hook is off by default and you fill it in yourself.
- **Value first.** These inform your own work. If you take any of this to a community, keep it heavily value-first with anything you are promoting trailing softly.

## Attribution and license

Built by [charmthirteen](https://charmthirteen.com), generalized from frameworks and build-in-public work so anyone can use it. [MIT licensed](LICENSE) — take it, adapt it, ship with it.

## Status

Early release. Every skill has been validated by hand, but this is young — expect rough edges, and open an issue if one snags you.

The kit is also built to grow. The miner's fourth disposition proposes a new skill whenever a high-scoring pain keeps recurring and nothing in tier 2 or 3 covers it, so the set of nine is a starting lineup, not a ceiling.
