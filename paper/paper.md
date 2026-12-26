---
title: 'BRSDK: A High-Frequency In-Engine Telemetry Framework and Python SDK for Sim2Real Autonomous Vehicle Research in BeamNG'
tags:
  - Python
  - Lua
  - BeamNG
  - autonomous vehicles
  - reinforcement learning
  - sim2real
  - simulation-to-real transfer
  - vehicle dynamics
  - telemetry
  - robotics
authors:
  - name: Kartikeya Gangwar
    orcid: 0009-0009-1973-7532
    corresponding: true
    affiliation: 1
affiliations:
  - name: Department of Mathematics, University of Delhi, India
    index: 1
date: 13 September 2026
bibliography: paper.bib
---

# Summary

A persistent challenge in robotics, autonomous vehicle engineering, and reinforcement learning is the simulation-to-real (Sim2Real) transfer gap: control policies and predictive neural networks trained in simulated environments frequently fail or exhibit instability when deployed on physical vehicles. A primary contributor to this reality gap is the omission or temporal downsampling of high-frequency, non-linear transient dynamics—such as tire slip stick-slip transitions, dynamic suspension damper velocities, structural chassis compliance, and wheel hop—in standard simulation telemetry pipelines.

BeamNG.drive and the research environment BeamNG.tech provide a soft-body dynamics physics engine that resolves vehicle components as spring-mass lattices at 2,000 Hz [@BeamNG:2020]. This mechanical fidelity enables realistic modeling of tire contact patch deformation, chassis torsion, and non-linear suspension dynamics. However, capturing these high-frequency states without degrading the real-time simulation loop presents significant engineering hurdles.

The BeamNG Research SDK (`BRSDK`) is an open-source, dual-runtime framework engineered to extract, serialize, validate, and analyze structured vehicle telemetry from BeamNG. It executes directly inside the sandboxed Vehicle Lua Virtual Machine (VM) during `updateGFX` (at configurable `LOG_HZ`, defaulting to 100 Hz while the underlying physics engine integrates at 2,000 Hz) using pre-bound layout closures and a reused flat row buffer (`rowBuf`) with buffered VFS flushing to minimize per-frame Lua table churn. Downstream, `BRSDK` pairs each telemetry CSV recording with an RFC 8259 `_session.json` metadata sidecar and provides a typed Python library (`brsdk`) backed by Pydantic V2 validation, Apache Arrow columnar memory, and the Polars query engine [@Arrow:2024; @Vink:2024].

# Statement of need

Bridging the Sim2Real gap requires training machine learning models on physical state observations that accurately reflect the continuous dynamics of physical hardware [@Towers:2023]. In BeamNG, vehicle-side code executes inside a Just-In-Time (JIT) compiled Lua VM [@Ierusalimschy:2007]. Conventional data logging approaches within Lua typically construct dynamic tables, strings, and closures inside each frame callback. In a 2,000 Hz physics loop, these operations accumulate uncollected allocations on the Lua heap, triggering periodic garbage collector pauses. These pauses introduce non-deterministic frame stepping, missed samples, and sampling jitter, injecting artificial timing artifacts into the training data that undermine Sim2Real policy robustness.

Furthermore, existing tools lack unified provenance metadata. Telemetry files frequently omit structural vehicle parameters (such as curb mass, component configurations, center-of-gravity offsets, and wheel dimensions) necessary to interpret raw kinematic arrays. Post-processing has historically relied on ad-hoc scripts that parse unstructured comma-separated value (CSV) files with ambiguous data types and undocumented null values.

`BRSDK` addresses these challenges by providing:

1. **Low-overhead in-engine extraction** inside the Vehicle Lua VM via pre-bound closure arrays (`layoutFns`), reused row buffer slots (`rowBuf`), and periodic buffered disk flushes (`FLUSH_EVERY_ROWS = 50`).
2. **Standardized metadata sidecars** (`_session.json`) capturing vehicle configuration parameters, `log_hz`, `physics_rate`, and simulation provenance necessary for reproducible offline analysis.
3. **A typed Python scientific library (`brsdk`)** implementing Pydantic V2 schema validation (`SessionMetadata`) and immutable Polars / Apache Arrow `Dataset` containers (`to_arrow()`).

# State of the field

Researchers developing autonomous driving and vehicle control systems have traditionally chosen between high-level autonomous driving platforms and real-time rigid-body engines:

- **CARLA** [@Dosovitskiy:2017] and **AirSim** [@Shah:2018] provide extensive sensor suites and urban environments, but rely primarily on simplified rigid-body vehicle dynamics (such as PhysX). These engines do not model structural chassis compliance, tire thermal degradation, or component deformation under handling limits, inducing substantial Sim2Real domain shift when transferring controllers to physical platforms.
- **BeamNG-py** provides a Python interface for orchestrating scenarios and interacting with BeamNG.tech via TCP network sockets. However, transferring telemetry over inter-process network sockets introduces latency and bandwidth constraints that limit extraction frequencies to lower rates (typically 10–50 Hz). This subsampling discards transient high-frequency dynamics such as wheel hop, ABS pressure modulation, and suspension damping velocities, which are vital for training controllers intended for physical deployment.

