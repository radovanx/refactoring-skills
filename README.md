# refactoring-skills

Three agent skills for [skills.sh](https://skills.sh) that apply the classic refactoring vocabulary (code smells, mechanical techniques, and design patterns) during everyday coding work. Universal format: works across Claude Code, Codex, Cursor, OpenCode, and 40+ other agents.

| Skill | When to use |
|---|---|
| **smell-check** | Scan a file, diff, or directory and label findings by smell name. Analysis only, no edits. |
| **apply-technique** | Execute one named mechanical refactoring from the catalog (Extract Method, Inline Class, Replace Conditional with Polymorphism, and the rest — see `skills/apply-technique/references/catalog.md`) with a call-site sweep and post-edit typecheck. |
| **pattern-justify** | Challenge whether a design pattern is justified. Forces naming the current smell it resolves, counting real vs. hypothetical callers, and checking for a simpler alternative. |

## Install

Install all three skills globally (available across all projects):

```bash
npx skills add radovanx/refactoring-skills --all -g
```

Install a single skill:

```bash
npx skills add radovanx/refactoring-skills --skill smell-check -g
```

Install to the current project instead of globally (drop `-g`):

```bash
npx skills add radovanx/refactoring-skills --all
```

Requires the `skills` CLI from [vercel-labs/skills](https://github.com/vercel-labs/skills). Works with Claude Code, Codex, Cursor, OpenCode, and other agent harnesses that consume the Agent Skills format.

## Usage

Once installed, invoke from your agent chat:

- `/smell-check src/payment.php` — scan a file
- `/smell-check` — auto-scans the current branch diff
- `/apply-technique "Extract Method" src/foo.ts#42-98`
- `/pattern-justify Strategy src/checkout/`

Or use natural language — the skills auto-trigger on phrases like "what smells in this file", "inline this class", "is the Factory here justified".

## Philosophy

Each skill encodes one rule the original catalogs also teach:

1. **smell-check** — label before prescribing. Naming the smell is cheaper than re-inventing a fix.
2. **apply-technique** — one technique per invocation, no drive-by edits. The commit should show the transformation and nothing else.
3. **pattern-justify** — a design pattern must resolve a **current** smell, not a hypothetical future one. Default to the simpler alternative when unsure.

## Vocabulary source

The smell, technique, and pattern names used by these skills come from established industry literature:

- **Code smells and refactoring techniques** — Martin Fowler, *Refactoring: Improving the Design of Existing Code* (1999, 2nd ed. 2018), with contributions from Kent Beck, Don Roberts, William Opdyke, and others.
- **Design patterns** — Gamma, Helm, Johnson, Vlissides (the "Gang of Four"), *Design Patterns: Elements of Reusable Object-Oriented Software* (1994).

[**Refactoring.Guru**](https://refactoring.guru) by Alexander Shvets is a popular web reference that organizes and illustrates this catalog. Links throughout these skills point to canonical Refactoring.Guru pages for mechanical how-to details. All descriptions in this repository are original paraphrases; no Refactoring.Guru prose or illustrations are reproduced.

See [`NOTICE`](NOTICE) for third-party attribution.

## License

[MIT](LICENSE) for the skill definitions in this repository. Third-party vocabulary and canonical URLs retain their original authors' rights — see `NOTICE`.

## Contributing

Issues and PRs welcome. The three skills deliberately stay narrow — if you have an idea for a different refactoring skill, open a new skill directory under `skills/` rather than expanding the scope of an existing one.
