# Module Manifest Schema

I want the manifest to be *declarative* code versus *imperative* code.

The manifests job is to tell the engine:
    1. What a module is
    2. What a module needs (dependencies)
    3. What a module contributes (files & configs)

**To begin with, modules will simply contribute files such as `tsconfig.json`**

The engine should then take that information and decide *how* to process it.

## Manifest Sections

| Section | Purpose | Format | Required? |
| --- | --- | --- | --- |
| schemaVersion | Versioning for this schema format | number | Yes |
| id | Unique module identifier | string | Yes |
| version | Represents the module definition version, not necessarily an independetly published npm package. Just the module definition version. | string | No |
| description | Brief description of the defined module | string | No |

## Manifest Structure

### Module Identifiers

Our module identifiers are as follows:

```json
core:base

profile:frontend
profile:backend
profile:library

feature:react
feature:vite
feature:obuild
```

## Sample Manifest Schema

We will start simply and evolve this. *This is a living document and will be updated*.

```json
{
    "schemaVersion": 1,
    "id": "profile:frontend",
    "version": "0.1.0",
    "description": "Frontend application configuration",
}
```
