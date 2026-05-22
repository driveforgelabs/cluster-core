# cluster-core

The runtime that powers every DriveForge cluster.

Handles the telemetry data model, real-time sensor ingestion, layout engine, and theme API. If you want to understand how DriveForge clusters work end-to-end, start here.

## What it does

- Ingests CAN-bus and OBD-II telemetry in real time
- Normalizes data into the DriveForge sensor schema
- Drives the cluster rendering pipeline
- Exposes the theme API consumed by [`cluster-themes`](../cluster-themes)

## Status

`●` stable — v3.2.1

## Related

- [`cluster-themes`](../cluster-themes) — visual themes that run on this runtime
- [`canforge`](../canforge) — CAN capture and decode tooling
- [`forge-ui`](../forge-ui) — shared UI component library

## License

Apache-2.0
