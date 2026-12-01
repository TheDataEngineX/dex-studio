# dex-studio (the DataEngineX runtime)

Layer 1 of TheDataEngineX: the runtime that loads a DataEngineX
project and runs it - the same image on a laptop and in the cloud.

    dataenginex init      create a starter project
    dataenginex check     validate definitions without running
    dataenginex run       run pipelines (Bronze / Silver / Gold)
    dataenginex receipt   show the receipt of a run
    dataenginex serve     local read API over Gold (later)

The CLI command is `dataenginex` (decision 0012 in the dataenginex
repo). The name `dex` belongs to the AI assistant product
(decision 0023) - do not use it for this runtime.

## Rules

- Depends on the dataenginex foundation package (Layer 0) through
  its public API only. Shipped builds install dataenginex from
  PyPI, pinned by minor version - never from a sibling folder.
- The same runtime image runs locally and in the cloud. Nothing in
  this repo may become cloud-only.
- No domain logic here. Domain apps live in their own repos
  (Layer 2).

## Status

Initial version, Apache-2.0. The M0 foundation kernel this runtime
drives is complete in the dataenginex repo.

- On main: the runtime skeleton and the design.
- On feature/m1-local-loop (M1a, in progress): `check`, `run`, and
  `receipt` implemented against the foundation's public API.
- Next: `init` with the retail sample data as the starter template
  (M1b, issue #4). `serve` comes later.

Delivery across the organization is tracked on the
[TheDataEngineX - Delivery](https://github.com/orgs/TheDataEngineX/projects/3)
board.
