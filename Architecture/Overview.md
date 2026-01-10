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

## Medallion Architecture
Lethe uses the Medallion Architecture, a three stage data model, widely adopted by modern data engineering pracices.
- Bronze: we load the raw data in a table as-is.
- Silver: we standardise columns, enforce schema and data types and apply quality rules. Also, bulk data transformation happen with SQL.
- Gold: we apply the privacy transformations. The result data of this stage are ready for consumption. 