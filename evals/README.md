# Evaluations

Three scenarios per skill, following the schema from the [Agent Skills best-practices guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). There is no built-in runner; the JSON files are source-of-truth for expected behavior and can be fed into any harness you build.

| File | Tests |
|---|---|
| [`smell-check.jsonl`](smell-check.jsonl) | 3 scenarios — single file, diff, directory |
| [`apply-technique.jsonl`](apply-technique.jsonl) | 3 scenarios — Extract Method, Inline Class, Replace Nested Conditional with Guard Clauses |
| [`pattern-justify.jsonl`](pattern-justify.jsonl) | 3 scenarios — speculative Factory, justified Strategy, borderline Observer |

Each line is one eval. Fields:

- `skills` — which skill(s) should be active
- `query` — the user prompt
- `expected_behavior` — a rubric the harness (or a human reviewer) checks against the run output

These are deliberately small. Extend them as real usage surfaces gaps.
