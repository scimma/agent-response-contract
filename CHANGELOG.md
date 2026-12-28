# Changelog

## 1.1 (unreleased)

- Section 7: adds the `input.source` value `alert_stream`, for data that reached the service in alerts, with optional `brokers` and `detection_id`.
- Section 7: says where `model` and `input` go on a route whose parts can come from different models: on each part, never in the top-level `provenance`. Version 1.0 defined only an answer from one model, so no 1.0 response changes meaning.

## 1.0 (unreleased)

- First version, written from what Crossmatch and SELDON already do: the flat error body and shared codes, limits with `Retry-After` and `retry_after_seconds`, one entry per input, coded caveats, the `provenance` object with model and input members, the calibration status, decimal-string identifiers, `does_not_answer`, and the rule for older shapes. Records where each service conforms on 2026-12-22.
