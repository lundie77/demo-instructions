# Nightgrid Otto Demo — Presenter Guide (v5)

## How to read this guide

Use these labels while presenting:

- **🗣 SAY** = words to say out loud to the customer/panel
- **⌨️ COPY / PASTE** = exact text or command to paste into Otto/Terminal
- **🖱 DO** = action to take on screen
- **👀 SHOW** = something to point out on screen
- **⚡ OPTIONAL LIVE FOLLOW-UP** = only do this if time is good
- **🚫 DO NOT DO LIVE** = already prepare this before the presentation

> **Important:** Keep this presenter kit **outside** `nightgrid_airflow_demo/` when you run the cross-repository Otto analysis so Otto does not read the presenter answer key.

---

# Before the live demo — transition from the Otto slides

## Set up the mock environment

You created three small mock repositories to represent Nightgrid's teams:

```text
data-platform-airflow/       → self-managed Airflow 2 on AWS
threat-intelligence-astro/   → Astro / Airflow 3
forensics-airflow/           → self-managed Airflow 2 on AWS
```

Each repo has a few representative DAGs so the demo feels like Nightgrid's actual environment rather than a generic Otto walkthrough.

### 🗣 SAY

> "For the demo, I created three small mock repositories to represent the three Nightgrid teams we just talked about — Data Platform, Threat Intelligence, and Alta Forensics — with a few representative DAGs in each. The goal is to give you an idea of how Otto could help across the kinds of environments and workflows you're managing today."

> "For today I'm using the default model in my environment, which is GPT-5.5. The model is only one part of what you'll see — the skills, tools, memory, and reviewer persona we just talked about will come into the demo naturally."

> "I'll start with troubleshooting in Threat Intelligence, then show how Nightgrid's standards can be applied during PR review, and finally we'll look across all three codebases for consolidation and migration planning."

### 🗣 SAY — why start with Threat Intelligence

> "I'm starting with Threat Intelligence because they're already on Astro, so it's a natural place to show Otto working with an Airflow environment and live run context. Later, when we look across all three repositories, you'll also see Otto work with the codebases representing Nightgrid's self-managed Airflow environments."

### 🗣 TRANSITION

> "So let's start with the troubleshooting example."

---

# Demo 1 — Troubleshoot the Threat Intelligence incident

**Goal:** Show the full troubleshooting workflow live.

**Target time:** ~3 minutes

## Prepare before presenting

From `threat-intelligence-astro/`:

### ⌨️ COPY / PASTE

```bash
cd threat-intelligence-astro
./scripts/reset_incident_demo.sh
astro dev start
```

### 🖱 DO

Open local Airflow and locate:

```text
threat_intel__feed_ingest__hourly
```

## Introduce the DAG

### 🗣 SAY

> "This hourly pipeline pulls threat indicators like malicious IPs, domains, and file hashes, cleans them, stages a normalized batch, and validates that batch before downstream processing."

### 🗣 SAY

> "The team has been seeing an intermittent validation failure, so I'm going to reproduce it with two runs close together."

## Reproduce the incident

### 🖱 DO

1. Trigger `threat_intel__feed_ingest__hourly` once.
2. Wait until `stage_shared_batch` is visibly **running**.
3. Trigger the DAG again a few seconds later.
4. The newer run should fail at `validate_staged_batch` while the older run succeeds.

### 👀 SHOW

Point to the failed `validate_staged_batch` task and the checksum error.

### 🗣 SAY

> "What's interesting here is that the only visible error is a checksum mismatch in the validation task. The upstream tasks succeeded, so the error doesn't tell us why the staged data changed or that another run was involved."
> You are able to use Otto from the CLI. If you like using the Astro IDE, the AI features are powered by Otto. For this demo, we will use the CLI. You can automatically start Otto just by entering astro otto"

## Launch Otto

### ⌨️ COPY / PASTE

```bash
astro otto
```

