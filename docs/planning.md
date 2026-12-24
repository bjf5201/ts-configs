# Implementation roadmap

1. Design the module manifest format --> CURRENT STEP
   - Define the manifest schema.
   - Establish profiles vs. capabilities.
   - Define module dependencies and compatibility.
   - Define how modules contribute files, dependencies, scripts, and configuration.
   - Establish conflict-resolution rules.
2. Establish the pnpm workspace
   - Create the monorepo structure.
   - Set up the scaffolding engine package.
   - Set up the CLI package.
   - Establish the module directory structure.
   - Configure shared development tooling.
3. Build the module resolution engine
   - Discover available modules.
   - Resolve dependencies between modules.
   - Validate selections.
   - Detect incompatible modules.
   - Determine execution order.
4. Build the composition engine
   - Merge package dependencies.
   - Compose package scripts.
   - Generate TypeScript configurations.
   - Compose linting and formatting configurations.
   - Resolve configuration conflicts.
5. Build the scaffolding generators
   - Copy and render files.
   - Generate package.json.
   - Generate project configurations.
   - Generate GitHub workflows.
   - Generate README documentation.
6. Implement initial modules
   - Core.
   - Frontend.
   - React capability.
   - Library.
   - Vite + Rolldown build capability.
   Verify Core + Frontend + React + Library together.
7. Build the CLI
   - Interactive project configuration.
   - Project name and destination.
   - Profile and capability selection.
   - Configuration preview.
   - Project generation.
8. Testing and quality assurance
   - Unit tests for the engine.
   - Integration tests for module combinations.
   - Generated-project validation.
   - CI workflow.
   - Documentation verification.
9. Package and publish
   - Configure npm package exports.
   - Configure package distribution.
   - Add versioning and release automation.
   - Publish the initial npm release.

## Proposed Project Structure

```bash
typescript-scaffolder/
│
├── packages/
│   ├── cli/
│   │   ├── src/
│   │   ├── test/
│   │   └── package.json
│   │
│   ├── engine/
│   │   ├── src/
│   │   ├── test/
│   │   └── package.json
│   │
│   └── modules/
│       ├── core/
│       │
│       ├── profiles/
│       │   ├── frontend/
│       │   ├── backend/
│       │   ├── library/
│       │   └── cli/
│       │
│       └── capabilities/
│           ├── react/
│           ├── vue/
│           ├── vite/
│           └── obuild/
│
├── test/
│   └── integration/
├── .devcontainer/
├── .github/
├── .husky/
├── .vscode/
├── pnpm-workspace.yaml
├── package.json
├── pnpm-lock.yaml
├── .mise.toml
├── .oxlintrc.json
└── .oxfmtrc.json
```

- The `./packages/cli` and `./packages/engine` will be separate workspace (NPM) packages.
- CLI => handles user interaction
- Engine => handles module discovery, validation, composition, and generation
- Keep the `./packages/modules` as a single package which owns all the data/config inside for now
- So, there are three workspace packages:
    1. `@