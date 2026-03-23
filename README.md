# Single-Shot Code

A multi-model code generation pipeline built on [Claude Code](https://claude.ai/claude-code). One prompt in, working code out. Internally it applies production rigor — plan, research, simplify, implement, test, audit, fix — so you don't manage intermediate steps.

## What This Is

A 9-step workflow that uses tri-model convergence (identical prompts to three LLMs) to generate complete, tested, audited code projects from natural language descriptions.

**Key design decisions:**
- **Scope is sacred.** Locked at pre-flight, threaded through every step, verified at audit. If it wasn't requested, it doesn't get built.
- **Simplicity over completeness.** A working 50-line script beats a 500-line "properly engineered" project. Vanilla over framework, inline over abstracted, fewer files over more.
- **Tri-model convergence.** Same prompt to gpt-5.3-codex + gpt-5.4 + gemini-3.1-pro-preview. Three implementations merged into one. Three audits converged into one fix pass.
- **Test what matters.** Acceptance criteria only — not test infrastructure. Tier 1 (static), Tier 2 (runtime), Tier 3 (interaction testing with Puppeteer for UI projects).
- **Audit for subtraction.** The audit step removes code at least as often as it adds. Scope creep is the primary failure mode.

## How It Works

```
User: "build me a pomodoro timer app"
        |
        v
Pre-flight: Lock scope, assign project slug
        |
        v
Step 1: Tri-model requirements & tech stack (3 outputs → merged)
        |
        v
Step 2: Tri-model architecture & implementation plan (3 outputs → merged)
  +-- Step 3: Tri-model documentation research (parallel with Step 2)
        |
        v
Step 4: Plan review & simplification (Claude)
        |  (aggressive scope cuts, verified API patterns, domain context)
        v
Step 5: Tri-model implementation (3 complete codebases in envelope format)
        |
        v
Step 6: Merge & write files (Claude picks baseline, selective file swaps)
        |
        v
Step 7: Test & fix (Tier 1-3, up to 3 fix attempts)
        |
        v
Step 8: Tri-model code audit (3 independent audits)
        |
        v
Step 9: Fix audit findings & deliver (convergence analysis, fixes, delivery gate)
        |
        v
Output: Working project in outputs/finals/{project-name}/
```

### The File Envelope

Step 5 produces code as structured text documents, not files. This prevents three model processes from fighting over the filesystem:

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
```

Step 6 parses the envelopes, merges the best elements from three implementations, and writes actual files.

### Plan-Provided Mode

For complex projects, you can skip Steps 1-2 by providing a pre-authored plan in `plans/{project-slug}.md`. This is useful when requirements and architecture have already been designed and audited separately.

```
"run single-shot-code with plan plans/my-complex-app.md"
```

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed and authenticated
- [Codex CLI](https://github.com/openai/codex) installed and authenticated
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed and authenticated
- Node.js and npm (for Tier 3 interaction testing via Puppeteer)
- `curl` (for URL verification in Step 3)

## Usage

Open Claude Code in this directory and describe what you want built:

```
"build me a CLI tool that converts CSV to JSON"
```

```
"make a browser extension that highlights all links on the page"
```

```
"create a pomodoro timer web app with start/pause/reset"
```

The orchestrator locks scope, runs the 9-step pipeline, and delivers a working project to `outputs/finals/`.

## Directory Structure

```
CLAUDE.md                              # Workflow-specific instructions
workflow.md                            # 9-step pipeline definition
plans/                                 # Pre-authored plan documents (optional)
templates/                             # Reserved for future templates
outputs/
  runs/                                # Run directories (gitignored)
  finals/                              # Delivered projects (gitignored)
  run-log.jsonl                        # Run history (gitignored)
```

### Output Files (Per Run)

```
outputs/runs/YYYYMMDD_HHMMSS_project-name/
├── manifest.json                      # Execution manifest
├── step-0/
│   └── scope-lock.md                 # Immutable scope statement
├── step-1/                           # Tri-model requirements
├── step-2/                           # Tri-model architecture
├── step-3/                           # Tri-model doc research
├── step-4/
│   └── simplified-plan.md            # Merged & simplified plan
├── step-5/                           # Tri-model implementations (envelope format)
├── step-6/
│   ├── project/                      # Merged project files (on disk)
│   ├── merge-report.md               # Baseline choice + rationale
│   └── project-snapshot.md           # All file contents
├── step-7/
│   ├── test-results.md               # Tier 1-3 results
│   ├── project-snapshot.md           # Post-fix snapshot
│   └── test-screenshots/             # UI test screenshots
├── step-8/                           # Tri-model audit findings
└── step-9/
    └── delivery.md                   # Final delivery document
```

## Testing Tiers

| Tier | Scope | Required |
|------|-------|----------|
| Tier 1: Static | Syntax validation, lint, manifest checks, anti-pattern scan | Always |
| Tier 2: Runtime | Install deps, run with sample input, verify output | When deps available |
| Tier 3: Interaction | Puppeteer/headless browser for UI projects | Required for any UI |
| Tier 4: Manual | Hardware-dependent, paid-API-dependent | Document-only, last resort |

### Anti-Pattern Detection

Tier 1 includes project-type-specific anti-pattern scans:

**Browser extensions:** focusout/setTimeout without UI-target check, pointer-events blocking, CSS property count on mirror overlays, innerText offset mismatches

**Web apps:** innerHTML with unsanitized content, event listeners on dynamically created elements without delegation

**CLI tools:** process.exit in library code, missing input validation

## Delivery Gate

Before a project is copied to `outputs/finals/`, it must pass:
- Tier 1 static checks (all pass)
- Tier 3 interaction tests (if applicable)
- Acceptance criteria (all verified)
- No unresolved CRITICAL audit findings

If the gate fails after fixes, up to 2 additional fix rounds. If still failing, delivered with a prominent KNOWN ISSUES section.

## Customization

### Adjusting Models

Edit the frontmatter in `workflow.md`:

```yaml
default_codex_models: [gpt-5.3-codex, gpt-5.4]
default_gemini_model: gemini-3.1-pro-preview
```

### Writing a Plan Document

For complex projects, create `plans/{project-slug}.md` with:
- Scope lock (one-sentence scope statement)
- Requirements and acceptance criteria
- Architecture and file structure
- Domain context (values, constraints, design principles)

The workflow skips Steps 1-2 and uses your plan directly.

## Privacy

- Generated projects stay local (gitignored in `outputs/`)
- Tracked files contain the pipeline engine plus any plan documents you create in `plans/` (plan files describe project architecture, not personal data — if yours contain sensitive details, add `plans/*.md` to `.gitignore`)
- During execution, your project description and generated code are sent to model providers (Anthropic Claude, OpenAI Codex, Google Gemini) as part of the multi-model process

## Limitations

- Text files only — no binary assets (images, fonts). Use CDN URLs instead.
- Fix limit of 3 attempts per testing round. Projects with deep bugs may need manual intervention.
- Requires three CLI tools with active subscriptions.
- Complex multi-system projects benefit from plan-provided mode — the natural language path works best for focused, single-purpose projects.

## License

MIT
