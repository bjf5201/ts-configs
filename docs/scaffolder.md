# Scaffolder Plan

## Algorithm

The scaffolder's responsibilities would be:

1. Read the selected profiles and capabilities.
2. Validate dependencies and compatibility.
3. Collect dependencies and scripts.
4. Generate configuration files.
5. Copy source templates.
6. Generate GitHub workflows.
7. Generate documentation.
8. Install dependencies.

## Architecture Decisions

- The generated projects should **not depend on the scaffolder**. They should contain ordinary configuration files and package dependencies.
- The scaffolder should be a **tool used to create projects, not a framework that projects must continuously run**.
- So, this package can be updated without breaking existing projects.

## Architecture

```bash
scaffolder/
└── src/
    ├── index.ts
    │
    ├── selection/
    │   ├── prompt.ts
    │   └── validate.ts
    │
    ├── composition/
    │   ├── resolve.ts
    │   ├── dependencies.ts
    │   ├── scripts.ts
    │   └── configuration.ts
    │
    ├── generators/
    │   ├── package-json.ts
    │   ├── typescript.ts
    │   ├── vite.ts
    │   ├── github-actions.ts
    │   └── readme.ts
    │
    └── utils/
        ├── copy-files.ts
        └── merge-json.ts
```

Use a **simple dependency graph and deterministic generation order**.
