# SCiMMA Agent Response Contract, version 1.1

This document says how a SCiMMA service answers an agent over HTTP: the shape of a refusal or error, how it says when to retry, how it answers several inputs at once, and how it carries caveats, provenance and calibration. AstroDash, Crossmatch and SELDON follow it. Each service keeps its own conformance tests; this repository holds only the text.

It was written from what Crossmatch and SELDON already do (section 14 names the files). Where the two differ, the spec takes one position, and section 13 records where each service conforms today.

The key words "must", "must not", "should" and "may" are used in their ordinary senses. Each normative statement is followed by one JSON example.

## 1. Scope

- A **contract route** is an HTTP route that a service names, in its own OpenAPI document, as following this contract. Each service chooses its contract routes and lists them there.
- A route outside the contract may keep its existing shape. When such a route refuses for a reason this contract has a code for, it should use the error body of section 3.
- The contract fixes members and codes. It does not fix paths, query parameters, pagination or the domain payload of a success response; each service documents those in its OpenAPI document.

## 2. Versioning

- A contract version is `<major>.<minor>`, currently `1.1`. A release of this repository is tagged `v<major>.<minor>`, and a service cites the tag it follows.
- A minor version adds something an older reader can ignore: a code, an optional member, a new caveat.
- A major version changes something an older reader would misread: a member's meaning, a required member, a code's meaning, or a status.
- A code, once published, never changes its meaning and is never reused.
- A reader ignores a member it does not know, and keeps a code it does not know as given rather than dropping it.
- A service reports the version it follows in `provenance.contract_version` (section 7).

```json
{"provenance": {"service_version": "1.5.0", "contract_version": "1.1"}}
```

## 3. Errors and refusals

A request the service will not or cannot answer gets an error body. The HTTP status says that it is an error; the body says why, in a form a program can branch on.

- The body is a flat JSON object with these members:
  - `code` (required): a fixed snake_case string from section 4 or from the service's own documented codes.
  - `message` (required): a reason a person can read. It may change between releases; a program must not parse it.
  - `retryable` (required): `true` when the same request can succeed later without change, `false` otherwise.
  - `param` (optional): the one request parameter at fault, named as the caller sent it, with a path such as `inputs[3].ra` when it is nested.
  - `params` (optional): several parameters at fault. A body carries `param` or `params`, never both.
  - `retry_after_seconds` (optional, required when the response carries a `Retry-After` header): whole seconds to wait, the same value as the header.
- The body may carry other members, such as a legacy member an older client reads, or a list of choices the caller can pick from. A reader ignores members it does not know.
- An unexpected failure answers `500` with code `internal_error` and a fixed message. The exception text, which can name a host or a file, goes only to the service's log.
- A wrong method on a contract route answers `405` with `method_not_allowed`, and an unknown path under a contract route's prefix answers `404` with `not_found`, both in this shape.
- A refusal must not tell a caller that something exists which the caller may not see. When a resource the caller may not use and a resource that does not exist would be refused, both get the same code, status and message. A service never answers `sign_in_required` or `not_available` for such a resource, because those codes say that it exists.

```json
{
  "code": "invalid_parameter",
  "message": "redshift must be a number between 0 and 2, got 'abc'.",
  "retryable": false,
  "param": "params.redshift"
}
```

## 4. Codes

These codes are shared. A service uses the shared code wherever one fits, and adds its own codes only for reasons the list below does not cover. A service-specific code is snake_case, is listed with its meaning in the service's OpenAPI document, and follows the rule of section 2 that a published code never changes meaning.

