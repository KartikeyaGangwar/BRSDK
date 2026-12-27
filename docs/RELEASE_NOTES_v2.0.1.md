# BeamNG Research SDK (BRSDK) v2.0.1

**BRSDK (BeamNG Research SDK)** is an open-source, dual-runtime computational framework engineered to support vehicle dynamics, system identification, and **Simulation-to-Real (Sim2Real)** research within **BeamNG.drive** and **BeamNG.tech**.

Operating directly inside BeamNG's sandboxed **Vehicle Lua VM** during `updateGFX` (default `100 Hz` configurable via `LOG_HZ`, bounded by `min(LOG_HZ, fps)` alongside BeamNG's `2,000 Hz` soft-body physics solver), BRSDK uses pre-bound closures (`layoutFns`), a reused row buffer (`rowBuf`), and buffered VFS flushes (`FLUSH_EVERY_ROWS = 50`) to export structured telemetry paired with RFC 8259 `*_session.json` provenance metadata sidecars. Downstream, the `brsdk` Python SDK provides Pydantic V2 validation (`SessionMetadata`) and immutable Polars DataFrames backed by Apache Arrow columnar memory (`to_arrow()`).

---

## Key Capabilities

- **In-Engine Soft-Body Telemetry (`updateGFX`)**: Queries vehicle dynamics directly inside the Vehicle Lua VM (9 sensor domains plus `metadata`) without external socket roundtrips.
- **Reused Row Buffer & Pre-Bound Closures**: Pre-bound `layoutFns` closures, a reused `rowBuf` table, and periodic `FLUSH_EVERY_ROWS = 50` VFS disk flushes minimize per-frame Lua table churn.
- **RFC 8259 Provenance Metadata Sidecars**: Every dataset includes an automated `*_session.json` sidecar capturing `log_hz`, `physics_rate`, vehicle configurations, and `"unavailable_from_vehicle_lua"` sandbox sentinels.
- **Columnar Scientific Python SDK (`brsdk`)**: Validates sidecars with Pydantic V2 (`SessionMetadata`) and loads telemetry into immutable Polars DataFrames backed by Apache Arrow (`to_arrow()`, verified at `50,000 x 47` rows in ~113 ms with `17/17` tests passing). *(PyTorch/Minari integration hooks are listed in extras as planned downstream adapters.)*

---

## What's Changed in v2.0.1

### Authorship & Metadata Synchronization
- Formally synchronized primary authorship to **Kartikeya Gangwar** ([ORCID: 0009-0009-1973-7532](https://orcid.org/0009-0009-1973-7532)) across `CITATION.cff`, `paper/paper.md`, `pyproject.toml`, package documentation, and release manifests.
- Integrated automated repository metadata sidecar (`.zenodo.json`) for seamless Zenodo DOI indexing, author attribution, and categorical discovery.

### Documentation & Build Verification
- Updated API reference, signal documentation, and reproducibility guides to version `v2.0.1`.
- Verified clean package builds (`brsdk-2.0.1.tar.gz`, `brsdk-2.0.1-py3-none-any.whl`) and automated test suite pass across Python 3.10, 3.11, 3.12, and 3.13.

---

## Quickstart

### Installation

```bash
pip install brsdk
```

Or install from source:

```bash
git clone https://github.com/KartikeyaGangwar/BRSDK.git
cd BRSDK/python
pip install -e .
```

### Loading Telemetry Datasets

```python
import brsdk

# Load dataset with strict *_session.json sidecar validation
dataset = brsdk.load("telemetry.csv")

# Access immutable Polars DataFrame and Apache Arrow representation
df = dataset.dataframe
print(df.head())
arrow_table = df.to_arrow()
```

---

## Citation

If you use BRSDK in your academic or applied research, please cite:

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

- **Author:** Kartikeya Gangwar (Department of Mathematics, University of Delhi, India)
- **ORCID:** [0009-0009-1973-7532](https://orcid.org/0009-0009-1973-7532)
- **Repository:** https://github.com/KartikeyaGangwar/BRSDK
- **Permanent DOI:** [10.5281/zenodo.21729606](https://doi.org/10.5281/zenodo.21729606)
- **License:** Apache License 2.0
