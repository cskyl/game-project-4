# game-project-4

Placeholder for a new game. **The name is provisional** — it will be renamed
once the concept is decided, which costs nothing while nothing links here yet.

Nothing is committed to yet: not the genre, not the tech stack, not the
platform. That is deliberate. Design comes first.

## Why design first

The previous game in this family ([Dental School Life
Sim](https://github.com/cskyl/game-project-2)) was rebuilt from a frozen design
document rather than grown feature by feature, and the difference showed up in
measurable ways: balance defects were found by a headless test harness before
any content was written against them, and every phase shipped against
assertions rather than vibes. The cost of that approach is entirely up front.
The cost of *not* doing it is content authored against a curve that later turns
out to be wrong.

So the first artifact here is a design document, not a `package.json`.

## What goes here next

1. **The concept** — one paragraph that says what the player does, what the
   tension is, and why anyone would play it twice.
2. **A design document** — systems, state shapes, the balance model, and
   measurable acceptance gates before implementation starts.
3. **The stack**, chosen to fit the design rather than the other way round.

## Available starting points

Two working architectures already exist in this account and either can be
adopted once the design calls for it:

| | what it gives you | fits |
| --- | --- | --- |
| [game-project-2](https://github.com/cskyl/game-project-2) | Vite + React + TypeScript, seeded/reproducible RNG, a 10-bot headless balance harness with assertable gates, bilingual `LocalizedText` content, a content validator, save migration, GitHub Pages auto-deploy | systems-heavy sims where balance needs measuring |
| [phd-game](https://github.com/cskyl/phd-game) | data-driven YAML rulesets; content is authored without touching the engine | text/event-driven games with a lot of content and simpler mechanics |

Starting from scratch is also fine. The point is that it should be a decision,
not a default.

## Status

Empty by design. No stack, no build, no deploy — GitHub Pages is deliberately
not enabled until there is something to deploy.

## License

MIT.