| Code | Status | Retryable | Meaning |
|---|---|---|---|
| `invalid_parameter` | 400 | no | A parameter is missing, malformed or out of range; `param` or `params` names it. |
| `unsupported_parameter` | 400 | no | The parameter is valid somewhere but not on this route, so the request was not run. An unknown parameter is refused with this code, by name, rather than ignored. |
| `query_too_expensive` | 400 | no | The request exceeded the service's cost bound. Narrow it; the same request will fail again. |
| `not_found` | 404 | no | The path, or the resource it names, does not exist for this caller. |
| `method_not_allowed` | 405 | no | The method is not supported on this path. |
| `length_required` | 411 | no | The request has a body but declares no length, and the route needs one to enforce its size cap. |
| `payload_too_large` | 413 | no | The request, or one part of it, is over a documented byte cap. The message names the cap. |
| `sign_in_required` | 401 | no | The route needs a signed-in caller. Until the service offers sign-in, the route refuses everyone with this code. |
| `not_available` | 403 | no | The route exists but is switched off on this deployment. |
| `rate_limited` | 429 | yes | This caller is over its rate limit (section 5). |
| `busy` | 503 | yes | The service is at capacity for this kind of work (section 5). |
| `service_unavailable` | 503 | yes | A dependency the service needs, such as its database or cache, is unavailable (section 5). |
| `internal_error` | 500 | no | The service failed. The message is fixed and says nothing about the cause. |

```json
{
  "code": "sign_in_required",
  "message": "Uploading a model needs a signed-in account, which this service does not offer yet.",
  "retryable": false
}
```

## 5. Limits and retries

- `429 rate_limited` means this caller has used its allowance. Another caller would be answered.
- `503 busy` means the service is at capacity for the kind of work asked for, whoever asks.
- `503 service_unavailable` means something the service depends on is down. Each service decides whether its limiter lets work through or refuses when it cannot reach its store; one that refuses uses this code.
- Each of the three carries a `Retry-After` header in whole seconds and the same value as `retry_after_seconds` in the body, and has `retryable` set to `true`.
- A refused request should spend none of the caller's allowance.
- A service documents its limits, with their values on that deployment, in its OpenAPI document.

```json
{
  "code": "rate_limited",
  "message": "This address has made 20 classification requests this minute; retry in 34 seconds.",
  "retryable": true,
  "retry_after_seconds": 34
}
```

## 6. Several inputs in one answer

A route that takes several inputs in one request, such as a list of identifiers or a batch of spectra, answers each one on its own.

- The response holds one entry per input, in input order, and every input gets exactly one entry. An entry carries `index`, its position in the request counted from 0.
- Each entry carries a `status` code. The service documents its status codes in its OpenAPI document.
- An entry the service could not answer carries an `error` object with the members of section 3 (`code`, `message`, `retryable`, and `param` where one applies). A problem with one input fails only that entry.
- When the request as a whole was accepted, the HTTP status is `200`, whatever the entries say. A request refused as a whole (too many inputs, over a limit) gets the error body of section 3 instead.

```json
{
  "results": [
    {"index": 0, "status": "classified", "classification": {"class": "Ia-norm", "probability": 0.91, "calibration": "uncalibrated"}},
    {"index": 1, "status": "refused", "error": {"code": "invalid_parameter", "message": "wavelength and flux have different lengths (812 and 810).", "retryable": false, "param": "spectra[1].flux"}}
  ]
}
```

## 7. Provenance

Every success response on a contract route carries a `provenance` object that says what produced the answer.

- `service_version` (required): the release of the service that answered, as it reports itself elsewhere (a footer or a status page).
- `contract_version` (required): the version of this contract the response follows (section 2). It is not the version of the service's own API. A service whose provenance already uses `contract_version` for its own API's version moves that value to a member of its own naming, in a release that it announces as a breaking change to its own API.
- A service adds members for the facts that matter to its answers, such as catalog releases or snapshot dates. A member a service adds is documented in its OpenAPI document.
- An answer computed by a model also carries, in its provenance:
  - `model`: an object with `name`, the model's identifier as the caller would name it, and `version`, the immutable release of the weights or package that answered.
  - `input`: an object with `source`, which is `submitted` when the caller sent the data in the request, `public_archive` when the service fetched public data by name, or `alert_stream` when the data reached the service in alerts it subscribes to.
    - A `public_archive` input also carries `archive` (such as `wiserep`) and `name`, the name the caller asked for.
    - An `alert_stream` input may carry `brokers`, a list of the brokers that delivered the alert, and `detection_id`, the identifier of the detection whose alert the model was run on, as a decimal string when section 10 calls for one. Both are optional, because an answer that sums up many alerts has no single detection.
