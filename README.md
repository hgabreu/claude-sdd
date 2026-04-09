# SDD - Spec-Driven Development

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that brings structured, phase-gated development to AI-assisted coding. Define what you're building before you build it — with requirements, design, tasks, and TDD implementation, each reviewed before moving on.

## Why

AI coding assistants are great at generating code, but without structure they tend to jump straight to implementation. SDD adds a lightweight process:

1. **Steering** captures your project's patterns and conventions so the AI stays aligned
2. **Requirements** (in EARS format) define *what* to build, not how
3. **Design** translates requirements into architecture and interfaces
4. **Tasks** break the design into sized, ordered work items
5. **Implementation** follows TDD — tests first, then code

Each phase produces a reviewable artifact. You approve before moving on.

## Install

```bash
# Add the marketplace
claude plugin marketplace add <repo-url>

# Install the plugin
claude plugin install sdd@claude-sdd
```

Or for local development:

```bash
claude --plugin-dir /path/to/claude-sdd
```

## Quick Start

```bash
# 1. Scaffold SDD structure in your project
/sdd:setup

# 2. Bootstrap project context from your codebase
/sdd:steering

# 3. Start a specification
/sdd:spec-init "user authentication with OAuth2 and MFA"

# 4. Generate requirements
/sdd:spec-requirements user-authentication

# 5. Generate technical design (auto-approve requirements)
/sdd:spec-design user-authentication -y

# 6. Generate implementation tasks (auto-approve design)
/sdd:spec-tasks user-authentication -y

# 7. Implement with TDD
/sdd:spec-impl user-authentication 1.1
```

## Skills

### Setup & Context

| Skill | Description |
|-------|-------------|
| `/sdd:setup` | Initialize `sdd/` directory structure and copy default settings into a project |
| `/sdd:steering` | Bootstrap or sync project context (product, tech stack, structure) |
| `/sdd:steering-custom` | Create domain-specific steering (API standards, testing, security, etc.) |

### Specification Workflow

| Skill | Description |
|-------|-------------|
| `/sdd:spec-init <description>` | Create a new spec from a project description |
| `/sdd:spec-requirements <feature>` | Generate EARS-format requirements |
| `/sdd:spec-design <feature> [-y]` | Create technical design from requirements |
| `/sdd:spec-tasks <feature> [-y]` | Generate sized implementation tasks |
| `/sdd:spec-impl <feature> [tasks]` | Execute tasks using TDD |
| `/sdd:spec-status <feature>` | Show progress, versions, and staleness |

### Validation (Optional)

| Skill | Description |
|-------|-------------|
| `/sdd:validate-gap <feature>` | Analyze gap between requirements and existing code |
| `/sdd:validate-design <feature>` | Interactive design quality review (GO/NO-GO) |
| `/sdd:validate-impl [feature] [tasks]` | Verify implementation against specs |

## Workflow

```
/sdd:setup          Set up project structure (once)
     |
/sdd:steering       Bootstrap project context (once, sync as needed)
     |
/sdd:spec-init      Initialize a specification
     |
/sdd:spec-requirements   Generate requirements ──> review & approve
     |
  [/sdd:validate-gap]    Optional: analyze existing code
     |
/sdd:spec-design         Generate design ──> review & approve
     |
  [/sdd:validate-design] Optional: design quality review
     |
/sdd:spec-tasks          Generate tasks ──> review & approve
     |
/sdd:spec-impl           Implement with TDD
     |
  [/sdd:validate-impl]   Optional: verify against specs
```

The `-y` flag auto-approves the previous phase. Use it when you've already reviewed the artifacts.

## Project Structure

After running `/sdd:setup` and `/sdd:steering`, your project will have:

```
sdd/
├── settings/           # Rules and templates (customizable per-project)
│   ├── rules/          # Decision frameworks (EARS format, design principles, etc.)
│   └── templates/      # Document templates (specs, steering)
├── steering/           # Project context (product, tech, structure)
└── specs/              # Feature specifications
    └── <feature>/
        ├── spec.json          # Metadata, versions, dependencies
        ├── requirements.md    # EARS-format requirements
        ├── design.md          # Technical design
        ├── research.md        # Discovery findings
        └── tasks.md           # Implementation tasks
```

## Versioning

Each spec artifact (requirements, design, tasks) is independently versioned using semver in `spec.json`:

- **MAJOR** — breaking changes (removed requirements, scope changes)
- **MINOR** — additive changes (new requirements, new components)
- **PATCH** — clarifications and fixes

Cross-references track what each artifact was based on, so `/sdd:spec-status` can detect staleness (e.g., design based on requirements v1.0.0 when requirements are now v2.0.0).

## Customization

The default rules and templates are copied into your project's `sdd/settings/` on setup. They're yours to modify:

- **Rules** (`sdd/settings/rules/`) — EARS format, design principles, task generation guidelines
- **Templates** (`sdd/settings/templates/`) — document structures for specs and steering

Changes only affect your project. Plugin updates won't overwrite your customizations.

## License

Apache 2.0 — see [LICENSE](LICENSE).
