# BeamNG Research SDK (BRSDK)

![BRSDK Banner](assets/banner.svg)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Version](https://img.shields.io/badge/version-2.0.1-green.svg)]()
[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--1973--7532-green.svg)](https://orcid.org/0009-0009-1973-7532)
[![BeamNG](https://img.shields.io/badge/BeamNG.drive-v0.32+-orange.svg)]()
[![BeamNG Tech](https://img.shields.io/badge/BeamNG.tech-v0.32+-orange.svg)]()
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21729606.svg)](https://doi.org/10.5281/zenodo.21729606)

**Author & Maintainer:** [Kartikeya Gangwar](https://github.com/KartikeyaGangwar) ([ORCID: 0009-0009-1973-7532](https://orcid.org/0009-0009-1973-7532))

BRSDK is a deterministic in-engine telemetry framework and scientific Python SDK designed to support vehicle dynamics, system identification, and **Simulation-to-Real (Sim2Real)** research within **BeamNG.drive** and **BeamNG.tech**.

## Background and Motivation
A major challenge in autonomous vehicle control and reinforcement learning is the **Sim2Real reality gap**: neural controllers and state estimators trained on simplified or rigid-body simulators often miss transient chassis and suspension dynamics. 

BeamNG resolves vehicle structures as 2,000 Hz soft-body spring-mass lattices. While external socket bridges (like TCP polling) typically downsample telemetry and omit structured vehicle provenance, **BRSDK** injects an orchestrator directly into the Vehicle Lua VM, samples configurable domain signals during `updateGFX` (default `100 Hz`, configurable via `LOG_HZ` up to render/update rate), and pairs every CSV dataset with a validated RFC 8259 `_session.json` metadata sidecar read into **Polars / Apache Arrow** via the `brsdk` Python SDK.

## Key Features
- **In-Engine Soft-Body Access**: Queries BeamNG's soft-body vehicle states directly inside the Vehicle Lua VM (kinematics, orientation, powertrain, thermals, wheels, suspension, damage, environment) without external socket roundtrips.
- **Pre-Allocated Closure & Buffer Reuse**: Evaluates pre-bound layout closures into a reused `rowBuf` array (`FLUSH_EVERY_ROWS = 50` buffered VFS flushes) to minimize per-frame Lua table churn.
- **Orthogonal Domain Modules**: Modular telemetry architecture across 9 sensor domains plus `metadata` (`kinematics`, `orientation`, `driverInputs`, `powertrain`, `thermals`, `wheels`, `suspension`, `damage`, `environment`).
- **Configurable Layout Engine**: Supports backward-compatible `legacy_csv` schemas and ordered research layouts.
- **JSON Metadata Sidecars**: Every dataset includes an RFC 8259 `_session.json` containing vehicle physics parameters, config paths, `log_hz`, `physics_rate`, and game/VM provenance.
- **Typed Python SDK (`brsdk`)**: Validates sidecars with **Pydantic V2** and loads telemetry directly into **Polars DataFrames** backed by **Apache Arrow** columnar memory (zero-copy `.to_arrow()` verified at `50,000 x 47` rows in ~113 ms). *(Optional PyTorch/Minari integration hooks are listed in extras as planned downstream adapters.)*

## Architecture Overview
BRSDK is built on a clean separation of concerns inside the Vehicle Lua VM:
- **Modules**: Perform high-frequency read-only queries against BeamNG APIs.
- **Registry**: The canonical registry for signal metadata, units, and data types.
- **Layout Engine**: Formats dynamic module signals into an ordered array.
- **Logger**: An I/O orchestrator that writes buffered records to disk via the Virtual File System (VFS).

For full details, see [ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Research Data Pipeline

![Research Pipeline](docs/images/pipeline.svg)

## Installation

BRSDK supports both **BeamNG.drive** (simulation) and **BeamNG.tech** (research platform).

1. Download the latest `BRSDK_v2.0.0.zip` release.
2. Extract the contents into your BeamNG user folder:
   - *BeamNG.drive*: `C:\Users\YourUser\AppData\Local\BeamNG.drive\0.32\mods\unpacked\BRSDK\`
   - *BeamNG.tech*: `C:\Users\YourUser\AppData\Local\BeamNG.tech\0.32\mods\unpacked\BRSDK\`
3. **Critical Folder Structure**: Your extracted mod folder MUST contain both the `lua/` and `scripts/` directories at the root level.
   - `scripts/`: Contains `modScript.lua`. BeamNG's engine automatically discovers files named `modScript.lua` during mod mounting to initialize the GameEngine extension.
   - `lua/`: Contains the actual telemetry payload (`lua/vehicle/extensions/brsdk/`). Without this, the vehicle will have no modules to load.

**How it loads:**
1. BeamNG discovers `scripts/telemetryLogger/modScript.lua` and executes it.
2. `modScript.lua` loads `lua/ge/extensions/telemetryLoggerGE.lua` into the GameEngine VM.
3. `telemetryLoggerGE` observes when a vehicle spawns and uses `queueLuaCommand` to inject the high-frequency logger directly into the sandboxed Vehicle Lua VM.

*Note: The `lua/` directory must not be placed directly in the user folder root; it must reside within an unpacked mod directory to allow `modScript.lua` to initialize.*

## Quick Start
1. Launch BeamNG and load any map and vehicle.
2. The logger will automatically mount and begin recording.
3. Drive the vehicle to generate telemetry.
4. Close the game or reset the vehicle to finalize the files.
5. Retrieve your datasets from the expected output folder: `[BeamNG User Path]/0.32/telemetry/`.

## Output Examples

**Expected CSV Output:** (`telemetry_[ID]_[TIMESTAMP].csv`)
![CSV Example](docs/images/csv_example.png)

**Expected JSON Output:** (`telemetry_[ID]_[TIMESTAMP]_session.json`)
![Session JSON Example](docs/images/session_json_example.png)

## Documentation
Technical documentation and references:
- [Python SDK (`brsdk`)](python/README.md)
- [API Reference](docs/API_REFERENCE.md)
- [Signal Reference](docs/SIGNAL_REFERENCE.md)
- [Dataset Specification](docs/DATASET_SPECIFICATION.md)
- [Reproducibility Guide](docs/REPRODUCIBILITY.md)

## Citation
If you use BRSDK in your published research, please cite it using the provided `CITATION.cff` file, or via the following BibTeX:
```bibtex
@software{gangwar2026brsdk,
  author  = {Kartikeya Gangwar},
  title   = {BeamNG Research SDK (BRSDK)},
  year    = {2026},
  version = {2.0.1},
  url     = {https://github.com/KartikeyaGangwar/BRSDK},
  license = {Apache-2.0},
  doi     = {10.5281/zenodo.21729606}
}
```
The preferred citation is automatically available through GitHub's
"Cite this repository" feature using the included CITATION.cff file.

## License
BRSDK is released under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for more details.

## Contributing
Please see [CONTRIBUTING.md](CONTRIBUTING.md) and our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on submitting pull requests and reporting issues.

## Acknowledgements
The author acknowledges the BeamNG developers and research community for software support and feedback.
