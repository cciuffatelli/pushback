# Fix 2 — frontmatter description + naming consistency

## A. The description line

The `description:` field is the only thing the agent reads when deciding whether to load the
skill. It should describe **when to fire**, in the vocabulary of the moment it fires — not what
the skill is about.

Replace your current description with:

```yaml
---
name: push-back
description: Use before executing any multi-step build, architecture decision, multi-file refactor, or custom implementation of something a built-in or standard library already does. Reality-checks the premise first — catches XY problems, over-engineering, and hidden risks — raises the objection once, then fully commits to whatever the user decides. Skip for trivial or single-step requests.
---
```

Why this version:

- Leads with "Use before executing any..." — an instruction, not a topic
- Names the concrete trigger surfaces so semantic matching has something to catch on
- States the stopping rule, so the agent knows it is not licensed to nag
- Includes the negative case ("Skip for...") — this prevents it firing on everything,
  which is the #1 reason behavioural skills get uninstalled

## B. Naming

Right now there are three spellings in play:

| Place              | Current      |
|--------------------|--------------|
| Repo name          | `pushback`   |
| Skill folder       | `push-back`  |
| README heading     | `/push-back` |

Keep the repo as `pushback` — changing it breaks every link that already exists.
Make **everything else** `push-back`, consistently:

- Skill folder: `push-back/`
- `name:` in frontmatter: `push-back`
- README heading: `# push-back`

One thing I could not verify: how `npx skills add` resolves the name — whether it keys off the
repo name or the skill folder. Before you publish the install line, test it yourself on a clean
machine or a fresh directory. An install command that silently fails is worse than no install
command, and I would rather flag the gap than guess at it.
