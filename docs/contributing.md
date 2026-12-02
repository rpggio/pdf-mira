# Contributing

**Read [`public/help.html`](../public/help.html) before changing product behavior.** It is the reference for what the product does.

## Verify proportionately

Choose checks by scope, risk, and likely failure modes.

- Copy, attribution, link, or instruction edits: inspect the text, destinations, and diff. No tests or screenshots.
- Behavior changes: run relevant tests and focused browser checks. Add regression coverage for meaningful bugs.
- Broad changes, infrastructure, dependencies, or releases: `pnpm typecheck`, `pnpm test`, `pnpm build`, plus relevant acceptance checks.

Repeat checks only for new changes, failures, or open concerns. Report checks and material gaps briefly. Documentation-only edits need no rebuild or restart.

## Keep the help accurate

Update guidance when behavior, labels, or workflows change enough to make it wrong. Small copy edits need no help change unless the help quotes that text.

- `public/help.html`: full help. Keep contents links and section ids in step.
- `src/components/HelpDrawer.tsx`: quick help. Short entries with `more:` links to full-help sections.
- `public/help/img/`: refresh with `pnpm help:shots` only when a visual or workflow change makes an image misleading, or on request. Inspect the results.
- `README.md` for setup changes; the guide under `docs/` that owns the topic for internals.

`test/help.test.ts` checks links and images, not truth. Write for people reading papers: plain words, short sentences, current behavior, accurate control labels.

## Write docs that agents and people can load selectively

- One topic per file, one home per fact. Link instead of restating.
- Document intent, invariants, and non-obvious decisions. Do not list what each source file contains; the code and file names say that.
- Name a file only when it is the entry point for a concept or rule.

## Conventions

- The reader is read-only: it shows a map and never changes it. No editing, review, or export. `effectiveGraph` only drops dangling links and flags unquoted ones as provisional.
- The authors’ words (PDF highlights) and the AI reconstruction (card text) stay visibly distinct. Guesses, such as estimated locations and inferred relations, are always marked.
- Do not copy code from MIRA-extraction, which has no published license. Read only its output formats.
- Keep personal data, credentials, hostnames, deployment settings, and third-party papers out of the repository. `data/` and `output/` are git-ignored scratch space.
