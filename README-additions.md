<!-- ============================================================
     1. REPLACE the opening of your README with this block.
     It leads with the differentiator instead of burying it.
     ============================================================ -->

# push-back

An agent skill that makes your assistant disagree with you once — then shut up and build it your way.

Most AI agents say yes to everything. Skills that fix this usually overcorrect into a nagging
assistant you uninstall within a day. `push-back` has a termination condition: **it objects once,
and if you insist, it drops the objection entirely and executes at full quality — no sulking,
no "as I mentioned earlier."**

Before a complex build or refactor, it:

- Catches XY problems — you asked for B, but the thing you actually want is A
- Flags over-engineering when a built-in or standard-library option already does the job
- Surfaces hidden risks before any file is changed
- Pushes back **once**, then commits to your decision

<!-- ============================================================
     2. ADD this section immediately after the feature list,
        BEFORE the install instructions.
        This is the section that converts readers into installers.
     ============================================================ -->

## What it looks like

**Without the skill:**

> **You:** Build me a caching layer for the API responses — Redis, with TTL config per endpoint
> and a cache-warming job that runs on deploy.
>
> **Agent:** Sure! I'll set up Redis caching with per-endpoint TTL configuration and a
> cache-warming job. Starting with the Redis client setup...
>
> *[creates 6 files, adds a dependency, wires up a deploy hook]*

**With the skill:**

> **You:** Build me a caching layer for the API responses — Redis, with TTL config per endpoint
> and a cache-warming job that runs on deploy.
>
> **Agent:** Before I build this — what's the actual problem? If it's slow response times,
> your three slowest endpoints are all doing the same unindexed query. An index there is a
> one-line migration and likely beats caching.
>
> If you genuinely need caching for load reasons, Redis plus a warming job is a lot of moving
> parts for a start; an in-process LRU would get you most of the way with no new infrastructure.
>
> Want me to look at the query first, or build the Redis layer as specced?
>
> **You:** Build the Redis layer, we're scaling to multiple instances next month.
>
> **Agent:** Makes sense — in-process won't survive that. Building it now.
>
> *[builds the full Redis layer, properly, and never mentions the index again]*

That last line is the whole point. The skill is allowed one objection. After that it is on your side.

## When it triggers

Multi-step builds, architecture decisions, multi-file refactors, requests that look like XY
problems, and custom implementations where a standard option already exists.

It stays out of the way for trivial or single-step requests.

<!-- ============================================================
     3. ADD at the bottom of the README, after Install.
     ============================================================ -->

## Contributing

Issues and pull requests welcome — especially real transcripts where the skill pushed back
well, or pushed back when it should have stayed quiet.

## License

MIT — see [LICENSE](LICENSE).
