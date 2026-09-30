---
name: requirement-workflow
description: Develop features or behavior changes with persistent requirements, design, implementation paths, focused verification, and status records. Also use to initialize requirement memory or evolve this skill's workflow and templates.
---

# Requirement workflow

## Load the skill

Read the complete [SKILL_DESIGN.md](SKILL_DESIGN.md) inside this skill directory. It defines the current capabilities, initialization, reading SOP, artifact format, verification and status rules. Resolve bundled resources relative to this skill directory, and output paths relative to the user's target repository.

## Route the task

- **Initialize project memory:** locate the target repository and its existing records. If needed, create its `project/README.md` from [the index template](templates/PROJECT_README.md), resolve the template paths, and merge the Requirement Memory entry into the repository's `AGENTS.md`. Preserve existing content and assigned or reserved requirement numbers. The output directory may be absent when the skill starts.
- **Develop or resume a requirement:** initialize missing output infrastructure as described in the design, then read the target project's index. For an existing requirement, read its `README.md`, complete `assets/implementation.yaml`, and task-related source; for a new goal, inspect relevant source and acceptance conditions before creating the record. Check historical baselines against the current working tree. Create new records with [TEMPLATE.md](templates/TEMPLATE.md) and [implementation.yaml](templates/implementation.yaml). Apply the design's document → implement → focused verification → update YAML/PNG → record/status workflow. Planning-only requests finish at the documented plan. Use text and code to understand implementation; inspect PNG when creating or updating it.
- **Evolve this skill:** update this skill's `SKILL_DESIGN.md` first, then synchronize its templates, this entry and the [usage guide](README.md). Update affected project links and memory when necessary. Keep skill definitions and templates in this package; project directories contain usage artifacts.

Preserve unrelated working-tree changes. Report the output record or skill design, implemented result, actual verification and remaining work. Keep current package interface contracts beside the business code.
