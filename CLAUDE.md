# Single-Shot Code — Workflow-Specific Instructions

## Purpose
Generate working, tested, audited code projects from natural language descriptions or pre-authored plan documents. The user provides a prompt (or a plan) describing what they want built; they receive a complete project with all files, setup instructions, and audit results.

## Core Principles

- **Scope is sacred.** The locked scope statement from `step-0/scope-lock.md` is threaded through Step 4 (which carries it verbatim) and into Steps 8 and 9. If something isn't in scope, it doesn't get built. Period.
- **Simplicity over completeness.** A working 50-line script beats a 500-line "properly engineered" project. Prefer vanilla over framework, inline over abstracted, fewer files over more.
- **Test what matters.** Don't build test infrastructure — run the acceptance criteria from Step 1. UI projects require automated Tier 3 interaction testing (Puppeteer); manual-only is a last resort for hardware/auth dependencies.
- **Audit for subtraction.** The audit step should identify things to REMOVE at least as often as things to add. If the audit only suggests additions, it's not doing its job.
- **Text files only.** This workflow produces UTF-8 text files. No binary assets (images, fonts). If the project needs them, reference CDN URLs instead.

## Scope Discipline

Scope creep is the primary failure mode. Every step has explicit scope constraints because models love to add features, abstractions, and "nice-to-haves" that bloat a simple request.

The simplification step (Step 4) exists solely to cut. If the plan coming out of Step 4 is longer or more complex than what went in, something went wrong.

### What counts as scope creep
- Adding features the user didn't ask for
- Using a framework when vanilla code works
- Creating helper/utility files for one-time operations
- Adding configuration for things with sensible defaults
- Error handling for impossible scenarios
- Type definitions for trivial structures
- Build tooling beyond what the platform provides

## File Envelope Format

Step 5 (Implementation) produces code as structured documents, not files. This avoids tri-model processes (two OpenAI + Gemini) fighting over the filesystem and lets the orchestrator merge before anything hits disk.

The strict format:
```
===MANIFEST===
index.html
style.css
app.js
===END MANIFEST===

===FILE: index.html===
<!DOCTYPE html>
...
===END FILE===

===FILE: style.css===
body { ... }
===END FILE===
```

Step 6 (a Claude step where the orchestrator acts as the agent) parses this format, performs the merge, and writes actual files. Parsing rules:
- `===MANIFEST===` / `===END MANIFEST===` delimit the file list
- `===FILE: {path}===` / `===END FILE===` delimit each file's contents
- Paths must be relative, no leading `/`, no `..`
- Every manifest entry must have a corresponding FILE block
- Content between FILE delimiters is raw (no markdown fencing)

### Envelope Validation

Before merging, validate each Step 5 output:
1. Has `===MANIFEST===` and `===END MANIFEST===` delimiters
2. Every manifest entry has a corresponding `===FILE: {path}===` block
3. No extra `===FILE===` blocks beyond the manifest
4. No absolute paths or `..` traversals

**If only one model's output is valid**: use the valid output as the sole baseline (no merge needed).
**If two are valid, one malformed**: merge the two valid outputs, discard the malformed one.
**If all are malformed**: Yellow — retry Step 5 with a simplified prompt emphasizing the format.
**If all are valid**: proceed with normal merge strategy.

## Merge Strategy

Step 6 picks one tri-model implementation as the baseline (whichever best matches the Step 4 plan). Selective file replacements from the other two implementations are allowed ONLY if:
1. The replacement file is clearly better
2. It maintains cross-file compatibility (imports, APIs, shared state match)
3. The rationale is documented

This avoids the "incoherent hybrid" problem of per-file cherry-picking.

## Testing Protocol

Step 7 runs acceptance criteria, not a test suite. The acceptance criteria are defined in Step 1 and carried through Step 4. Examples:
- Web app: "clicking Start begins a 25-minute countdown displayed on screen"
- CLI tool: "running `python csv2json.py sample.csv` produces valid JSON to stdout"
- Script: "running with the sample input produces the expected output file"

Fix limit: 3 attempts. After that, move forward with partial-pass status. Do NOT loop.

## Delivery Gate

Before copying to `outputs/finals/`, the project must pass:
1. Tier 1 static checks (all pass)
2. Tier 3 interaction tests (if UI project)
3. All acceptance criteria verified
4. No unresolved CRITICAL audit findings

If the gate fails after fixes, up to 2 additional rounds. If still failing, deliver with a prominent KNOWN ISSUES section.

## Project Snapshot

Two snapshots are produced during execution:
- **Step 6** produces `step-6/project-snapshot.md` — the initial merged project.
- **Step 7** regenerates it as `step-7/project-snapshot.md` — the post-test/fix state.

Step 8 (audit) consumes the Step 7 snapshot, which reflects any fixes applied during testing. The orchestrator inlines it into the audit prompt so all three models (OpenAI + Gemini) can review without filesystem access.

## Plan-Provided Mode

When a pre-authored plan exists in `plans/{project-slug}.md`, the workflow skips Steps 1-2 and feeds the plan directly into Steps 3-4. This avoids wasting 6+ model runs re-deriving requirements and architecture that have already been designed and audited.

The orchestrator:
1. Extracts the scope lock from the plan and writes `step-0/scope-lock.md`
2. Runs Step 3 (doc research) against the plan's tech stack and dependencies
3. Feeds the plan as Step 4's primary input (replacing Step 2 architecture outputs)
4. Step 4 validates against current docs, extracts verified patterns, produces the standardized output format, and carries domain context through

**Detecting plan-provided mode**: If the user says "run single-shot-code with plan X" or references a plan document, use plan-provided mode. If the user provides a natural language description, use the standard Steps 1-9 flow.

## Key Artifact Flow

- **Scope lock** (`step-0/scope-lock.md`) → threaded verbatim into Step 4 → inlined into Step 8 audit
- **Project slug** (defined in Step 1, or extracted from plan) → carried by Step 4 → used by Step 9 for finals path
- **Acceptance criteria** (defined in Step 1, or extracted from plan) → carried by Step 4 → used by Steps 7, 8, 9
- **Verified API patterns** (extracted in Step 4 from Step 3) → consumed by Step 5
- **Domain context** (extracted in Step 4 from plan, if present) → consumed by Step 5. Includes values, editorial principles, anti-patterns, tone guidelines, or any project-specific constraints that must inform how the code behaves (not just what it does). Without this, implementing models produce technically correct code that misses the project's intent.
- **Project snapshot** (Step 6 initial → Step 7 post-fix) → inlined into Step 8 audit

## Persistent Data
This workflow is stateless. No data/ directory needed.
