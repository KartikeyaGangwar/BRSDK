# BRSDK Python SDK

> **Version 2.0.1** · [GitHub](https://github.com/KartikeyaGangwar/BRSDK) · [PyPI](https://pypi.org/project/brsdk)

Official Python interface for loading, inspecting, and analysing telemetry
datasets produced by the **BeamNG Research SDK (BRSDK)**.

---

## What is BRSDK?

BRSDK records configurable soft-body vehicle telemetry in-engine (default `100 Hz` via `updateGFX`, bounded by `min(LOG_HZ, fps)` alongside BeamNG's 2,000 Hz physics step) from [BeamNG.drive](https://www.beamng.com) to support vehicle dynamics and **Simulation-to-Real (Sim2Real)** research. Each recording consists of:

- A **telemetry CSV** containing timestamped signal columns (continuous velocities,
  wheel speeds, suspension travel and compression velocity, tire slip energy, etc.)
- A **session JSON sidecar** (`*_session.json`) containing validated metadata
  (`vehicle_name`, `vehicle_config`, `log_hz`, `physics_rate`, `sdk_version`, and sandboxed Vehicle Lua sentinels)

This Python SDK parses, validates (`SessionMetadata` via Pydantic V2), and structures these recordings into immutable Polars / Apache Arrow `Dataset` objects (`17/17` unit tests passing). *(Optional PyTorch/Minari integration hooks are listed in extras as planned downstream adapters.)*

---

## Installation

```bash
pip install brsdk                  # core only
pip install "brsdk[ml]"            # + PyTorch and Minari (offline RL)
pip install "brsdk[viz]"           # + Matplotlib and Plotly
pip install "brsdk[all]"           # everything
```

---

## Quickstart

```python
import brsdk

dataset = brsdk.load("telemetry_20240801_143022.csv")

# Strongly typed metadata from *_session.json
print(dataset.session.vehicle_name)  # "Ibishu Pessima"
print(dataset.session.log_hz)        # 100

# Polars DataFrame — native columnar computation
df = dataset.dataframe
print(df.schema)

# Perform columnar operations using Polars expressions
fast_frames = df.filter(df["vel_x"].abs() > 5.0)
print(f"High-velocity frames count: {len(fast_frames)}")
```

---

## Architecture

```
brsdk.load()
    │
    ├─ brsdk.io          — CSV DataReader implementation & _session.json resolution
    ├─ brsdk.metadata    — Pydantic V2 models (SessionMetadata)
    └─ brsdk.core        — Immutable Dataset class (Polars DataFrame + metadata bind)
```

Dependency direction is strictly one-way (`io` and `metadata` are independent; `core` binds them without defensive DataFrame cloning).

---

## Design Decisions

The canonical data model is defined in
[RFC-0001](rfcs/rfc-0001-canonical-data-model.md).

Key decisions:

| Decision | Choice | Reason |
|----------|--------|--------|
| Compute engine | Polars | Arrow-backed; lazy evaluation; no GIL contention |
| Memory format | Apache Arrow | Columnar memory layer (`to_arrow()`), planned zero-copy bridge to PyTorch |
| Metadata validation | Pydantic V2 | Compiled validation core; strict mode parsing (`*_session.json`) |
| ML export (planned) | DLPack | Framework-agnostic zero-copy tensor interchange (`brsdk[ml]` extra) |
| Offline RL (planned) | Minari | Modern standard; successor to D4RL (`brsdk[ml]` extra) |

---

## Pages

- [API Reference](api/index.md)
- [Tutorials](tutorials/quickstart.md)
- [RFC-0001: Canonical Data Model](rfcs/rfc-0001-canonical-data-model.md)
- [Changelog](changelog.md)
- [Contributing](contributing.md)

---

## Licence

Apache License, Version 2.0 — see
[LICENSE](https://github.com/KartikeyaGangwar/BRSDK/blob/main/LICENSE).

## Citation

```bibtex
@software{brsdk2026,
  title   = {{BRSDK}: {BeamNG} Research SDK},
  author  = {Gangwar, Kartikeya and {BRSDK Contributors}},
  year    = {2026},
  url     = {https://github.com/KartikeyaGangwar/BRSDK},
}
```
