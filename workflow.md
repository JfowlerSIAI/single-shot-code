---
name: single-shot-code
description: Produces working, tested, audited code projects from natural language descriptions
schedule: null
human_in_loop: when_needed
default_codex_models: [gpt-5.3-codex, gpt-5.4]
default_gemini_model: gemini-3.1-pro-preview
---

# Single-Shot Code

From the user's perspective: one prompt in, working code out. Internally the workflow applies production rigor — plan, research, simplify, implement, test, audit, fix — so the user doesn't have to manage intermediate steps.

## Inputs
- Natural language description of a project (e.g., "build me a pomodoro timer app", "make a CLI tool that converts CSV to JSON")
- Optionally, a **pre-authored plan** (a detailed plan document in `plans/{project-slug}.md` that already contains scope lock, requirements, architecture, file structure, acceptance criteria, and domain context)

## Plan-Provided Mode

When the user provides a pre-authored plan document (e.g., `plans/adventure-game-system.md`), Steps 1-2 are skipped entirely. The plan has already been through requirements analysis, architecture design, and (typically) a tri-agent audit — re-deriving this content wastes model runs and risks diverging from audited decisions.

**Execution flow with a plan:**
1. **Pre-flight**: Extract the scope lock from the plan and write it to `step-0/scope-lock.md`.
2. **Step 3 (Doc Research)**: Runs normally, but the prompt references the plan's dependency list and tech stack rather than re-discovering them. Note: Step 3's `depends_on: [1]` is overridden in plan-provided mode — the orchestrator substitutes the plan's tech stack for Step 1's merged requirements.
3. **Step 4 (Simplification)**: Receives the plan (in place of Step 2 architecture outputs) plus Step 3 doc research. Note: `depends_on: [2, 3]` is overridden — the plan replaces Step 2. Its job shifts from "merge and simplify three architecture proposals" to "validate the plan against current docs, extract verified API patterns, produce the standardized output format, and carry domain context through to Step 5."
4. **Steps 5-9**: Run normally.

**When to use plan-provided mode**: When the project is complex enough that requirements and architecture needed their own design pass — typically projects with multiple interacting subsystems, domain-specific constraints, or pre-audited design decisions that shouldn't be second-guessed by tri-model Steps 1-2.

**When NOT to use it**: For simple projects where the natural language description is sufficient. "Build me a pomodoro timer" doesn't need a plan document.

## Pre-flight: Scope Lock

Before entering the workflow, the orchestrator evaluates the user's request and:

1. **Clarifies ambiguity** — if the request is vague ("make me an app"), ask what specifically it should do, who it's for, what platform.
2. **Locks scope** — produce a one-sentence scope statement and a project slug (filesystem-safe name): "Build [specific thing] using [tech], with [core features only], deployed as [format]." If the request is clear and specific, lock scope without asking — only confirm if genuinely ambiguous.
3. **Rejects scope creep** — if the user asks for something that's clearly multiple projects, push back and suggest starting with the core feature.
4. **Pushback protocol** — if the user disagrees with the scope lock: revise once. If still disagreed, accept the user's version. If the user's scope is genuinely too large for a single-shot workflow, explain why and offer to split into phases.

Save the locked scope statement as `step-0/scope-lock.md` in the run directory. This is the immutable reference for the entire workflow.

## Steps

### Step 1: Requirements & Tech Stack
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: []
- output: step-1/
- human_in_loop: false

Given the user's request and locked scope statement, produce a requirements analysis.

**Requirements** (derived from the scope statement — do NOT invent requirements beyond what was asked):
- Core features (exactly what was requested, nothing more)
- Input/output behavior
- Target platform/runtime
- Acceptance criteria: 2-3 concrete checks that prove the project works (e.g., "clicking Start begins countdown", "CSV with 3 columns produces valid JSON array")

**Tech stack selection** with rationale:
- Language and framework (prefer the simplest tool that works — vanilla HTML/CSS/JS over React for a simple page, Python script over a full package for a CLI tool)
- External dependencies with exact versions (minimize — every dep is a liability)
- File structure (predict the minimal file tree)
- Project slug: `{project-name}` (filesystem-safe, lowercase, hyphenated)

