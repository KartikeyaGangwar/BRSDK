# Academic Reproducibility

Reproducibility is a core tenet of the BRSDK framework. This document outlines how to ensure your simulated datasets are deterministic and scientifically valid.

## Determinism in BeamNG
BeamNG's soft-body physics engine ticks at `2,000 Hz`. However, BRSDK samples telemetry inside `updateGFX` at configurable `LOG_HZ` (default `100 Hz`, bounded by `min(LOG_HZ, fps)`), so render frame drops can introduce slight variations in sampling intervals.

BRSDK mitigates this by logging the exact `elapsed_since_last_log` and `dt` values per row (see [Signal Reference](SIGNAL_REFERENCE.md)). Offline interpolation should use `elapsed_since_last_log` rather than assuming a constant delta.

## Memory Management

Garbage Collection (GC) latency spikes in Lua can introduce timing jitter that disrupts simulation logging fidelity. As detailed in the [Architecture overview](ARCHITECTURE.md), BRSDK reuses pre-bound `layoutFns` getter closures and the flat `rowBuf` row buffer during `collectRow` (clearing trailing slots without recreating tables) and buffers VFS writes via `FLUSH_EVERY_ROWS = 50`.

To verify this locally:
1. Enable Lua debug profiling in the BeamNG console.
2. Run BRSDK for 10,000 frames.
3. Observe Lua GC memory behavior during logging.

## Version Pinning
When publishing a paper, you **must** cite the exact version of BRSDK used (refer to our [Citation format](../README.md#citation)), as the internal math of the layout modules can change between major releases. Always store the paired `*_session.json` sidecar alongside your published CSVs (see [Dataset Specification](DATASET_SPECIFICATION.md)), as it records `sdk_version`, `log_hz`, `physics_rate`, and vehicle configuration metadata used during extraction.
