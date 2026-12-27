# Dataset Specification

BRSDK produces datasets intended for offline machine learning, system identification, and reinforcement learning. For a full breakdown of the signals contained in this dataset, refer to the [Signal Reference](SIGNAL_REFERENCE.md).

## Output Format
- **Format**: CSV (Comma-Separated Values).
- **Encoding**: UTF-8.
- **Header**: Present on the first line.
- **Null Values**: Represented as empty strings (`,,`).

## Session Metadata Sidecar
For every `telemetry_<vehicleID>_<timestamp>.csv` generated, a sibling `telemetry_<vehicleID>_<timestamp>_session.json` (`*_session.json`) file is produced. This file contains RFC 8259 metadata strictly necessary for dataset reproduction (including `unavailable_from_vehicle_lua` sentinels where Vehicle Lua sandbox APIs are restricted).

### Example Sidecar
```json
{
  "sdk_version": "2.0.0",
  "logger_version": "2.0.0",
  "schema_version": "2",
  "log_hz": 100,
  "physics_rate": 2000,
  "wheel_count": 4,
  "beamng_version": "unavailable_from_vehicle_lua",
  "map_name": "unavailable_from_vehicle_lua",
  "vehicle_name": "bastion"
}
```

## Loading Datasets (Python)
The official [Python SDK (`brsdk`)](../python/README.md) is the standard interface for loading BRSDK datasets. It processes sidecar metadata, validates schema definitions, and returns a typed `Dataset` object backed by a Polars DataFrame.

## Legacy CSV Layout Compatibility
If BRSDK is configured to use the `legacy_csv` layout, the CSV will be byte-for-byte compatible with telemetry parsers built prior to v2.0.0 modularization. The columns follow strict ordering defined by the [Architecture Layout Engine](ARCHITECTURE.md):

1. Kinematics (Time, Pos, Vel, Acc, GForce)
2. Orientation (Yaw, Pitch, Roll, Angular Velocity)
3. Driver Inputs (Throttle, Brake, Steering, etc.)
4. Powertrain & Thermals
5. Environment & Damage
6. Wheels (Sequential: `wheel0_speed`, `wheel0_slip`... `wheel3_brake_temp`)