- A route whose parts can come from different models puts `model` and `input` on each part that comes from a model, as members of that part, and leaves both out of the top-level `provenance`. It does so in every response, also when only one model contributed, so that a reader always finds them in the same place. The service's OpenAPI document says which routes do this. A route that always answers from one model keeps both in `provenance`.
- Provenance never names a resource the caller may not see (section 3).

```json
{
  "provenance": {
    "service_version": "1.5.0",
    "contract_version": "1.1",
    "model": {"name": "dash", "version": "2025.08"},
    "input": {"source": "public_archive", "archive": "wiserep", "name": "SN 2025ija"}
  }
}
```

A model that was run on an alert:

```json
{
  "provenance": {
    "service_version": "0.9.0",
    "contract_version": "1.1",
    "model": {"name": "seldon-reference", "version": "2.1.0"},
    "input": {"source": "alert_stream", "brokers": ["fink", "lasair"], "detection_id": "170019696011640885"}
  }
}
```

A route whose parts can come from different models:

```json
{
  "provenance": {"service_version": "0.9.0", "contract_version": "1.1"},
  "forecasts": [
    {
      "model": {"name": "seldon-reference", "version": "2.1.0"},
      "input": {"source": "alert_stream", "brokers": ["fink"], "detection_id": "170019696011640885"},
      "probabilities": {"SNIa": 0.7, "SNIIn": 0.3},
      "calibration": "uncalibrated"
    },
    {
      "model": {"name": "seldon-modular", "version": "1.1.0"},
      "input": {"source": "alert_stream", "brokers": ["fink"], "detection_id": "170019696011640885"},
      "probabilities": {"SNIa": 0.6, "SNIIn": 0.4},
      "calibration": "uncalibrated"
    }
  ]
}
```

## 8. Calibration

- Every probability or class score in a contract response is accompanied by a `calibration` member, on the object that holds the probability, whose value is `calibrated` or `uncalibrated`. When probabilities are given as a map from class name to number, `calibration` is a member of the object that holds the map, beside it, and never a key inside it.
- `calibrated` means the model has a published calibration measurement for this kind of input. Without one, the value is `uncalibrated`. The member is never omitted.
- A response must not carry a trust label derived from an uncalibrated probability, such as a `reliable` flag or a confidence grade, because an agent may report the label in place of the calibration status.

```json
{"classification": {"class": "II", "probability": 0.62, "calibration": "uncalibrated"}}
```

```json
{"probabilities": {"Ia": 0.7, "II": 0.3}, "calibration": "uncalibrated"}
```

## 9. Caveats

A caveat means the answer is returned but should be read with care.

- A response, or an entry of section 6, carries a `caveats` list. Each caveat is an object with `code` (required, a fixed snake_case string), `message` (required, for people) and `detail` (optional, an object of structured facts).
- A service documents its caveat codes in its OpenAPI document. Caveat codes follow the versioning rules of section 2.
- An empty list means the service knows of nothing to qualify. A service must not return an answer that hides a reason it could not defend; it adds a caveat or refuses.

```json
{
  "caveats": [
    {"code": "outside_training_range", "message": "The redshift supplied is above the range the model was trained on.", "detail": {"redshift": 0.9, "max_trained": 0.5}}
  ]
}
```

## 10. Identifiers

- An identifier too large for a JavaScript number, such as a Rubin `diaObjectId`, is always accepted as a decimal string and always emitted as one.
- A service may also accept or emit the same identifier as a JSON integer, under a member it documents, for clients that already read it.

```json
{"diaObjectId_str": "313853700225581069"}
```

## 11. What a service does not answer

- Each service publishes, in a service description an agent can fetch without sign-in, a `does_not_answer` list of plain statements of questions it does not answer and where to go instead. An agent reads it before concluding that an absent answer means a negative one.

```json
{
  "does_not_answer": [
    "The service does not hold Rubin light curves or broker classifications; the brokers serve those."
  ]
}
```

## 12. Older shapes

