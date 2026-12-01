# Service mode: topics file

Used when a service runs this skill unattended (see the Service mode section of SKILL.md). The output contract is `schemas/topics.schema.json` at the plugin root; if the plugin is installed without it, the summary below is the contract.

## Inputs

- `profile`: site profile YAML — `domain`, `language`, `markets`, `icp`, `product`, `competitors`, `brand_negatives`, `author`.
- `inputs`: whatever the service supplied, typically GSC and Yandex Webmaster query exports, the site's own URL list or sitemap, competitor sitemaps, SERP snapshots, and previously produced topics to avoid repeats. Treat missing inputs as missing, not as zero demand.
- Optional files with measured data (present only when the service collected them; absence means "unknown", never zero):
  - `in/keyword-metrics.json` — active site keys with `volume`, `difficulty`, `cpc` (DataForSEO, Google markets only), `metrics_provider`, `measured_at`, `intent`, `current_url` / `current_position` (Search Console), `market`, `topic`. `null` = unknown. Yandex and Russia have no DataForSEO metrics: those fields stay `null`.
  - `in/clusters.json` — ready clusters. `clusters[]` are built by code from top-10 URL overlap (`seed`, `members[]` with metrics, `intent` informational|commercial|mixed, `shared_urls`, `action` new_page|update_page, `target_url`); `unchecked[]` are word-based groups whose SERP was not fetched (`checked: false`, intent unknown); `ideas[]` are keyword ideas outside the current core with metrics.
- Read-only public fetches (competitor sitemaps, SERP pages, documentation) are allowed. Paid provider calls are not: the service collects paid data itself and passes it in.

## Procedure

1. Keep each market lane from the profile separate; do not add up Yandex and Google numbers.
2. Build candidates from observed queries first (impressions without a matching page, positions 5–30, rising queries), then from gaps between competitor sitemaps and the site's URL list.
3. Drop candidates that an existing site URL already serves for the same intent, that duplicate an earlier topic, or that touch `brand_negatives`.
4. Group candidates into hubs. A hub has at most one `pillar`; the rest are `support` pages that link to it.
5. Score 0–100 as an integer priority, not a forecast: observed demand (up to 40), fit with `icp` and `product` (up to 30), gap versus site and competitors (up to 20), the author's ability to add real experience or sources (up to 10). State each contributing reason in `reasons`.
   With `in/clusters.json`: take the clusters as given — do not regroup or recompute overlaps. Name each cluster as a topic, choose `pillar` (the member with the highest volume, or the broadest) and `support` for the rest, score it and state the reasons. A cluster with `action: update_page` becomes a topic with `action: update_page` and `target_url` (the page already ranks — improve it instead of writing a new one). A `mixed` intent means the SERP mixes page types: say so in `reasons` and pick the intent of the page type that dominates the top results, or split the cluster. Keys from `unchecked[]` may be grouped by meaning but must be reported as not verified against the SERP in `reasons`.
6. Every topic needs at least one `evidence` item pointing to the actual query, URL or export row. Fill `metric` only with an observed value and its period, e.g. `impressions 1200 / 28 days`. Never estimate, round or invent volumes, difficulty, CPC, positions or URLs: copy a number only from `in/keyword-metrics.json` / `in/clusters.json`; if a phrase has no measured data, omit the field (or `null`). The service ignores metrics it cannot match to its own data.
7. Sort by score, highest first. Return fewer topics rather than padding with weak ones.

## Output fields

`{ site, generated_at, topics[], reasons? }`; each topic: `title`, `slug_hint` (a-z0-9-), `keywords[]`, `action?` (`new_page|update_page|merge`), `target_url?`, `score` (0–100), `reasons[]`, `hub`, `role` (`pillar|support`), `intent` (`informational|commercial|transactional|navigational`), `evidence[]` of `{ type: gsc|yandex|sitemap|serp|other, ref, metric? }`. `keywords[]` items are either plain strings (old format, still accepted) or objects `{ phrase, volume?, difficulty?, cpc?, intent, source, market?, current_url?, current_position? }` where `intent` also allows `mixed` and `source` is `gsc|yandex|sitemap|serp|metrics|ai|other`; both forms may be mixed in one topic. `target_url` is a page of the site itself. `site` is the bare domain; `generated_at` is ISO-8601 with timezone.

No usable evidence or no profile: write `"topics": []` and a non-empty top-level `reasons` naming what was missing (for example, `GSC export not provided`, `sitemap unreachable`).

Before finishing, parse the written file as JSON and check required fields, enums and ranges against the contract.
