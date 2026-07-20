---
name: bump-child-chart-in-umbrella
description: >-
  Bump a child chart/app to a target version inside an umbrella Helm chart, and
  author the matching release notes by mining the child repo's commits and PRs.
  Use whenever the user asks to "bump <X> in <Y> to <Z>" — where X is a child
  chart/app, Y is the umbrella chart repo, and Z is the target version. Handles
  multi-version jumps (walks every version between the current and target),
  discovers zone-specific overrides for X, and mirrors the umbrella repo's
  existing release-notes format.
---

# Bump a Child Chart in an Umbrella Chart

## When to use

Trigger this skill when the user asks to **bump child chart `X` in umbrella chart `Y` to version `Z`**.

Examples of phrasings:
- "bump `<app>` to `<version>`"
- "bump `<child-chart>` in `<umbrella>` to `<version>`"
- "update the pinned version of `<app>` and write the release notes"

You are given (or must infer) three inputs:

| Symbol | Meaning                                              | Where it comes from                              |
|--------|-----------------------------------------------------|--------------------------------------------------|
| `X`    | Child chart / app being bumped                      | User                                             |
| `Y`    | Umbrella chart repo (holds the pinned dependency)   | Usually the current working repo                 |
| `Z`    | Target version                                      | User                                             |
| `Z'`   | **Current** pinned version of `X` in `Y` (derived)  | `Y`'s chart manifest — you look this up          |

The job: change `X`'s pinned version `Z' → Z` in `Y`, and write release notes describing
**everything that changed in `X` between `Z'` and `Z`** (which may span several versions).

---

## Step 0 — Locate and confirm the child chart's source repo

The child chart's source repo is assumed to live at `~/zeta/<X>` (most of the time the folder
name matches `X`). **Confirm this with the user before proceeding** — don't guess silently.

```bash
ls -d ~/zeta/<X> 2>/dev/null || ls ~/zeta | grep -i <X>
```

- If `~/zeta/<X>` exists → confirm with the user that this is the right repo.
- If it doesn't exist or the name differs → ask the user for the correct path (AskUserQuestion).

Do not continue until you have a confirmed source-repo path.

---

## Step 1 — In the umbrella chart `Y`: find the current version `Z'`

Locate `X` in the umbrella chart's dependency manifest (commonly `helm-chart/Chart.yaml` or
`Chart.yaml`) and read its currently pinned `version:` — that's `Z'`.

```bash
grep -nE -A2 "name: <X>" <path-to-umbrella-Chart.yaml>
```

Also note how the umbrella repo stores release notes and pick a recent one to mirror its format:

```bash
ls release-notes/ 2>/dev/null            # discover the notes directory + naming
# open the newest existing notes file to copy its section structure verbatim
```

> Convention rule: **mirror the umbrella repo's existing notes format** (section headings,
> version table style, tags). Only fall back to the generic template at the end of this doc if
> the repo has no prior notes to copy.

---

## Step 2 — In the child repo `X`: take the latest pull

```bash
cd <confirmed-source-repo-path>
git fetch origin master --tags -q
git checkout master && git pull --ff-only     # or inspect origin/master directly
```

You need up-to-date tags and history so the version walk (Step 3) is accurate.

---

## Step 3 — Enumerate every version from `Z'` to `Z`

`Z` may be several releases ahead of `Z'`. List the tags in that range so nothing is missed.

```bash
# all release tags, sorted; the source tag vX.Y.Z maps to chart version X.Y.Z
git tag | sort -V

# functional commits across the whole span (strip release plumbing)
git log --oneline v<Z'>..v<Z> | grep -viE "prepare|ci.yaml|snapshot|Automated|release v|update ci"
```

> Tag prefix varies by repo (`v1.2.3`, `1.2.3`, `chart-1.2.3`…). Detect it from `git tag` output.

---

## Step 4 — Identify what each version contains

For accurate per-version attribution, a change belongs to the **first tag that contains its commit**:

```bash
git tag --contains <commit-sha> | sort -V | head -1
```

Walk the range version-by-version to see exactly what each one shipped:

```bash
prev=v<Z'>
for t in <ordered list of tags from Z'+1 .. Z>; do
  echo "=== $t (since $prev) ==="
  git log --oneline "$prev..$t" | grep -viE "prepare|ci.yaml|snapshot|Automated|release v|update ci"
  prev=$t
done
```

Then get the **why** for each meaningful change from its PR (not just the commit subject):

```bash
gh pr view <PR-number> --json title,body
```

Use this to craft intelligent, human-readable highlights — summarize impact and operator-facing
behaviour, not just the code diff.

> ⚠️ **Don't trust GitHub PR-summary anchor text for "which thing changed."** In YAML/config
> diffs an added line belongs to the block **above** it; the name appearing *after* an addition
> is usually the *next* item. Verify ownership from the real diff:
> `git show <tag> -U40 -- <file> | grep -nE "name:|<added-token>"`.
>
> ⚠️ **When a note references a live cluster resource, read the live spec** instead of guessing:
> `kubectl get <kind> <name> -n <ns> -o yaml` (the `last-applied-configuration` annotation is the
> cleanest authored spec to copy).

---

## Step 5 — Find zone-specific overrides for `X`

Deployments differ per zone. Surface anything an operator must set/override for `X`, and document
it in the notes. Look in **both** the child repo and the umbrella repo.

