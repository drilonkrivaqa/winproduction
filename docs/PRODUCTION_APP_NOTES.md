# Production app scope (no local storage)

This repo still contains the default Flutter counter sample. The planned production-focused companion app will not persist data locally for now. It will:

- Consume offers/items from an external source (e.g., API provided by the commercial app).
- Show a job queue of items to produce (cutting, welding, glazing, QA/packaging, delivery prep).
- Let operators update stage status in real time without caching the data on-device.
- Depend on live network reads/writes; offline mode and Hive/SQLite caching are explicitly deferred.
- Keep the UI focused on read-only context (offer number, customer, dimensions, materials) plus per-stage status toggles.

Future work (when persistence is allowed) can add:
- Offline snapshots of the queue for floor use.
- Batched stage updates that sync once connectivity is restored.
- Audit logs and per-operator history stored locally for durability.
