<p align="center">
  <img src="assets/architect-skills.png" alt="Architect Skills" width="1280">
</p>


# Architect Skills

LLM agent skills for software architecture analysis and review. This repository equips AI agents with reusable capabilities to evaluate system design, review architecture decisions, identify risks, analyze trade-offs, and recommend improvements for scalable, reliable, and maintainable systems.

- **`architect-design-review`** — reviews an approved design spec and generates an architecture report before implementation begins
- **`architect-codebase-review`** — analyzes an existing codebase and generates a current + recommended architecture report

Both skills produce a Mermaid.js HTML report saved to `docs/architecture/review/`.

Evaluation criteria come from `architect-shared/architecture-principles.md`. To add a new review domain, add a new reviewable `##` section there; both public skills will include it automatically when it applies.

## Installation

### Claude Code (recommended — full skill invocation support)

**Global install** (skills available in every project):

```bash
git clone https://github.com/sirius-zuo/architect-skills.git
cd architect-skills
./install.sh claude
```

Then add one line to `~/.claude/CLAUDE.md`:

```
After superpowers:brainstorming writes and the user approves the spec,
always invoke architect-design-review before invoking writing-plans.
```

**Project-local install** (skills available only in current project):

```bash
./install.sh .claude/skills
```

**Verify:**
```bash
# In Claude Code, type:
/architect-design-review
```

### Cursor

Cursor does not have named slash-command skills. To use these instructions in Cursor:

1. Copy the skill content you want into `.cursor/rules/architect.mdc` in your project:

```bash
cat architect-design-review/SKILL.md architect-codebase-review/SKILL.md \
    architect-shared/architecture-principles.md \
    architect-shared/dynamic-review-framework.md \
    architect-shared/diagram-selection.md \
    architect-shared/html-template.md \
    > .cursor/rules/architect.mdc
```

2. In Cursor Agent mode, prompt: *"Follow the architect skill instructions to review the architecture of this project."*

### Windsurf

Similar to Cursor. Add the skill content as a Windsurf rule:

```bash
mkdir -p .windsurf/rules
cat architect-design-review/SKILL.md architect-codebase-review/SKILL.md \
    architect-shared/architecture-principles.md \
    architect-shared/dynamic-review-framework.md \
    architect-shared/diagram-selection.md \
    architect-shared/html-template.md \
    > .windsurf/rules/architect.md
```

Then prompt Cascade: *"Follow the architect workflow instructions in the rules to review the architecture of this project."*

### GitHub Copilot

Add to `.github/copilot-instructions.md` in your project:

```bash
cat architect-design-review/SKILL.md architect-codebase-review/SKILL.md \
    architect-shared/architecture-principles.md \
    architect-shared/dynamic-review-framework.md \
    architect-shared/diagram-selection.md \
    architect-shared/html-template.md \
    >> .github/copilot-instructions.md
```

Then in Copilot Chat: *"Review the architecture of this project following the instructions."*

### OpenAI Codex CLI

Add to `AGENTS.md` in your project root, or to `~/.codex/instructions.md` for global use:

```bash
cat architect-design-review/SKILL.md architect-codebase-review/SKILL.md \
    architect-shared/architecture-principles.md \
    architect-shared/dynamic-review-framework.md \
    architect-shared/diagram-selection.md \
    architect-shared/html-template.md \
    >> AGENTS.md
```

### Gemini CLI

Add to `GEMINI.md` in your project root:

```bash
cat architect-design-review/SKILL.md architect-codebase-review/SKILL.md \
    architect-shared/architecture-principles.md \
    architect-shared/dynamic-review-framework.md \
    architect-shared/diagram-selection.md \
    architect-shared/html-template.md \
    >> GEMINI.md
```

---

> **Note:** The three directories (`architect-design-review/`, `architect-codebase-review/`, `architect-shared/`) must be installed as siblings — the skills reference shared files at `../architect-shared/`.

## Usage

### Design review (automatic after brainstorming)

With the CLAUDE.md hook in place, `architect-design-review` runs automatically after brainstorming approves a spec and before `writing-plans` is invoked. No manual invocation needed.

To run manually: invoke `/architect-design-review` in Claude Code.

### Codebase review (manual)

Invoke `/architect-codebase-review` in any project directory.

## Adding review domains

`architect-shared/architecture-principles.md` is the single source of truth for review criteria. Each reviewable `##` heading becomes a report section in the generated HTML.

Example:

```markdown
## Data Architecture

**Applies to:** design, codebase

### Check for

- Ownership of data domains
- Canonical data models
- Data lineage
- Data retention policies

### Signals of concern

- Multiple systems claim ownership of the same data
- No source of truth
```

Use `**Applies to:** design`, `**Applies to:** codebase`, or `**Applies to:** design, codebase` to control which public skill evaluates a section. Use `**Review role:** Reference only` for vocabulary or guidance sections that should not become report sections.

## Diagram types

Both skills always generate:
- System Context diagram
- Component diagram

Additional diagrams proposed based on the project (user confirms before generating):
- Application diagram
- Data/information architecture
- Sequence diagram
- Integration diagram
- Deployment diagram

## Requirements

- Internet connection required to render diagrams (Mermaid.js loaded via CDN)
- No other dependencies

## Repository Structure

```
architect-skills/
├── architect-codebase-review/   # Reviews existing codebases
│   ├── SKILL.md                 # Skill definition and workflow
│   └── RUNS.md                  # Manual run log (populate after each run)
├── architect-design-review/     # Reviews design specs before implementation
│   ├── SKILL.md
│   └── RUNS.md
├── architect-shared/            # Shared reference files (installed with skills)
│   ├── architecture-principles.md
│   ├── dynamic-review-framework.md
│   ├── diagram-selection.md
│   └── html-template.md
├── tests/                       # Manual test scenarios (repo-only, not installed)
│   ├── architect-codebase-review/scenarios.md
│   └── architect-design-review/scenarios.md
└── contracts/                   # Output contracts for downstream consumers (installed)
    ├── architect-codebase-review.md
    └── architect-design-review.md
```

`tests/` is **not installed** by `install.sh` — it is reference material for maintainers. `contracts/` **is installed** alongside the skills so that consumers have the stable interface spec available locally. `RUNS.md` files are co-located with each skill for easy reference but are also not installed.