- A response whose top level cannot take new members, such as a bare JSON array, is outside the contract until the service offers a conformant route for the same data. Until then the route keeps its shape, and the service's OpenAPI document says that it is outside the contract.

```json
["model-a", "model-b"]
```

## 13. Where each service conforms today

This table records the state on 2026-12-22, so that each service's own plan can pick up its gaps. "Yes" means the service already behaves as the section says on its agent-facing REST routes.

| Section | Crossmatch | SELDON | AstroDash |
|---|---|---|---|
| 3. Error body | Partly: the flat body with `code`, `message` and `retryable`, plus a legacy `error` string equal to `message`, which section 3 allows. An unknown path and an unexpected failure do not answer `404 not_found` and `500 internal_error` in this shape. | No: nests `code` and `message` under `error`, with no `retryable`, and adds `api_status`. | No: `{"detail": ...}` on some routes and `{"error": ...}` on others. |
| 4. Codes | Partly: its six codes are shared codes or its own documented ones, but it has no `not_found` or `internal_error`, and recent-crossmatches ignores unknown parameters other than filter names instead of refusing them. | Partly: `invalid_parameter`, `not_found`, `method_not_allowed`, `query_too_expensive`, `service_unavailable` and `internal_error` match, with no `retryable`, and `invalid_parameter` carries no `param`. `object_not_found`, `forecast_not_found` and `range_too_large` are used where a shared code fits. | No codes. |
| 5. Limits | Partly: REST `503 service_unavailable` with `Retry-After`, but no `retry_after_seconds` in the body. `rate_limited` and `busy` exist only in the MCP layer. | Partly: `503 service_unavailable` with `Retry-After`; no per-caller limit. | No limiter runs. |
| 6. Several inputs | Partly, for lookup: one result per input with `index` and `status`. A malformed input's `error` carries `message` and `param` but not `code` or `retryable`, and a TNS input answered `resolver_unavailable` carries no `error` at all, so it does not say that a retry may help. | Not applicable on REST today. The model package interface already answers one outcome per object with refusal codes. | Batch returns one entry per file, without codes. |
| 7. Provenance | Partly: a `provenance` object with `service_version`, but its `contract_version` (`1.2.0`) is the version of Crossmatch's own API contract, not this one. | No service-level provenance; each outcome names `package_name`, `package_version` and `head`, which map onto `model`. | None. |
| 8. Calibration | Not applicable: no probabilities. | Partly: a head declares `uncertainty_calibrated` in the model package interface; responses do not carry it. | No: carries `reliable` flags beside uncalibrated probabilities. |
| 9. Caveats | Partly: caveats are prose, in the service description and in the MCP layer, not codes. | Partly: outcome caveats carry `code` and `detail` but no `message`. | None. |
| 10. Identifiers | Yes: accepts an integer or a decimal string, emits both. | Yes: emits identifiers as decimal strings. | Not applicable. |
| 11. Does not answer | Partly: the list exists only in the MCP layer. | No. | No. |
| 12. Older shapes | Not applicable. | Not applicable. | The model list is a bare array. |

## 14. Sources

What the contract was written from, at the commits read on 2026-12-22:

- Crossmatch (`scimma/crossmatch-service` at `e412f68`): `crossmatch/api/errors.py` (flat error body, fixed codes, `retryable`), `crossmatch/api/contract.py` (code descriptions, `envelope`, `error_response`, decimal-string identifiers), `crossmatch/core/provenance.py` (the `provenance` object), `crossmatch/api/openapi.py` (one result per input with `index` and `status`), `crossmatch/chat_mcp/limits.py` (`rate_limited` and `busy`), `crossmatch/chat_mcp/projection.py` (`does_not_answer`).
- SELDON (`scimma/seldon-service` at `5da0d41`): `packages/seldon-model-contract/SPEC.md` (a written, versioned spec; refusal and caveat codes; readers keep unknown codes; one outcome per object), `app/seldon/api/guard.py` (fixed messages for internal errors, `503` with `Retry-After`, identifiers as decimal strings), `app/seldon/api/views.py` (`404 not_found` for an unknown path, `invalid_parameter`).
