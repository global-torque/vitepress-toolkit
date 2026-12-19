# Repository guide

## Ownership

This package owns reusable VitePress content, metadata, SEO, sitemap, and build helpers. Site-specific content, product policy, and deployment belong to consuming sites.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply `open-source-quality-steward` in your own session for reusable package or public API work.

## Framework and technical-review evidence

For VitePress integration or build behavior, read focused VitePress docs for the version resolved by the consumer and compare that version with this package's peer range in `package.json`. For Vue-facing behavior, check the consumer's resolved Vue version and read its matching docs; this package does not own the consuming site's framework pins. Every technical role, including architecture and technical reviewers, follows the workspace Framework documentation and skill evidence rule in its own session and records actual skill IDs, exact references and pins, and the concrete constraint or reuse decision each informed. Load focused Vue skills only when the changed boundary uses Vue behavior. Missing required evidence makes a technical review inconclusive under the workspace Technical review evidence rule.

## Source map and contracts

`src/index.ts` is the package-root entry and maps to `dist/index.js`; `src/content.ts` is the feature module exposed through the `./content` subpath. `src/`, `docs/`, and `scripts/` contain implementation, public documentation, and package validation. Keep APIs site-agnostic and preserve VitePress route and build behavior.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run api:check`, `pnpm run package:lint`, and `pnpm run content:check`. Do not run `format:write` or install dependencies.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility                                | Agent source                        |
| ----------------------------------------------------- | ----------------------------------- |
| Primary-owned steps and decisions                     | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout`                             |
| Approved review remediation                           | `fixer`                             |
| Specialist review (optional)                          | `review`                            |
| Independent report synthesis                          | `review-consensus`                  |
| Repository verifications                              | `ts_vue_check`                      |
| Execute required checks                               | `ts_vue_check`                      |
| Review-fix verification only                          | `verify`                            |
| Test-value review                                     | `test-value-review`                 |
