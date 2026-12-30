# Event System

**Status: Draft.** Defines transient communication for long-running operations and durable state transitions.

## Event envelope
Every event contains `eventId`, `schemaVersion`, `jobId` or `sessionId`, monotonically increasing `sequence` within that job/session, `timestamp` (UTC ISO-8601), and `type`. Payloads are type-specific and must not contain secrets.

## Event types
- `job.state_changed`: previous and current state plus reason.
- `process.stdout` / `process.stderr`: chunk or line, stream name and truncation metadata.
- `job.progress`: phase, optional percentage and human-readable status.
- `job.warning`: stable warning code and safe explanation.
- `job.completed`: result/artifact references.
- `job.failed`: structured error.
- `job.cancelled`: cancellation and cleanup outcome.
- `device.changed`: device state snapshot/change.
- `logcat.line`: structured device log record.

## Delivery and ordering
- Persist durable state transitions before publishing the corresponding event.
- Sequence numbers allow clients to detect gaps and duplicates.
- Events are best-effort notifications; SQLite/job snapshots are authoritative.
- UI must recover after navigation/reconnect by querying current job state and last sequence.
- Do not assume stdout ordering across separate streams.

## Backpressure
Bound in-memory queues and UI rendering. Batch log chunks, cap individual payload size, and preserve full diagnostic output in local files. Surface dropped UI chunks without silently losing the durable log.

## Cancellation
Cancellation is a command, not an event. Publish state changes and final cleanup outcome. A cancellation request does not mean the process tree has already exited.

## Privacy
Redact secrets before persistence and publication. Avoid sending full environment dumps, command arguments containing credentials or unnecessary personal paths.

## Testing
Test ordering, duplicate events, gaps, reconnect, high-volume output, redaction, cancellation races and app restart during active jobs.
