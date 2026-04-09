---
name: setup
description: Initialize SDD directory structure and copy default settings into a project. Run this before using any other SDD skill for the first time.
allowed-tools: Bash, Read, Write, Glob
---

# SDD Project Setup

<background_information>
- **Mission**: Scaffold the `sdd/` directory structure in the current project, copying default templates and rules from the plugin so other SDD skills can function
- **Success Criteria**:
  - `sdd/settings/` populated with default rules and templates
  - `sdd/specs/` and `sdd/steering/` directories exist
  - Existing project files are never overwritten
</background_information>

<instructions>
## Core Task
Ensure the current project has a working `sdd/` directory with all required settings, templates, and rules.

## Execution Steps

### Step 1: Detect Current State
- Use **Glob** to check which of these exist:
  - `sdd/settings/rules/`
  - `sdd/settings/templates/`
  - `sdd/specs/`
  - `sdd/steering/`

### Step 2: Copy Defaults
- Locate the plugin's bundled defaults at `${CLAUDE_PLUGIN_ROOT}/defaults/settings/`
- For each file in the defaults tree, check if the corresponding file already exists at `sdd/settings/...`
  - **If missing**: copy it from the plugin defaults
  - **If exists**: skip it (never overwrite user customizations)
- Create `sdd/specs/` and `sdd/steering/` directories if they don't exist

### Step 3: Verify
- Confirm all expected files are in place
- Report what was created vs what was already present

## Important Constraints
- **Never overwrite** existing files — only fill gaps
- **Idempotent** — safe to run multiple times
- **No content generation** — this skill only scaffolds structure, it does not generate steering or specs
</instructions>

## Output Description

```
✅ SDD Setup Complete

## Created:
- sdd/settings/rules/ (9 files)
- sdd/settings/templates/specs/ (6 files)
- sdd/settings/templates/steering/ (3 files)
- sdd/settings/templates/steering-custom/ (7 files)
- sdd/specs/
- sdd/steering/

## Already present:
- (list any files that were skipped)

## Next steps:
- Run `/sdd:steering` to bootstrap project context
- Run `/sdd:spec-init <description>` to start your first specification
```

## Safety & Fallback
- **Plugin defaults missing**: If `${CLAUDE_PLUGIN_ROOT}/defaults/settings/` is not found, report error and suggest reinstalling the plugin
- **Permission errors**: Report specific path and suggest checking filesystem permissions
