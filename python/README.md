# brsdk-python

> **Status**: Production Release (v2.0.1) — Scientific Python SDK.

Official Python SDK for loading, inspecting, and analysing
[BRSDK](https://github.com/KartikeyaGangwar/BRSDK) telemetry datasets.

**Author & Maintainer:** [Kartikeya Gangwar](https://github.com/KartikeyaGangwar) ([ORCID: 0009-0009-1973-7532](https://orcid.org/0009-0009-1973-7532))

---

## Overview

BRSDK records configurable soft-body vehicle telemetry in-engine (default `100 Hz` via `updateGFX`, bounded by simulation/render frame rate alongside BeamNG's 2,000 Hz physics step) from [BeamNG.drive](https://www.beamng.com) to support vehicle dynamics and **Simulation-to-Real (Sim2Real)** research. This Python library parses, validates, and structures those recordings:

- **`brsdk.load()`** — dataset loading with Pydantic V2 schema and `_session.json` sidecar validation (handling sandboxed Vehicle Lua sentinels like `"unavailable_from_vehicle_lua"`)
- **Polars & Arrow-Native** — loads CSV telemetry directly into an immutable `Dataset` backed by `polars.DataFrame` and Apache Arrow (`to_arrow()`) without defensive cloning
- **Typed & Tested** — strict Pydantic V2 models (`SessionMetadata`), `py.typed` marker, and `pytest` unit test suite (`17/17` passing)

## Requirements

| Dependency | Minimum version | Reason |
|------------|----------------|--------|
| Python     | 3.10           | SPEC 0 three-year window |
| Polars     | 1.0.0          | Compute engine (Arrow-backed) |
| PyArrow    | 16.0.0         | Zero-copy Apache Arrow memory layer |
| Pydantic   | 2.5.0          | Metadata boundary validation |

## Installation

```bash
# Core only
pip install brsdk

# With ML adapters (PyTorch + Minari offline RL)
pip install "brsdk[ml]"

# With visualisation (Matplotlib + Plotly)
pip install "brsdk[viz]"

# Full installation (all extras)
pip install "brsdk[all]"

# Development installation (includes pytest, ruff, mypy, build)
pip install -e ".[dev]"
```

### Recommended: `uv`

```bash
uv add brsdk
uv add "brsdk[ml]"
```

## Quickstart

```python
import brsdk

# Load a session — automatically discovers the paired *_session.json sidecar
dataset = brsdk.load("telemetry_20240801_143022.csv")

# Inspect structured metadata (fully typed, Pydantic-validated)
print(dataset.session.vehicle_name)  # "Ibishu Pessima"
print(dataset.session.log_hz)  # 100

# Access the raw Polars DataFrame for arbitrary computation
df = dataset.dataframe
print(df.schema)

# Perform columnar operations with native multithreaded performance
fast_frames = df.filter(df["vel_x"].abs() > 5.0)
print(f"High-velocity frames count: {len(fast_frames)}")
```

## Architecture

The SDK coordinates I/O, schema validation, and columnar data structures:

```
brsdk.load()
    │
    ├─ brsdk.io          — CSV DataReader implementation & _session.json resolution
    ├─ brsdk.metadata    — Pydantic V2 models (SessionMetadata)
    └─ brsdk.core        — Immutable Dataset class (Polars DataFrame + metadata bind)
```

Polars is the canonical in-memory format per
[RFC-0001](docs/rfcs/rfc-0001-canonical-data-model.md).

## Development

```bash
# Clone and set up the development environment
git clone https://github.com/KartikeyaGangwar/BRSDK.git
cd brsdk/python
# Install in editable mode with development dependencies
uv pip install -e ".[dev]"

# Install pre-commit hooks (run once)
uv run pre-commit install

# Run the full quality gate
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest -v
uv run python -m build
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.
All contributions are subject to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

Apache License, Version 2.0 — see [LICENSE](../LICENSE).

## Citation

If you use BRSDK in academic work, please cite:

```bibtex
@software{brsdk2026,
  title   = {{BRSDK}: {BeamNG} Research SDK},
  author  = {Gangwar, Kartikeya and {BRSDK Contributors}},
  year    = {2026},
  url     = {https://github.com/KartikeyaGangwar/BRSDK},
  version = {2.0.1},
}
```
