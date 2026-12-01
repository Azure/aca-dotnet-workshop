---
name: workshop-validation
description: Validate changes to the .NET and Dapr workshop across applications, lesson snippets, and container examples.
---

# Workshop validation

1. Identify affected applications and lesson stages. The completed applications live in the three `TasksTracker.*` directories; lesson snippets live under `docs/aca`.
2. Verify versioned lesson examples use separate tabs labeled exactly `.NET <major>` for every supported version so linked tab selection works. Check that each tab includes a distinct file named for its version (for example, `Program-dotnet10.cs` for `.NET 10`), even if the contents match another version. Do not reuse another version's file; show version-neutral examples once outside the .NET tabs. Check that the included files agree with the selected target framework and package versions, and preserve all versions not explicitly requested for removal.
3. Build each affected application with `dotnet build <project.csproj>`. For snippet changes, check the includes and, where practical, build the relevant lesson stage.
4. For container changes, check SDK and runtime tags, application port, and Container Apps target port together. Build the affected Dockerfiles if Docker is available.
5. For documentation changes, run `make build-docs` if Docker is available. Report missing tools and any Azure or Dapr integration checks not run; do not claim those checks passed.
6. For support additions or removals, validate the before/after support matrix supplied by the [dotnet-support agent](../../agents/dotnet-support.agent.md). Added versions need matching files and compatible SDKs, frameworks, and packages; removed versions must leave no dangling includes or active support claims within the requested scope. Keep completed application targets separate from the lesson support matrix.
