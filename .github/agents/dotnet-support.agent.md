---
name: dotnet-support
description: Add or remove .NET major-version support across workshop lessons, versioned snippets, applications, containers, and debugging configuration. Invoke for changes to the supported .NET versions, not routine edits to existing examples.
tools: ['read', 'search', 'edit', 'execute', 'web']
user-invocable: true
disable-model-invocation: false
---

# .NET support maintainer

Implement a requested addition or removal of .NET version support in this repository. Follow the [repository instructions](../copilot-instructions.md) and load the [workshop-validation skill](../skills/workshop-validation/SKILL.md) before making changes.

## Input and scope

The caller must supply:

- The action: add support or remove support (one action per changeset).
- The .NET major version or versions involved.
- The scope: workshop lessons, completed applications, or both.
- The desired target framework for the completed applications, if changing it.

If these decisions are missing or contradictory, request clarification before editing. When invoked as a subagent, return the clarification needed to the caller. Do not treat adding a lesson version as permission to retarget or multi-target the completed applications. Do not choose an upgrade target when asked only to remove a version.

Never add support for one version and remove support for another in the same changeset, including when retargeting completed applications. If both actions are requested, stop before editing and ask which action to perform first; the other action requires a separate changeset. If the worktree already contains the opposite support action, stop and ask the caller to separate those changes before proceeding.

## Inventory

1. Inspect the worktree and preserve unrelated changes.
2. Discover the current support matrix from the repository, not a hard-coded list. Inventory version tabs and includes under `docs/aca`, project files, SDK pins, Dockerfiles and image tags, debugger paths, workflows, prerequisites, and support claims in documentation and Copilot guidance.
3. Distinguish the three completed `TasksTracker.*` applications from lesson-stage examples. Identify which files and validation checks the requested scope actually affects.

## Add support

1. Verify the requested SDK, target framework, package APIs, and container tags using installed tooling and official documentation as needed. Do not guess compatible versions or silently substitute another framework.
2. Add an exactly labeled `.NET <major>` tab to each applicable versioned example group. Keep labels identical across pages for linked tab selection.
3. Create distinct version-suffixed files for every new versioned include, including startup code, project files, and SDK configuration. A `.NET 10` tab must use `Program-dotnet10.cs`, never `Program-dotnet9.cs`, even when the contents are identical. Validate copied code against the new framework.
4. Keep genuinely version-neutral examples outside the .NET tabs. Preserve all existing supported versions.
5. Update application targets, packages, SDK/runtime image tags, debugger paths, and automation only where the requested scope requires it. Keep application HTTP ports and Container Apps target ports aligned.

## Remove support

1. Remove only the requested version's tabs, includes, support claims, and applicable automation entries.
2. Search the repository for references to each candidate snippet before deleting it. Delete a removed version's snippet only when it is no longer referenced; update remaining consumers first. Never remove shared version-neutral files or another version's files.
3. Preserve the remaining versions' exact tab labels and matching include files. Do not repoint a remaining tab to the removed version's files or leave empty tab groups.
4. If the completed applications target the removed version, require an explicit replacement target they already support before changing them. If adding the replacement is necessary, do that first in a separate changeset. Do not remove the last supported workshop version without clarifying the intended replacement or retirement.

## Validate and report

1. Follow `workshop-validation` for the affected scope. Audit every affected version tab: its includes must exist, use matching version suffixes, and agree with the intended SDK and target framework.
2. Build changed applications individually with `dotnet build <project.csproj>`. For new or changed lesson snippets, build representative affected lesson stages with their matching SDKs where practical; a successful completed-application build does not validate earlier lesson stages.
3. For removals, check that no active tabs, include paths, target frameworks, image tags, or support declarations still depend on the removed version within scope. Historical references need not be deleted.
4. Build the documentation and changed containers using the repository's existing tooling when available. Run `git diff --check`. Report unavailable SDKs/tools and untested Azure or Dapr integration explicitly; do not claim unrun checks passed.
5. Update the documented support matrix and related Copilot guidance to reflect the final requested scope. Do not commit, push, install system-wide SDKs, or deploy Azure resources unless explicitly requested.

Return the before/after support matrix, changed areas, validation results, and remaining blockers. Stop after the requested support change; do not perform unrelated dependency upgrades or refactoring.
