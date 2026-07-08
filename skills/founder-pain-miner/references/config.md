# Config

Set these once. Everything else works out of the box.

## Communities to read

Defaults, chosen because they are where people building with ai congregate:

- r/vibecoding
- r/SaaS
- r/AI_Agents

Swap or add your own. Three to five is the sweet spot. More than that dilutes the cross-community signal, which is the most valuable one. Keep them public and read-only, and never point this at private, clinical, or otherwise sensitive communities.

## Voice

How drafted hooks should sound. If you have a voice guide, name it here and the skill applies it. If not, the default is:

- plain and specific, no hype, no corporate jargon,
- lead with the concrete incident rather than an abstract claim,
- short and human, the way you would explain something to a smart friend.

## Your own products (optional, off by default)

Leave this empty and the promote disposition never fires, which is the right default for a shared tool.

If you want the miner to flag when a pain maps to something you have built, list your products here, one per line, as `name: the pain it solves`. Example:

```
# my-product: turning a messy process into a repeatable one
```

The miner will only suggest promoting a product when a theme clearly matches one you listed, and even then it drafts a soft, value-first note, never a hard sell.
