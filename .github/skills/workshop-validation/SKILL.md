---
name: workshop-validation
description: Validate changes to the .NET and Dapr workshop across applications, lesson snippets, and container examples.
---

# Workshop validation

1. Identify affected applications and lesson stages. The completed applications live in the three `TasksTracker.*` directories; lesson snippets live under `docs/aca`.
2. Verify .NET version-specific tabs and their included files agree on target framework and package versions. Preserve the supported .NET 8 and 9 lesson paths when changing .NET 10.
3. Build each affected application with `dotnet build <project.csproj>`. For snippet changes, check the includes and, where practical, build the relevant lesson stage.
4. For container changes, check SDK and runtime tags, application port, and Container Apps target port together. Build the affected Dockerfiles if Docker is available.
5. For documentation changes, run `make build-docs` if Docker is available. Report missing tools and any Azure or Dapr integration checks not run; do not claim those checks passed.
