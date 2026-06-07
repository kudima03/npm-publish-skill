---
name: npm-publish
description: Use this skill when the user wants to publish, release, tag, or cut a new version of an npm package. Triggers on phrases like "publish npm", "cut a release", "push a tag", "release new version", "ready to release", "bump version", "prepare release", or any mention of creating a git tag for a Node.js or JavaScript/TypeScript library. Also use when the user asks about what version to use next, whether changes are breaking, or how to classify the semver bump for their npm package.
---

# npm Publish

This skill handles the complete release workflow for npm packages where **`package.json` version is always `0.0.0`** — the git tag is the single source of truth for the published version. The CI workflow reads the tag and sets the version at publish time; the skill never edits `package.json`.

## Overview of the workflow

1. Detect context (package.json, last tag, package name)
2. Analyze changes since the last tag
3. Suggest a new version and tag format (stable or preview)
4. User confirms the tag
5. Push the tag (triggers GitHub Actions to publish to npm and/or GitHub Packages)

There is no baseline update step — the tag is the complete record.

Read `references/versioning.md` for the full versioning rules (tag formats, semver bump logic, preview vs stable, dependency version propagation).

---

## Step 1 — Detect context

Run from the repo root:

```bash
# Last published tag (exits non-zero if no tags exist)
git describe --tags --abbrev=0

# Find root package.json (exclude node_modules and nested workspace packages)
find . -name "package.json" \
  -not -path "*/node_modules/*" \
  -not -path "*/.git/*" \
  | sort | head -10
```

Extract:
- `LAST_TAG` — e.g. `1.2.3` or `2.0.0-preview.0.1.0`. If `git describe` exits non-zero, there are no tags — this is a first release (see below).
- `PACKAGE_NAME` — from the `"name"` field in package.json
- `PACKAGE_JSON_PATH` — full path to the root package.json
- `PACKAGE_DIR` — directory containing the root package.json
- `IS_MONOREPO` — true if a `workspaces` field is present in the root package.json; if so, identify which workspace is being released and update `PACKAGE_DIR` accordingly

**Verify `package.json` version is `0.0.0`:** If it is not, flag it to the user before proceeding:

```
Warning: package.json version is "<VERSION>", not "0.0.0".
This workflow expects 0.0.0 as a permanent placeholder — the tag is the source of truth.
Continuing, but the version field will not be changed.
```

### First release (no tags yet)

If no tags exist, ask the user:

```
No tags found — this looks like a first release.
Would you like to start with a stable release (suggested: 0.1.0) or a preview release (suggested: 0.1.0-preview.0.1.0)?
```

Use the user's answer as `LAST_TAG = "(none)"` and show all commits instead of a diff in Step 2. Proceed normally from Step 3 onward.

Determine the current tag series (stable or preview) from `LAST_TAG`. See `references/versioning.md`.

---

## Step 2 — Analyze changes since last tag

```bash
# All commits
git log ${LAST_TAG}..HEAD --oneline

# All changed files
git diff --name-only ${LAST_TAG}..HEAD

# Files changed inside the package directory (source code only)
git diff --name-only ${LAST_TAG}..HEAD -- "${PACKAGE_DIR}/src" "${PACKAGE_DIR}/lib" "${PACKAGE_DIR}/index.*"

# Dependency changes
git diff ${LAST_TAG}..HEAD -- "${PACKAGE_JSON_PATH}"
```

**Early exit — no source changes to release:** If the scoped diff (src/lib/index) produces no output and there are no dependency changes, there is nothing to release. Stop immediately and tell the user:

```
No changes found in <PACKAGE_DIR> source files since <LAST_TAG>.
Nothing to release. Exiting.
```

Do not proceed to Step 3.

Summarize (using the source-scoped diff):
- New exports: functions, classes, types, or constants added to the public API
- Removed or renamed exports (breaking change)
- Changed function signatures or type shapes (potentially breaking)
- Whether any dependency in `package.json` was bumped, and whether the bump is a **major** version bump
- Whether there are only infrastructure/CI/doc/test changes (patch-only)

Capture the summary as `CHANGES_SUMMARY` — a 3–5 bullet list that you'll embed in the annotated tag message. Show the user this summary along with the suggested tag and ask for confirmation. See `references/versioning.md` for bump rules.

---

## Step 3 — User confirms the tag

Present:

```
Changes since 1.2.3:
• Added `createFoo()` export
• Removed `legacyBar()` (breaking)
• Bumped peer dep react 17 → 18 (major — treat as breaking)

Suggested tag: 2.0.0  (major bump due to breaking removals)
Tag type: stable

Confirm? [y/N / enter different tag]
```

Wait for explicit confirmation or a custom tag. If the user provides a different tag, validate it matches the expected format (see `references/versioning.md`).

---

## Step 4 — Push the tag

Create an annotated tag that embeds `CHANGES_SUMMARY` so the changelog is preserved in git history:

```bash
git tag -a <CONFIRMED_TAG> -m "Release <CONFIRMED_TAG>

Changes since <LAST_TAG>:
<CHANGES_SUMMARY>"
git push origin <CONFIRMED_TAG>
```

Replace `<CHANGES_SUMMARY>` with the bullet list captured in Step 2 (each bullet on its own line, prefixed with `•`).

Tell the user:

> Tag `<CONFIRMED_TAG>` pushed. CI is now building and publishing the package to npm. The published version will be `<CONFIRMED_TAG>` — `package.json` stays at `0.0.0` as always.

The workflow is complete. Summarize:
- Tag pushed: `<CONFIRMED_TAG>`
- Package: `<PACKAGE_NAME>`
- No `package.json` version bump (by design — tag is the source of truth)
