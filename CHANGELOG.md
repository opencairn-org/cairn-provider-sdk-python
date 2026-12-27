# Changelog

All notable changes to the Cairn provider SDK for Python are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/), and the
project follows [Semantic Versioning](https://semver.org/) with the release
rule of [docs/adr/0002](docs/adr/0002-release-lockstep-with-core.md): the
major.minor tracks cairn-core. Dates are ISO-8601.

## [Unreleased]

## [0.8.0] — 2026-12-27

The contract of cairn-core 0.8: multisport. A multisport event (triathlon,
duathlon, brick workout) is one activity per leg. Every leg is its own
`ActivitySourcePayload` with its own external id; the legs share
`multisport_group` and carry `multisport_leg_index` (from 1) and
`multisport_leg_count`. The change-over between two legs is a payload of the
new type `ACTIVITY_TYPE_TRANSITION`. Needs cairn-core 0.8.0 or later; a worker
built on this release reports a release `v0.8.n`.

### Added
- `cairn/` regenerated from cairn-core v0.8.0: `ACTIVITY_TYPE_TRANSITION`,
  `MultisportRef`, `Activity.multisport`, and `multisport_group`,
  `multisport_leg_index` and `multisport_leg_count` on
  `ActivitySourcePayload`.
- `testing.validate_activity` checks the multisport fields the way core reads
  them: all three together and the leg index from 1 up to the leg count. Core
  drops an incomplete reference without an error, which leaves the leg as an
  activity of its own; a test now fails instead.

## [0.7.2] — 2026-12-11

Drop-in for 0.7.1, works with any core 0.7. Waiting out a rate limit no longer
uses up a job's retries, found while fixing
[opencairn-org/cairn-core#299](https://github.com/opencairn-org/cairn-core/issues/299).

### Fixed
- `Worker`: deliveries deferred by `RetryLaterError` or `ParserTooOldError` no
  longer spend the `MAX_DELIVERIES` failure budget. JetStream's delivery count
  includes them, so a job that waited out a rate limit was terminated on its
  first transient error afterwards. Each instance remembers the deferrals it
  saw, in memory and LRU-bounded (`DEFERRED_MEMORY`). Deferrals it did not see
  (after a restart, or handled by another replica) fall back to the raw
  count, the old behaviour, so with several replicas the protection is
  partial. `Job.delivered` is unchanged: the raw delivery count.
- `Worker`: an exception while settling a message (a failed `nak`, `term` or
  failure publish) no longer ends that job kind's consumer; it is logged and
  the message is redelivered after AckWait.
- `Worker.publish_failure`: an exception whose `code` is not a string (an
  HTTP status, say) no longer breaks the envelope and leaves the job
  redelivering forever; the code is stringified.

### Added
- `Worker.MAX_DEFER_AGE_S` (default 24 h, `None` disables it) and
  `MIN_DEFER_DELIVERIES` (default 10): a job still raising `RetryLaterError`
  this long after core published it, and delivered at least this often, is
  terminated with a `retry_later_exhausted` failure envelope of class
  rate-limited, so it no longer circulates forever. A job that only sat
  queued past the age still waits. Age and count come from the stream (store
  time, delivery count), the same on every replica; failures stay on
  `MAX_DELIVERIES`.
- `FakeMsg` takes `stream_seq`, `stream`, `consumer` and `timestamp` to model
  redeliveries of one message.

## [0.7.1] — 2026-11-06

First release, extracted from cairn-provider-garmin 0.7.0. Implements the
cairn-core 0.7 worker contract and is released in lockstep with cairn-core
0.7.1; cairn-provider-garmin 0.7.1 is built on it.

### Added
- `Worker`: NATS connection (enrollment token or user/password), the core
  release check (ADR 0005), presence heartbeat, manifest publish with
  `provider_meta`, one durable pull consumer per registered job kind
  (`fetch_source`, `parse_blob`, `backfill`, `reconcile`, `import_metrics`,
  `import_gear`) with ack extension, bounded retries, `parser_too_old`
  back-off and `RetryLaterError`, the `discover`, OAuth-exchange and webhook
  verify responders, and the webhook event consumer.
- Results: claim-checked `publish_result`, `publish_failure` envelopes,
  `publish_reconcile_result`, `enqueue_fetch` with deterministic msg-ids.
- `archive`: envelope, best-effort archive, result upload, download with
  re-presign. `creds`: `cairn.creds.<provider>.get`. `reconcile`: window,
  watermark and coalescing helpers. `versions`: release and parser rules.
- `TokenSource` over `cairn.tokens.*` with an in-process cache, worker-driven
  refresh and a cross-instance refresh lock in the `cairn_rate_limits` KV
  bucket (`lock.<provider>.<account_id>`, compare-and-set lease).
- `oauth`: `exchange_code` (body or Basic client auth, PKCE verifier, extra
  parameters, account id from the response or a lookup) and `refresh_grant`.
- `RateLimiter`: the Go worker's KV bucket semantics (`<provider>:<app_id>:<window>`,
  CAS reservations, `sync_usage`, `force_refill`) with per-second, minute,
  quarter-hour, hour and day windows plus custom ones.
- `webhooks`: constant-time HMAC sign/verify (hex/base64, body or
  timestamp+body) and the verify wire types.
- `cairn_provider_sdk.testing`: in-memory fakes (`FakeNC`, `FakeJS`, `FakeKV`,
  `FakeMsg`, `FakePullSub`, `make_worker`) and an integration kit
  (`NatsServer`, `bootstrap_core`, `FakeCore`, `BlobStore`).
- The generated contract stubs `cairn.v1` and `cairn.worker.v1` ship in the
  distribution; `scripts/sync-proto.sh` regenerates them from cairn-core.
- `examples/minimal`: a runnable worker for a fake provider, tested end to end.
- `cairn_provider_sdk.testing`: `validate_activity`, `validate_metric`,
  `result_problems` and `assert_importable` apply core's import rules to a
  result (activity: known type, time order, durations, IANA timezone;
  metric: user, account and external_id set, a timestamp, one value, a
  health data type or valid store key, the value shape a reserved key
  dictates; a value sent both as a data type and as its reserved store
  twin), as the Go SDK's `sdktest` does. `FakeCore` records the problems of
  every result it collects and `close()` fails on any.