If Otto requests permission for read-only investigation commands:

### 🗣 SAY

> "Otto is asking for permission before inspecting my local Airflow environment, so I'll approve these read-only checks as it investigates."

## Ask Otto to diagnose the failure

### ⌨️ COPY / PASTE INTO OTTO

```text
Why did the latest `threat_intel__feed_ingest__hourly` run fail? Find the root cause. Don't modify anything yet.
```

## While Otto investigates

### 🗣 SAY

> "You can actually watch Otto build the investigation here. In addition to the knowledge and context we just talked about, it's now pulling in the live Airflow context around this failure — recent runs, task states, logs, and the DAG code — so it can work backward to the root cause."

If there is dead time, use **at most one or two** of these:

### 🗣 OPTIONAL SAY

> "It's comparing this run with the surrounding runs to see what changed."

> "Now it's looking past the failed validation task to see what happened upstream."

> "And now it can correlate that runtime behavior with how the DAG is actually designed."

## Root cause answer key — for you only

The visible exception is:

```text
AirflowException: Threat feed validation failed: normalized batch checksum mismatch
```

The actual issue is:

- `max_active_runs=2` allows overlapping runs.
- Both runs write to the same mutable file:

```text
include/demo_store/current_threat_batch.json
```

- The newer run stages its payload.
- The earlier run finishes staging later and overwrites the file.
- The newer run's validator then reads an artifact produced by the wrong run.
- The checksum no longer matches.

## Summarize Otto's diagnosis

### 🗣 SAY

> "Otto found that two overlapping DAG runs were writing to the same staging file. The newer run wrote first, but the earlier run finished later and overwrote it, so validation read data belonging to the wrong run."

### 🗣 SAY — value

> "The useful part here is that Otto didn't just explain the checksum error. It correlated the run timing, task history, logs, and DAG code to find the concurrency issue behind it."

## Ask for the fix

### ⌨️ COPY / PASTE INTO OTTO

```text
How would you fix this?
```

### 🚫 DO NOT DO LIVE

Do **not** ask Otto to edit the DAG or rerun it. Let it recommend the fix and move on.

## Summarize the fix

### 🗣 SAY

> "Otto's recommendation is to remove the shared staging file and make each DAG run write to its own run-specific artifact, then validate that exact artifact. For production it also recommends remote object storage with deterministic keys, while treating `max_active_runs=1` as a guardrail rather than the real fix."

## Transition to Demo 2

### 🗣 SAY

> "So that shows Otto helping when something has already gone wrong. Next I want to move that expertise earlier in the development process and show how Nightgrid can use it during code review."

---

# Demo 2 — Nightgrid standards + PR review

**Goal:** Show the code change live, but **do not wait for GitHub/Otto review live**. Switch to the existing completed PR results.

**Target time:** ~2–2.5 minutes

## Before the panel

### 🚫 DO NOT DO LIVE

Have a completed GitHub PR already open in another browser tab with Otto's review results visible.

The completed PR should contain the same two intentional changes you will briefly recreate in VS Code:

1. Replace the pinned KPO image with `:latest`.
2. Remove explicit CPU/memory requests and limits.

The repo contains Nightgrid's standards at:

```text
.astro/memory/nightgrid-standards.md
```

## Show Nightgrid standards

### 👀 SHOW

Open:

```text
.astro/memory/nightgrid-standards.md
```

Point out only these standards:

- Production KPO images use pinned version tags.
- Large ML workloads specify explicit resource requests and limits.

### 🗣 SAY

> "For Nightgrid, I've put a few of the team's Airflow conventions into Otto Memory. So these aren't just general recommendations — Otto can carry the team's own standards into the engineering workflow."

> "For this example, the two standards I care about are pinned production images and explicit resources for large ML workloads."

## Recreate the code change live

### 🖱 DO

Open:

```text
dags/malware_classifier_training.py
```

### 🗣 SAY

