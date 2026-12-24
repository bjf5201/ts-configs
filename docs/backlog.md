# Backlog

## Features & Stories

- Have the `ts-configs/engine` package load a module from a directory using a module's manifest
  - Given a directory containing a [valid module manifest](./milestone-1/manifest-schema.md), the engine can load that manifest and return the module's information
  - Given a directory containing an [invalid module manifest](./milestone-1/manifest-schema.md), the engine returns an appropriate error message.
    - Schema itself is incorrect
    - The files/dependencies that the schema points to are incorrect
