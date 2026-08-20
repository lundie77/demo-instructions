# Nightgrid Otto Demo — Quick Prompts (v5)

## Demo 1 — Troubleshooting (LIVE)

```text
Why did the latest `threat_intel__feed_ingest__hourly` run fail? Find the root cause. Don't modify anything yet.
```

## Demo 1 — Fix recommendation (LIVE)

```text
How would you fix this?
```

## Demo 2 — Local reviewer (OPTIONAL ONLY)

```bash
astro otto --persona reviewer "Review my uncommitted DAG changes against Nightgrid standards and Airflow/Astro best practices. Do not modify files."
```

## Demo 3 — Full consolidation analysis (PRE-RUN; DO NOT RUN LIVE)

```text
Nightgrid wants to standardize its Airflow estate on the existing Threat Intelligence Astro Hosted / Airflow 3 platform. Analyze all three repositories in this directory before making a recommendation. Identify Airflow-version and migration work, duplicated orchestration patterns, opportunities for shared custom operators or DAG factories, and any workflows that must remain isolated because of Nightgrid's restricted-workload policy. Recommend a phased plan for migrating all eligible workflows to the shared Astro Hosted deployment. Do not modify files.
```

## Demo 3 — Recommended live follow-up (OPTIONAL)

```text
Based on this analysis, what are the top three actions Nightgrid should take first, and why?
```

## Demo 3 — Alternate live follow-up (OPTIONAL)

```text
Which duplicated patterns should become shared reusable components, and which DAGs should remain separate because their business logic is genuinely different?
```