> "Let's say an engineer is trying to make this training job a little easier to maintain and makes two pretty reasonable-looking changes."

### 🖱 DO — change 1

Replace:

### ⌨️ CODE TO REPLACE

```python
image='registry.nightgrid.example/threat-ml/malware-classifier:2026.08.1',
```

with:

### ⌨️ CODE TO PASTE

```python
image='registry.nightgrid.example/threat-ml/malware-classifier:latest',
```

### 🖱 DO — change 2

Delete:

### ⌨️ CODE TO REMOVE

```python
container_resources=k8s.V1ResourceRequirements(
    requests={'cpu': '16', 'memory': '32Gi'},
    limits={'cpu': '16', 'memory': '32Gi'},
),
```

### 🗣 SAY

> "Neither change is huge, but both go against the production standards Nightgrid has defined for this workload."

## Switch to the existing PR

### 🚫 DO NOT DO LIVE

Do **not** commit, push, open a PR, or wait for the GitHub Action during the panel.

### 🖱 DO

Switch to the already-completed PR showing Otto's review.

### 🗣 SAY

> "I've already opened the PR and let the automated Otto review complete so we don't have to wait on CI during the demo."

### 👀 SHOW — finding 1

Show Otto's comment about the unpinned image.

### 🗣 SAY

> "Here Otto catches that we're using `latest` instead of a pinned image version, which makes the workload less reproducible."

### 👀 SHOW — finding 2

Show Otto's comment about removed resources.

### 🗣 SAY

> "And it catches that this large ML workload no longer has explicit CPU and memory requests and limits."

## Business value

### 🗣 SAY

> "The goal isn't to remove senior engineers from approval. It's to move repetitive Airflow-specific feedback earlier, so their review time can stay focused on architecture and business logic."

## Optional live follow-up

Only if the panel seems interested and time is good:

### ⚡ OPTIONAL LIVE FOLLOW-UP

From the Threat Intelligence repo:

### ⌨️ COPY / PASTE

```bash
astro otto --persona reviewer "Review my uncommitted DAG changes against Nightgrid standards and Airflow/Astro best practices. Do not modify files."
```

### 🗣 SAY

> "The same reviewer persona can also be used locally before an engineer even opens the PR."

If time is tight, **skip this completely**.

## Transition to Demo 3

### 🗣 SAY

> "We've now seen Otto help with an operational issue and then move that expertise earlier into review. The last thing I want to show is how we can apply it at a broader platform level as Nightgrid thinks about consolidation."

---

# Demo 3 — Consolidation analysis across all three Airflow repositories

**Goal:** Show the existing completed analysis rather than waiting ~6 minutes for Otto to analyze all three repos live. Optionally ask one short live follow-up.

**Target time:** ~2–3 minutes

## Why this demo matters

The three repos represent:

```text
data-platform-airflow/       → self-managed Airflow 2
threat-intelligence-astro/   → Astro / Airflow 3
forensics-airflow/           → self-managed Airflow 2
```

This is where you demonstrate that Otto is useful beyond a single Astro project. Otto can inspect project/repository code without a connected Airflow instance; live Airflow state is available when an instance is connected.

## Before the panel

### 🚫 DO NOT DO LIVE

Run the full three-repository analysis **before** the presentation and leave the completed Otto session/result ready to show.

Run Otto from the parent directory containing all three repos:

### ⌨️ PRE-RUN COMMAND

```bash
cd nightgrid_airflow_demo
astro otto
```

### ⌨️ PRE-RUN PROMPT

```text
Nightgrid wants to standardize its Airflow estate on the existing Threat Intelligence Astro Hosted / Airflow 3 platform. Analyze all three repositories in this directory before making a recommendation. Identify Airflow-version and migration work, duplicated orchestration patterns, opportunities for shared custom operators or DAG factories, and any workflows that must remain isolated because of Nightgrid's restricted-workload policy. Recommend a phased plan for migrating all eligible workflows to the shared Astro Hosted deployment. Do not modify files.
```

