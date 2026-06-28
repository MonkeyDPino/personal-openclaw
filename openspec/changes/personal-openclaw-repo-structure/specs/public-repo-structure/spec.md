# Public Repo Structure Specification

## Purpose

Define the public-safe repository layout for the parent OpenClaw control, documentation, skills, and OpenSpec repository.

## Requirements

### Requirement: Public Landing Documentation

The repository MUST provide a concise public landing page and docs index that explain repository purpose, safe tracked content, and navigation.

#### Scenario: Reader finds the repo map
- GIVEN a public reader opens the repository
- WHEN they read `README.md`
- THEN they can identify the repo purpose, docs entry point, skill location, OpenSpec location, and submodule boundary

#### Scenario: Broken or missing docs entry
- GIVEN `README.md` links to documentation
- WHEN a reviewer follows those links
- THEN each linked public document MUST exist or the link MUST be removed

### Requirement: Documentation Taxonomy

Operational guidance SHOULD be split into focused public documents under `docs/`, with domain runbooks under `docs/operations/` and reusable routines under `docs/routines/`.

#### Scenario: Operational notes are domain grouped
- GIVEN operational content is migrated from top-level notes
- WHEN the docs are reviewed
- THEN deployment, configuration, cron, channel, troubleshooting, and security topics are discoverable as separate runbooks

#### Scenario: Personal routine cannot be sanitized
- GIVEN routine content contains personal identifiers, private prompts, or environment-specific values
- WHEN it cannot be safely generalized
- THEN it MUST remain excluded from public tracked docs

### Requirement: Public-Safety Boundaries

Tracked content MUST NOT include live config, credentials, tokens, logs, databases, browser profiles, session transcripts, private notes, raw personal contacts, account emails, Notion page IDs, Railway secrets, `.env` files, or local dependency folders.

#### Scenario: Sensitive value is needed for explanation
- GIVEN a public doc needs to mention a private value
- WHEN the doc is written
- THEN it MUST use a placeholder or sanitized example instead of the real value

#### Scenario: Runtime state appears in changes
- GIVEN a review includes generated or runtime files
- WHEN `git status --short` is checked
- THEN those files MUST be ignored or removed from the staged changes

### Requirement: Project Skill Placement

Executable project skills MUST remain under `.opencode/skills/`; public docs MAY reference them but MUST NOT introduce a mirrored skill source without a separate change.

#### Scenario: Skill discovery remains stable
- GIVEN OpenCode/OpenClaw loads project skills
- WHEN the repo structure is changed
- THEN `openclaw-config`, `openclaw-secure-linux-cloud`, and `use-railway` remain available from `.opencode/skills/`

#### Scenario: Skill metadata changes
- GIVEN project skills are moved, added, or renamed
- WHEN the change is prepared for review
- THEN `.atl/skill-registry.md` SHOULD be refreshed or checked for consistency

### Requirement: Submodule Boundary

The parent repo MUST treat `openclaw-template/` as an external Git submodule reference and MUST NOT modify template internals unless a change explicitly targets the submodule checkout.

#### Scenario: Parent docs reference the template
- GIVEN documentation describes the deployment template
- WHEN it references `openclaw-template/`
- THEN it identifies it as a submodule dependency, not parent-owned source

#### Scenario: Template files are modified accidentally
- GIVEN files inside `openclaw-template/` appear modified
- WHEN the change does not target template internals
- THEN those modifications MUST be reverted before review

### Requirement: Verification Criteria

Repo-structure changes MUST be verified through file review, public-safety scanning, ignore-rule review, submodule-boundary review, and documentation link review.

#### Scenario: Change is ready for review
- GIVEN the repo restructure is complete
- WHEN verification is performed
- THEN only intended docs, skills, OpenSpec artifacts, generated reviewable metadata, `.gitignore`, and intentional submodule pointer changes are tracked

#### Scenario: Automated tooling is unavailable
- GIVEN the parent repo has no test runner or markdown linter
- WHEN verification is recorded
- THEN manual evidence SHOULD document status, public-safety checks, ignored-state checks, and link/headings review