`BRSDK` addresses in-engine telemetry extraction by operating directly within the Vehicle Lua VM. Rather than replacing client-server scenario orchestrators such as BeamNG-py, `BRSDK` functions as a lightweight in-engine instrumentation layer: it queries domain state natively via decoupled modules at configurable rates (`LOG_HZ = 100` Hz default in `updateGFX`, bounded by `min(LOG_HZ, fps)`) and writes buffered CSV records alongside provenance metadata directly to the local filesystem via BeamNG's Virtual File System (VFS).

# Software design

The architecture of `BRSDK` is split across two execution environments: the high-frequency vehicle simulation runtime (Lua) and the analytical post-processing environment (Python).

## In-Engine Telemetry Pipeline (Lua)

In BeamNG, execution is isolated across two distinct virtual machines: the Game Engine (GE) VM and the Vehicle VM. The Vehicle VM executes within the 2,000 Hz physics loop but is strictly sandboxed from game engine APIs (e.g., world level names or rendering states). `BRSDK` orchestrates collection across these runtimes:

1. **Bootstrap Phase**: A Game Engine extension (`telemetryLoggerGE.lua`) boots during mod mounting, monitors vehicle spawning, and injects the vehicle extension (`telemetryLogger.lua`) into the Vehicle VM via `queueLuaCommand`.
2. **Decoupled Modular Architecture**: Signal extraction is partitioned into isolated domain modules (`kinematics`, `orientation`, `driverInputs`, `powertrain`, `thermals`, `suspension`, `wheels`, `damage`, and `environment`) plus `metadata`.
3. **Signal Registry and Layout Engine**: Modules register metadata (signal name, unit, physical type, category) with a central `Registry`. The `Layout Engine` orders these signals into pre-bound closure arrays (`layoutFns`) evaluated once per logging interval in `updateGFX`.
4. **Reused Row Buffer & Buffered VFS Flushes**: Field strings are accumulated into a reused `rowBuf` table indexed by `rowBufN` (cleared without recreating the table) and flushed via `logFile:flush()` every `FLUSH_EVERY_ROWS` rows.

As illustrated in \autoref{fig:architecture}, signal collection is decoupled across the in-engine Vehicle VM and the analytical Python environment.

![BRSDK dual-runtime architecture and telemetry data flow.\label{fig:architecture}](architecture.svg){ width=95% }

## Python Scientific SDK (`brsdk`)

The Python SDK (`python/src/brsdk`) reads, validates, and models the exported telemetry datasets:

- **Immutability & Columnar Representation**: Built in accordance with RFC-0001, the `Dataset` class uses `__slots__` and binds an immutable `polars.DataFrame` (without `df.clone()`) to a validated `SessionMetadata` model. Polars utilizes Apache Arrow columnar memory internally, supporting multi-threaded queries and `.to_arrow()` export for downstream numerical workflows.
- **Metadata Validation and Schemas**: Sidecar JSON files are parsed through Pydantic V2 (`SessionMetadata`) [@Pydantic:2024]. Fields inaccessible from the sandboxed Vehicle Lua VM (such as map identifiers or global engine versions) are handled through explicit sentinels (`"unavailable_from_vehicle_lua"`), ensuring schema validation without rejecting valid experimental sessions.

# Research impact statement

`BRSDK` provides reproducible telemetry data infrastructure for vehicle dynamics and system identification workflows:

- **Verified Python Ingestion & Validation**: The `brsdk` SDK passes all 17 unit tests covering real Vehicle-VM `_session.json` sidecars, sentinel handling, and error paths, and ingests `50,000 x 47` CSV telemetry sessions into Polars/Apache Arrow in ~`113 ms` (~`443k rows/s`).
- **Modular Vehicle Instrumentation**: Enables structured extraction of wheel loads, suspension compression/velocity signals, kinematics, orientation, thermals, and powertrain signals alongside deterministic layout ordering (`legacy_csv`).
- **Reproducible Data Sharing**: By pairing CSV signal arrays with validated `_session.json` sidecars capturing vehicle configuration, `log_hz`, and `physics_rate`, datasets generated via `BRSDK` establish provenance metadata for archival and benchmark publishing.

# AI usage disclosure

Generative artificial intelligence tools (Anthropic Claude and Google Gemini) were used during the development of this software for tasks including unit test scaffolding, documentation cross-linking, formatting verification, and drafting portions of the technical text. All software architecture, physics modeling, algorithmic implementations, and experimental verifications were directed, reviewed, validated, and finalized by the human author, who assumes full responsibility for the contents of the software and manuscript.

# Acknowledgements

The author acknowledges BeamNG GmbH for developing the BeamNG simulation platform and supporting academic vehicle dynamics simulation.

# References