## Introduce the prepared analysis

### 🗣 SAY

> "For the final example, I'm moving outside the single Threat Intelligence project and looking across all three Nightgrid codebases together — including the two repositories representing the self-managed Airflow environments."

> "This analysis takes a few minutes across all three repos, so I've already let Otto complete it rather than make everyone watch it read the repositories live."

> "I asked it to assess what could move toward the existing Astro/Airflow 3 environment, what compatibility work is needed, what should stay isolated, and whether the teams are solving the same orchestration problems in multiple places."

## Show only the important findings

### 👀 SHOW — finding 1: migration / upgrade work

Expected result:

- Data Platform and Forensics contain Airflow 2 patterns requiring Airflow 3 compatibility work.
- Threat Intelligence is already the Astro/Airflow 3 baseline.

### 🗣 SAY

> "First, it gives us a technical inventory of the Airflow 2-to-3 work instead of treating the whole migration as one unknown project."

### 👀 SHOW — finding 2: restricted workloads

Expected result:

- Non-restricted Forensics workflows are migration candidates.
- DAGs tagged `classification:cui` and `migration:blocked` remain isolated under Nightgrid's demo policy.

### 🗣 SAY

> "It also recognizes that standardization doesn't mean forcing every workload into one deployment. The restricted Alta workflows stay isolated while the eligible workloads can be evaluated separately."

### 👀 SHOW — finding 3: duplicated patterns

Expected result:

- Data Platform and Threat Intelligence contain similar feed-ingestion/enrichment patterns.
- Otto can identify opportunities for shared utilities, custom operators, or a DAG factory while leaving genuinely different business logic separate.

### 🗣 SAY

> "And this is one of the findings I like most: Otto can look across teams and identify orchestration patterns they're each implementing independently, which gives Nightgrid opportunities to standardize reusable pieces as part of the consolidation."

## Optional live follow-up

Because the full analysis is already in the Otto session context, a focused follow-up should be much smaller than repeating the full scan.

### ⚡ OPTIONAL LIVE FOLLOW-UP — recommended

### ⌨️ COPY / PASTE INTO THE EXISTING OTTO SESSION

```text
Based on this analysis, what are the top three actions Nightgrid should take first, and why?
```

### 🗣 SAY

> "Now that Otto has the full analysis in context, I can keep drilling into the recommendation without starting that discovery work over again."

### ⚡ OPTIONAL ALTERNATE FOLLOW-UP

```text
Which duplicated patterns should become shared reusable components, and which DAGs should remain separate because their business logic is genuinely different?
```

Use **only one** follow-up if time allows.

## Migration / consolidation value

### 🗣 SAY

> "The value here is that the team gets a first technical assessment across the estate — compatibility work, isolation requirements, and standardization opportunities — before asking senior engineers to manually inventory every DAG one repository at a time."

---

# Close

### 🗣 SAY

> "So across the three examples, we used Otto at three different levels: investigating what actually happened in a running Airflow environment, bringing Nightgrid's standards into the development process, and then applying that expertise across the broader Airflow estate."

> "Astro gives Nightgrid the platform to standardize on, and Otto gives the engineers working on that platform more of the Airflow context and expertise they need as they scale."

### 🗣 OPTIONAL PILOT CLOSE

> "If we were taking this into a pilot, I'd start with one representative team and a small set of real workflows so we could measure the impact on troubleshooting, review, and migration planning before expanding it more broadly."

---

# Emergency time cuts

If Q&A is heavy or you are running behind:

1. **Never cut Demo 1.** It is the strongest live demonstration.
2. In Demo 2, show **one** PR finding instead of both.
3. In Demo 3, show only:
   - one migration/compatibility finding,
   - one restricted-workload finding,
   - one shared-pattern finding.
4. Skip both optional live follow-ups.
5. Go directly to the two-sentence close.