**Explicit scope boundaries**:
- What is IN scope (the core request)
- What is OUT of scope (features you might be tempted to add but shouldn't)
- What the user did NOT ask for (enumerate to prevent drift)

The orchestrator merges all three model outputs into a canonical requirements doc before Steps 2 and 3.

### Step 2: Architecture & Implementation Plan
- agent: codex
- parallel_group: design
- tri_model: true
- depends_on: [1]
- output: step-2/
- human_in_loop: false

Using the merged requirements from Step 1 ({step-1}), produce a concrete implementation plan:

- Component/module breakdown (one paragraph per component — if you need more, the component is too complex, split it)
- Data flow diagram (text-based: input -> processing -> output)
- File-by-file plan: what each file does, approximate line count
- Edge cases to handle (only the obvious ones — don't invent exotic failure modes)

**Scope check**: if any part of this plan addresses something NOT in the scope statement, cut it. If the plan has more than 5 files for a simple project, it's overengineered — simplify.

### Step 3: Documentation Research
- agent: codex
- parallel_group: design
- tri_model: true
- depends_on: [1]
- output: step-3/
- human_in_loop: false

Using the tech stack and versions from the merged Step 1 requirements ({step-1}), research current documentation and best practices:

- Current API patterns for the selected framework/library (verify against current docs — don't rely on training data for API signatures)
- Any breaking changes or deprecations in the pinned versions
- Canonical examples of the pattern being implemented (e.g., if building a timer, find the standard approach in the selected framework)
- Security best practices for the project type (XSS prevention for web apps, input validation for CLI tools, etc.)

**URL and endpoint verification**: For any download URLs, CDN links, API base URLs, or external service endpoints that the project will depend on at setup time or runtime, verify they are reachable with a HEAD request (`curl -fsS --head <url>`). Report results as:
- VERIFIED: URL returned 2xx
- REDIRECTED: URL returned 3xx — note the redirect target
- FAILED: URL returned 4xx/5xx or timed out — flag as a risk and search for the correct URL

This catches hallucinated URLs before they're baked into setup scripts or config files.

Output: a reference document with verified code snippets and patterns. Cite sources. Flag anything where docs conflict or are unclear. Include a "URL Verification" section listing all checked endpoints and their status.

### Step 4: Plan Review & Simplification
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [2, 3]
- output: step-4/simplified-plan.md
- human_in_loop: false

Convergence analysis of Step 2's architecture plans ({step-2}) cross-referenced with Step 3's doc research ({step-3}).

**Simplification pass** — this is the most important step. For each element of the plan, ask:
1. Does this directly serve the scope statement? If no -> cut.
2. Is there a simpler way to do this? If yes -> simplify.
3. Is this abstraction earning its complexity? If not -> inline it.
4. Would a junior developer understand this in 5 minutes? If not -> simplify.

**Specific things to cut**:
- Helper functions used only once (inline them)
- Configuration files for things with sensible defaults
- Error handling for impossible scenarios
- Comments that restate what the code does
- Type definitions for trivial structures
- Test infrastructure beyond what's needed for core behavior
- Build tooling beyond what the platform provides natively

**Scope discipline check**: compare the plan against the locked scope statement from `step-0/scope-lock.md`. Flag any additions that weren't requested.

**Verified patterns section**: extract the relevant API patterns and code snippets from Step 3's doc research that the implementation should use. This becomes the single source of truth for API usage — Step 5 consumes only this step.

**Required output sections** (these are consumed by downstream steps):
1. **Scope statement** — copy verbatim from `step-0/scope-lock.md`
2. **Project slug** — the `{project-name}` from Step 1's merged requirements (or from the plan document in plan-provided mode)
3. **Acceptance criteria** — carried from Step 1 (or from the plan document)
4. **Simplified implementation plan** — exact file list, component specs
5. **Verified API patterns** — from Step 3 doc research
6. **Cut list** — what was removed and why
7. **Domain context** — project-specific values, constraints, editorial principles, or design philosophies that must inform implementation. In plan-provided mode, this is extracted from the plan document (e.g., values reference, anti-parasocial design rules, tone guidelines). For simple projects without a plan, this section may be empty or omitted. Domain context is carried into Step 5 so implementing models have the full picture — not just what to build, but the principles governing how it should behave.

### Step 5: Implementation
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: [4]
- output: step-5/
- human_in_loop: false

Using the simplified plan from {step-4}, implement the project.

**Output format** — use this strict file envelope for every file:

```
===MANIFEST===
path/to/file1.ext
path/to/file2.ext
...
===END MANIFEST===

===FILE: {relative/path/to/file.ext}===
{complete file contents — raw, no markdown fencing}
===END FILE===
```

Rules for the file envelope:
- Paths must be relative (no leading `/`, no `..`)
- UTF-8 text files only (no binary assets)
- The `===MANIFEST===` section at the top lists all file paths
- Every file in the manifest must have a corresponding `===FILE===` block
- No prose, explanations, or commentary outside the envelope blocks

For EVERY file in the project. No placeholders, no "implement this later", no TODOs.

**Implementation rules**:
- Follow the simplified plan exactly — do not add features, abstractions, or "improvements" not in the plan
- Use the verified API patterns from Step 4's "Verified patterns" section — do not invent API calls from memory
- Minimal dependencies: if you can do it in 10 lines of vanilla code, don't import a library
- No comments unless the logic is genuinely non-obvious
- No dead code, no unused imports, no placeholder functions
- Write the code you'd want to maintain in 6 months

### Step 6: Merge & Write Files
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [4, 5]
- output: step-6/merge-report.md
- human_in_loop: false

Compare all three Step 5 implementations ({step-5}) against the simplified plan ({step-4}).

**Merge strategy**: Pick one implementation as the baseline (the one that best matches the Step 4 plan as a whole). Then selectively replace individual files from the other two implementations ONLY if they are clearly better AND maintain cross-file compatibility (imports, APIs, shared state). Document every pick with rationale.

Write the actual project files to `step-6/project/` in the run directory. Also produce a project snapshot document (`step-6/project-snapshot.md`) listing every file with its full contents.

Output: merge report showing baseline choice, any selective picks, and rationale.

### Step 7: Test & Fix
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [4, 6]
- output: step-7/test-results.md
- human_in_loop: false

Run the project in `step-6/project/` and verify it works using the acceptance criteria from {step-4}.

**Testing tiers** — apply in order. Each tier gates on what's available, but the orchestrator must make reasonable effort to SET UP what's needed (install npm packages, start services, launch headless browsers) rather than immediately punting to "manual."

**Tier 1: Static (always run)**
- Syntax validation for every file (e.g., `node --check *.js`, `python -m py_compile *.py`, `bash -n *.sh`, `jq . *.json`)
- Lint checks if a linter is present or trivially installable
- Dependency manifest validation (package.json parseable, requirements.txt installable in dry-run mode)
- **Anti-pattern scan**: check for known bug patterns in the project type (see project-type checklists below)

**Tier 2: Runtime (run if deps are available or can be started)**
- Install dependencies (`npm install`, `pip install`, etc.)
- For CLI tools: run with sample input from the acceptance criteria, verify output
- For scripts: execute with test data, check results
- For projects with Docker/services: start services, verify health endpoints respond
- For web apps: serve locally and verify with headless browser (see Tier 3)
- For browser extensions: load in headless Chrome and verify (see Tier 3)

If Tier 2 deps are truly unavailable (e.g., proprietary hardware, paid API with no test key), **skip gracefully** — document what was skipped and why. But "headless browser not set up" is NOT a valid skip reason — install it.

**Tier 3: Interaction testing (required for any project with a UI)**

This tier is NOT optional for UI projects. If the project has clickable elements, form inputs, overlays, popovers, or any user interaction, those interactions MUST be tested programmatically before delivery.

**Browser extensions:**
```bash
# Install Puppeteer if needed
npx puppeteer browsers install chrome
# Launch headless Chrome with extension loaded
# Navigate to a test page (generate one if the project doesn't include one)
# Verify: overlay elements appear in DOM
# Verify: simulated click on interactive elements produces expected DOM changes
# Verify: focus changes don't destroy UI state
```

Generate a test harness (`step-7/test-harness.js`) that:
1. Launches headless Chrome with `--load-extension=<path>` and `--disable-extensions-except=<path>`
2. Navigates to a test page (create `step-7/test-page.html` with representative content)
3. Waits for the extension's content script to inject (poll for extension-specific DOM elements)
4. For each acceptance criterion that involves user interaction:
   - Simulate the interaction (click, type, focus, blur)
   - Assert the expected DOM change occurred
   - Log PASS/FAIL with details
5. Screenshot the page after each test for the audit step

**Web apps:**
```bash
# Serve the app locally (python3 -m http.server, npx serve, etc.)
# Launch headless browser via Puppeteer/Playwright
# Verify: page loads without console errors
# Verify: key UI elements exist in DOM
# Verify: primary user interactions produce expected state changes
# Screenshot for audit
```

**Project-type anti-pattern checklists** (Tier 1 static checks):

Browser extensions:
- `focusout` handler that calls `setTimeout` without checking if the blur target is the extension's own UI → CRITICAL: will destroy overlays on click
- Overlay with `pointer-events: none` parent but no `pointer-events: auto` on interactive children → CRITICAL: clicks won't register
- Mirror overlay that copies fewer than 15 CSS properties from the target element → IMPORTANT: text alignment will drift
- `position: fixed` overlay without scroll/resize sync → IMPORTANT: overlays will misalign on scroll
- `innerText` offsets used with `textNode` walkers without normalization → IMPORTANT: range positions will be wrong for block elements
- `getBoundingClientRect().width` used for overlay sizing without subtracting scrollbar → IMPORTANT: wrapping mismatch on scrollable elements

Web apps:
- Event listeners on dynamically created elements without delegation → IMPORTANT: handlers silently lost
- `innerHTML` with user-provided content without sanitization → CRITICAL: XSS
- Form submission without client-side validation matching acceptance criteria → IMPORTANT

CLI tools:
- `process.exit()` or `sys.exit()` in library code (not just entry point) → IMPORTANT
- Missing input validation on the primary input path → IMPORTANT

**Tier 4: Manual (document-only, last resort)**
- ONLY for interactions requiring physical hardware (GPU, Bluetooth, specific devices)
- ONLY for interactions requiring authenticated third-party services with no test mode
- Write concrete manual test instructions with exact steps and expected results
- Everything else MUST be automated in Tiers 1-3

Fix any errors found during Tiers 1-3 (syntax errors, missing dependencies, runtime crashes, interaction failures). Iterate until checks pass or 3 fix attempts are exhausted. On exhaustion, report what's working and what isn't — do NOT enter an infinite fix loop.

The 3-attempt fix limit is specific to this step. After 3 failed fixes, move to Step 8 with a partial-pass status — but flag any Tier 3 interaction failures as CRITICAL in the test results, since these indicate the primary UX is broken.

After testing (whether all pass or partial-pass): regenerate the project snapshot as `step-7/project-snapshot.md` reflecting the current state of all project files (including any fixes applied). This updated snapshot is consumed by Step 8. Also include `step-7/test-screenshots/` if any were captured.

Output: test results document showing what was tested at each tier, what passed, what was fixed, exact commands used, and screenshots if available.

### Step 8: Code Audit
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: [7]
- output: step-8/
- human_in_loop: false

Audit the complete project. The orchestrator inlines four artifacts into this prompt:
1. The locked scope statement from `step-0/scope-lock.md`
2. The acceptance criteria and project slug from {step-4}
3. The cut list from {step-4} (section 6: "Cut list — what was removed and why")
4. The project snapshot from `step-7/project-snapshot.md` (all file contents, post-test/fix)

**Using the cut list**: Items on the cut list are deliberate simplifications, not bugs. If you encounter code that seems to be missing a feature or taking a shortcut, check the cut list first. Only flag it as a finding if it's NOT covered by a cut list entry.

**Correctness**:
- Does the code actually do what the scope statement says?
- Are there logic errors, off-by-one bugs, race conditions?
- Do edge cases crash or produce wrong output?

**Security** (OWASP-aware):
- XSS vulnerabilities in any HTML/JS output
- SQL injection if any database interaction
- Command injection if any shell execution
- Unsafe deserialization, path traversal, etc.
- Hardcoded secrets or credentials

**Simplicity** (scope discipline):
- Any features or code that weren't in the scope statement?
- Unnecessary abstractions, over-engineered patterns?
- Dead code, unused variables, redundant logic?
- Could any component be simpler without losing functionality?

**Quality**:
- Consistent style
- Reasonable error handling (not excessive, not absent)
- Would this be easy to hand to someone else?

Ignore: `node_modules/`, `dist/`, `.venv/`, lockfiles, and other generated artifacts.

Output: audit findings as CRITICAL / IMPORTANT / MINOR with file paths and line numbers. Include a "scope creep check" section explicitly.

### Step 9: Fix Audit Findings & Deliver
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [4, 7, 8]
- output: step-9/delivery.md
- human_in_loop: false

Convergence analysis of all three audit outputs ({step-8}). Fix all CRITICAL and IMPORTANT findings in the project files in `step-6/project/`. For MINOR findings, fix if trivial, skip if the fix adds complexity.

**Delivery gate** — after fixes, the project must pass ALL of the following before being copied to finals/:

1. **Tier 1 re-run**: all static checks pass (syntax, lint, manifests)
2. **Tier 3 re-run** (if applicable): re-run the interaction test harness from Step 7. Primary user interactions must work. If Step 7 produced `test-harness.js`, execute it against the fixed project.
3. **Acceptance criteria**: re-verify each criterion from {step-4}
4. **No unresolved CRITICALs**: every CRITICAL audit finding must be addressed

If the delivery gate fails after fixes, iterate (up to 2 additional fix rounds). If still failing, deliver with a prominent **KNOWN ISSUES** section listing what's broken and why, so the user knows what to expect. Do NOT silently deliver broken code.

Copy the final project files to `outputs/finals/{project-name}/` (project slug from {step-4}).

Output a delivery document:
- What was built (one paragraph)
- How to run it (exact commands)
- Acceptance criteria results (with PASS/FAIL per criterion)
- Delivery gate results (Tier 1, Tier 3, acceptance — all PASS/FAIL)
- Audit findings addressed
- Any known limitations or KNOWN ISSUES
- File listing with brief description of each file

## Final Output
A working, tested, audited code project in `outputs/finals/{project-name}/`. The delivery document (`step-9/delivery.md`) in the run directory provides setup instructions and audit results.
