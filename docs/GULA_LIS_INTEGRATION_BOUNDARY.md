# LabLink-Core integration boundary with GULA LIS

**Status:** design contract for staged integration; no production device connection is authorized by this document.  
**Branch:** `integration/gula-lab-contract-2026-12`

## Responsibility

LabLink-Core owns analyzer connectivity, transport framing, vendor adapters, device registry, raw message capture, offline edge buffering, and delivery diagnostics. It does not own patient identity, laboratory orders, clinical specimen acceptance, result authorization, or final clinical result release. Those remain in GULA / GULA LIS.

## Required processing path

1. Receive a device message over an approved connector.
2. Validate transport framing, checksum, size, encoding, and device registration.
3. Persist the immutable raw message and its SHA-256 digest with a generated message ID.
4. Resolve the device to an authorized facility and laboratory scope.
5. Resolve the specimen/order using a trusted barcode mapping supplied by the LIS integration; do not fuzzy-match a patient and silently attach results.
6. Map vendor test codes through a versioned, approved mapping table.
7. Quarantine unknown devices, unknown tests, invalid checksums, ambiguous specimens, and out-of-scope messages.
8. Submit a candidate observation to GULA LIS with an idempotency key and correlation ID.
9. GULA LIS independently validates specimen/order state, units, reference-range context, and permissions.
10. Only GULA LIS can accept, review, verify, and release the clinical result.

## Event envelope

Every outbound message must carry:
- `contract_version`
- `event_id`
- `event_type`
- `producer`
- `facility_id`
- `device_id`
- `correlation_id`
- `idempotency_key`
- `occurred_at` and `received_at`
- `payload_schema`
- `raw_message_sha256`
- `mapping_version`

No patient name, national ID, or unnecessary PHI is allowed in device logs or event metadata.

## Safety requirements

- Device identity is allowlisted and scoped to a facility/lab; a client-supplied lab ID is never authoritative.
- No automatic clinical validation or release is permitted.
- Raw messages are retained separately from normalized observations.
- An unknown or ambiguous mapping fails closed into quarantine.
- Reprocessing is idempotent and records the mapping version used.
- Offline queues are encrypted at rest, bounded, monitored, and retain retry/dead-letter state.
- Client timestamps never decide conflict winners.
- Commands sent to analyzers require an explicit allowlist, authorization, audit, and device capability checks; no arbitrary command passthrough.
- Logs and test fixtures contain synthetic data only.

## Verification

- ASTM frame fragmentation, checksum failures, invalid terminators, oversized frames.
- Device disconnect/reconnect and duplicate message delivery.
- Unknown device and facility mismatch.
- Unknown/ambiguous barcode and test mapping.
- Unit conversion and reference-range context validation.
- Duplicate result ingestion and idempotent replay.
- GULA unavailable, timeout, retry, dead-letter, and recovery.
- Offline queue persistence across process restart.
- Secret scanning, dependency audit, and license review.

## Non-goals

This contract does not select or certify any analyzer model, authorize live commands, approve clinical reference ranges, or establish national device procurement standards. Each device adapter and mapping requires technical and clinical verification before activation.

## Related repositories

- GULA: https://github.com/samertts/gula-platform
- BLS-Track: https://github.com/samertts/Receipt-and-delivery
- LabLink-Core: https://github.com/samertts/LabLink-Core
