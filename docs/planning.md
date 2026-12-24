# Implementation roadmap

## Backlog

[See Backlog here](backlog.md)

## Milestones

1. Design the module manifest format --> CURRENT STEP
   - [x] Define the manifest schema.
   - [ ] Establish profiles vs. features.
   - ~~Define module dependencies and compatibility.~~
   - ~~Define how modules contribute files, dependencies, scripts, and configuration.~~
   - ~~Establish conflict-resolution rules.~~  [^1]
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
│       └── features/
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
- Keep the `./packages/modules` as a single package which owns all the data/config inside for now
  - CLI => handles user interaction via CLI interface
  - Engine => handles module discovery, validation, composition, and generation logic
  - Modules => holds the actual modules, **inititally only including the *profile* `core:base`**
- So, there are three workspace packages:
    1. `@ts-configs/cli`
    2. `@ts-configs/engine`
    3. `@ts-configs/modules`

## Profiles vs Features

- **Profiles** are collections of configurations or dependencies?
- **Features** include a *single* dependency or file/configuration.
- **Features** can be a part of a **Profile**?

[^1]: Saved these features for future development