In the **child repo** (`X`) — inspect the chart's values for zone-tunable knobs:

```bash
# config that is env/zone specific, secrets, service-account/IAM annotations, region, endpoints
grep -rniE "vault:|delta://|additionalAnnotations|serviceAccount|region|\.url|envProperties|env:" \
  <X>/helm-chart/values.yaml <X>/helm-chart/templates 2>/dev/null
```

In the **umbrella repo** (`Y`) — look for per-zone value overlays / config referencing `X`:

```bash
grep -rniE "<X>" --include="*.yaml" . | grep -iE "zone|values|config|override"
```

Things to call out when present:
- New/changed **env vars or app properties** (and whether they must be set per zone — e.g. a
  region or endpoint the platform does **not** inject automatically).
- **ServiceAccount / IAM / IRSA** annotations and whether they resolve automatically or must be
  hardcoded in a zone overlay.
- **Secrets / Vault / Delta** references the new version starts reading.
- Differences between infra tiers (e.g. managed-operator zones vs. zones where resources must be
  created manually).

If the version range introduces no such overrides, state that explicitly ("no zone-specific
overrides required").

---

## Step 6 — Bump the version in the umbrella chart

Edit only `X`'s `version:` in `Y`'s dependency manifest: `Z' → Z`.

```yaml
- name: <X>
  version: <Z>        # was <Z'>
  repository: '@chartrepo'
  condition: <X>.enabled
```

---

## Step 7 — Author / update the release notes in `Y`

Write to the umbrella repo's notes location (from Step 1). If a notes file for this release
already exists, **append** to the relevant sections rather than overwriting.

**Highlight formatting conventions:**
- Lead each highlight with the **child version tag**, put the **ticket ID at the end**:
  `- [<version>] <short description>. (<TICKET>)`
- When several changes share the **same version**, make the version a **parent bullet** with the
  individual changes as sub-bullets (don't repeat the tag):
  ```markdown
  - [<version>] <theme> (<TICKET>):
    - <change one>
    - <change two>
  ```
- Group highlights under a `` `<X>` `` sub-heading. Keep each line terse — one line per change.

**Version table** — show the delta against the previous umbrella release:

```markdown
| App   | Version in <prev-umbrella> | Version in <this-umbrella> |
|-------|----------------------------|----------------------------|
| <X>   | <Z'>                       | <Z>                        |
```

**Operational sections** — fill from Steps 4–5:
- **Important Notes** — behavioural changes, new startup dependencies, new required config.
- **Pre-requisites** — anything that must exist before deploy; split by zone tier when it differs.
- **Zone Specific Overrides** — the exact override keys (env/properties path, annotation path).
- **Dependencies** — genuine external prerequisites only; do **not** list sibling components of
  the same umbrella chart here.
- **Validation References** — concrete checks proving the new version works.

---

## Step 8 — Commit & push

Commit the manifest bump and the notes together. Match the umbrella repo's commit style
(inspect `git log`); a common pattern is `[<TICKET>] <type>(<scope>): <summary>`.

```bash
git add <umbrella-Chart.yaml> release-notes/<version>/
git commit -m "[<TICKET>] release(<version>): bump <X> to <Z> and update release notes"
git push -u origin <release-branch>
```

If the branch moved on the remote meanwhile, fast-forward before pushing:

```bash
git fetch origin <release-branch> -q
git pull --ff-only origin <release-branch>
```

---

## Quick reference — the whole flow in commands

```bash
# 0. confirm the child repo path (assume ~/zeta/<X>, verify with the user)
ls -d ~/zeta/<X> || ls ~/zeta | grep -i <X>

# 1. current pinned version Z' in the umbrella chart
grep -nE -A2 "name: <X>" <umbrella-Chart.yaml>

# 2. latest pull of the child repo
cd ~/zeta/<X> && git fetch origin master --tags -q && git checkout master && git pull --ff-only

# 3. every version between Z' and Z + functional commits
git tag | sort -V
git log --oneline v<Z'>..v<Z> | grep -viE "prepare|ci.yaml|snapshot|Automated|release v"

# 4. attribute a commit to its version, and read the PR context
git tag --contains <sha> | sort -V | head -1
gh pr view <PR#> --json title,body

# 5. discover zone overrides for X
grep -rniE "vault:|delta://|additionalAnnotations|serviceAccount|region|envProperties" \
  ~/zeta/<X>/helm-chart/values.yaml ~/zeta/<X>/helm-chart/templates

# 6-8. bump version in umbrella Chart.yaml, write notes, commit & push
```

---

## Generic release-notes template

Use only if the umbrella repo has no existing notes to mirror.

```markdown
Release Version: <umbrella-version>

## Authors

- <you>@zeta.tech

## Highlights
- `<X>`
  - [<child-version>] <short change>. (<TICKET>)

## New Features


## Important Notes


## Backward Compatibility


## Scoped Cluster/Application Versions

| App   | Version in <prev> | Version in <this> |
|-------|-------------------|-------------------|
| <X>   | <Z'>              | <Z>               |

## Pre-requisites

### DDL/DML

- N/A

## Deployment Steps

-

## Zone Specific Overrides


### Downtime

- NA

## Dependencies


## Rollback Steps


## Validation References


## Known Issues

- No major known issues reported in this release.
```
