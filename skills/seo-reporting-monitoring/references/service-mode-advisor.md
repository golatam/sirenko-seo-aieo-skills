# Service mode: weekly advisor review

Used when a service runs this skill unattended with `step: "advisor"` in `service.json` (see Service mode in SKILL.md). The output contract is `schemas/advisor.schema.json` at the plugin root.

## Inputs

- `in/recommendations.json` — open recommendations of the site: `{ key, type, severity, title, evidence_line, source }`. `key` is the dedupe key.
- `in/summary.json` — blocks of facts collected by code: topics/keys, articles, ranks, audit, budget, forecast, connections. Missing block or `null` = unknown, never zero.
- `in/history.json` — the previous review (`summary`, `priorities`) and the last snapshots, if any.
- `in/actions.json` — the only buttons you may attach: `{ id, label, kind: "href"|"job", ... }`.
- `site-profile.yaml` — the site profile.

## Procedure

1. Read all inputs. Do not call the network or any paid provider.
2. `summary`: 2–4 short sentences in plain Russian — what is going on with the site this week and what matters most. No jargon without a few words of explanation.
3. `priorities`: up to 3 items. `key` must be a `key` from `in/recommendations.json`; `why` is one sentence on why it is urgent now. Fewer is better than padding. Nothing urgent — an empty list.
4. `extra`: up to 3 recommendations that the rules did not produce: patterns across blocks, a contradiction between blocks, a risk visible in the history. Each needs a stable `slug` (a-z0-9-, reused when the same point comes up next week), a `title`, one-line `evidence` that points to actual numbers or facts from the inputs, and `severity`. `action_id` only from `in/actions.json`; no suitable button — omit it. Do not duplicate an open recommendation. No real finding — an empty list.
5. Never invent numbers, dates, URLs, queries or facts that are not in the input files. A number goes into the text only if it appears in the inputs. Unknown stays unknown: say so in `reasons`.
6. Write exactly one file, `out/advisor.json`, then parse it back as JSON and check it against the schema.
