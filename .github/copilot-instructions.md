# Repository guidance

- This repository contains three independent ASP.NET Core applications, a Dapr-based Azure Container Apps workshop, and the MkDocs site in `docs`.
- The checked-in applications target .NET 10. Workshop participants can follow the .NET 8, 9, or 10 examples; do not assume that lesson snippets are the same as the completed applications.
- Keep version-specific lesson tabs, included snippets, SDK and runtime image tags, and debugger paths consistent when changing a supported .NET version. Do not add a new version without validating it.
- Container Apps target ports must match the HTTP port exposed by the app image. Dapr component names and app IDs must stay consistent across code, documentation, and deployment configuration.
- Do not commit credentials or connection strings. Use the existing configuration and secret-store patterns.
- Build affected applications individually with `dotnet build <project.csproj>`; use the `workshop-validation` skill for changes spanning the workshop.
- The docs site is built with `make build-docs` and its Docker-based MkDocs image; preserve existing workshop examples and relative snippet paths.
