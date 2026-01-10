# Overview

## High Level Diagram
[[https://github.com/DeadManLogan/Lethe/wiki/Architecture/lethe_high_level_diagram.png]]

## Core Details
### Runs Locally
The pipeline is designed to run on local. The only dependencies are the python modules we use on the project.

### Explicit Data States
Data is never modified in place. Each transformation step produces a new table, preserving earlier states for validation and auditing.

### Privacy by Design
Privacy transformations are:
- explicit
- documented
- applied after data cleaning

This avoids accidental leakage caused by inconsistent schemas or malformed values.

### Separation of concerns
**Python** handles orchestration, validation, and complex logic.
**SQL** handles bulk data transformations.
**DuckDB** acts as the execution and storage layer.

- Layered model (raw → clean → safe)