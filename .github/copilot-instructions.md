# Copilot instructions

## Repository layout and working directory

- The git repository root is `/.../speckit-tcxtool`. The .NET solution and application are under `tcxtool/`.
- Run build, format, test, Docker, and application commands from `tcxtool/`.
- The solution is `JoakimSoftware.TcxTool.slnx`; SDK 11.0.100 is pinned by `tcxtool/global.json`.
- `.specify/memory/constitution.md` is authoritative for project design and quality gates. Read it before implementation or architectural changes. `CLAUDE.md` in `tcxtool/` contains repository-specific lessons and workflows.

## Build, test, format, and run

From `tcxtool/`:

```zsh
dotnet build JoakimSoftware.TcxTool.slnx
dotnet format JoakimSoftware.TcxTool.slnx --verify-no-changes
dotnet test JoakimSoftware.TcxTool.slnx
./run.zsh
```

The local app is available at `http://localhost:5169`.

Run one test class or method with xUnit filtering:

```zsh
# One test class
dotnet test tests/JoakimSoftware.TcxTool.Tests/JoakimSoftware.TcxTool.Tests.csproj \
  --filter "FullyQualifiedName~JoakimSoftware.TcxTool.Tests.Web.PageRoutesTests"

# One test method
dotnet test tests/JoakimSoftware.TcxTool.Tests/JoakimSoftware.TcxTool.Tests.csproj \
  --filter "FullyQualifiedName=JoakimSoftware.TcxTool.Tests.Web.PageRoutesTests.AnUnknownAddressGetsTheNotFoundPageInTheLayoutAsync"
```

The complete quality gate requires Docker Compose. Check `docker info` first and use port 8081 if 8080 is occupied:

```zsh
docker compose -f compose.yaml -f compose.test.yaml up \
  --build --abort-on-container-exit --exit-code-from tests

# Alternative host port
TCXTOOL_HOST_PORT=8081 docker compose -f compose.yaml -f compose.test.yaml up \
  --build --abort-on-container-exit --exit-code-from tests
```

Docker run:

```zsh
docker compose up --build app       # http://localhost:8080
docker compose down
```

## Architecture

- `src/JoakimSoftware.TcxTool.Parser/` is a standalone BCL-only class library. It parses TCX XML, produces immutable activity models, reads/writes pipe-delimited activity and states CSV files, and performs atomic conversion writes. It must not reference ASP.NET Core or the Web project.
- `src/JoakimSoftware.TcxTool.Web/` is the Blazor Web App. It owns hosting, HTTP endpoints, Razor components, application state, CSV analysis, and timeline layout.
- `tests/JoakimSoftware.TcxTool.Tests/` is the only test project. It contains parser, bUnit, HTTP pipeline, architecture, support, and fixture coverage.
- Conversion flow: `TcxParser` parses a `Stream` into typed TCX records; `TcxCsvConverter` builds both activity and states CSV content in memory, then writes temporary files and moves them into the configured CSV directory.
- The Web project does not let pages open analysis files directly:
  - `CurrentCsvStore` is the only reader/writer of `tcxtool-state.json`.
  - `CurrentActivityLoader` loads the current activity CSV.
  - `CurrentStatesLoader` loads the companion states CSV.
  - Pages consume typed status/result records from these services.
- Static server-side rendering is the default. Interactive Server is opt-in per component, not global.
- The Timeline page uses C# to calculate chart positions and a browser custom element in `wwwroot/js/timeline.js` to render D3 charts. D3 is vendored locally.

## Project conventions

- Use file-scoped namespaces and one public type per file. Public parser APIs require XML documentation comments.
- Parser XML input starts with a secure `XmlReader`: `DtdProcessing.Prohibit`, `XmlResolver = null`, and a bounded entity expansion limit. Do not use `XDocument.Parse` or `XmlDocument.Load` for raw input or paths.
- `async` methods and async test methods end in `Async`. Private instance fields use `_camelCase`; types, methods, properties, and static fields follow PascalCase as configured by `.editorconfig`.
- Parsed TCX data uses immutable `record` types. Components stay small and use strongly typed parameters; parsing and mapping belong in C# code-behind or services rather than Razor markup.
- Every project must retain `Nullable`, `ImplicitUsings`, `TreatWarningsAsErrors`, and `AnalysisLevel` settings. Do not suppress warnings or disable build/style enforcement to make the build pass.
- Tests are test-first. For HTTP tests, use `Support/TcxToolWebFactory`, never bare `WebApplicationFactory<Program>`, because real state and CSV paths must not be touched. For bUnit tests, use `Support/BunitTcxToolServices`.
- Read test XML through `Support/SecureXml.Load` and resolve repository fixtures through `Support/RepositoryRoot.Combine(...)`.
- Add routes and navbar entries together: `PageRoutesTests` asserts the exact route set and `MainLayoutTests` asserts the visible navigation.
- Keep real data under `tcxtool/data/tcx/` and generated CSV/state data out of code and test fixtures. These files contain real GPS data and are git-ignored.
- Before a feature implementation, follow the Spec Kit feature artifacts under `tcxtool/specs/<feature>/` and the workflow in `tcxtool/CLAUDE.md`. The feature workflow is specify, clarify, plan, tasks, analyze, implement, then converge.
