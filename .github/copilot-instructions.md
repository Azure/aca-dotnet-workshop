# Repository guidance

- This repository contains three independent ASP.NET Core applications, a Dapr-based Azure Container Apps workshop, and the MkDocs site in `docs`.
- The three checked-in applications target .NET 11 only. Workshop participants can follow the .NET 11, 10, 9, or 8 examples; do not assume that lesson snippets are the same as the completed applications.
- Use separate, exactly labeled `.NET <major>` tabs for every supported lesson version (currently `.NET 11`, `.NET 8`, `.NET 9`, and `.NET 10`), with `.NET 11` first, so MkDocs keeps the selections in sync. Each tab must include its own file with the matching version suffix (for example, `.NET 11` must include `Program-dotnet11.cs`, never `Program-dotnet10.cs`), even when the file contents are identical. Put truly version-neutral examples outside the .NET tabs so they can be shown once.
- For requests to add or remove .NET version support, invoke the [`dotnet-support` agent](agents/dotnet-support.agent.md). Pass one action (add or remove), versions, scope (lessons, completed applications, or both), and any requested replacement application target. Never combine adding and removing support in one changeset; ask which action to perform first and handle the other in a separate changeset. Routine edits to already-supported examples do not require delegation.
- Keep version-specific lesson tabs, included snippets, SDK and runtime image tags, and debugger paths consistent when changing a supported .NET version. Do not add a new version without validating it.
- Keep the completed applications' VS Code launch paths and pre-launch builds (including Dapr task dependencies) paired to their target. Keep single-target lesson commands version-neutral where possible.
- Container Apps target ports must match the HTTP port exposed by the app image. Dapr component names and app IDs must stay consistent across code, documentation, and deployment configuration.
- Do not commit credentials or connection strings. Use the existing configuration and secret-store patterns.
- Build affected applications individually with `dotnet build <project.csproj>`; use the `workshop-validation` skill for changes spanning the workshop.
- The docs site is built with `make build-docs` and its Docker-based MkDocs image; preserve existing workshop examples and relative snippet paths.
