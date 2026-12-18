# Logging & Accounting

The service uses `structlog` to write structured, JSON-formatted logs to standard output, one JSON object per line, following the DataGEMS `json-cf-2` log format.

## Log Structure

Every log entry written by the service contains:

- `Timestamp`: ISO 8601 timestamp (UTC).
- `Message`: The log message (event), e.g. `http_request_finished`.
- `Level`: The log level (`Debug`, `Info`, `Warning`, `Error`, `Critical`).
- `DGCorrelationId`: The correlation ID of the HTTP request being processed (see below).
- `SourceContext`: The name of the logger that produced the entry, e.g. `darelabdb.api_datagems_cross_dataset_discovery.app.main`, or `accounting` for accounting entries.
- `Application`: Always `cross-dataset-discovery-api`.

Additional key-value pairs give context for specific events, for example `UserId`, `dataset_id`, `job_id`, or `error`. Entries about a failure that was caused by an exception also have `exception`: the exception's traceback, as text.

Example:

```json
{"query": "renewable energy", "k": 5, "mode": "hybrid", "UserId": "3f2c…", "Application": "cross-dataset-discovery-api", "SourceContext": "darelabdb.api_datagems_cross_dataset_discovery.app.main", "Timestamp": "2026-10-29T10:15:02.123456Z", "Message": "Search completed and filtered.", "Level": "Info", "DGCorrelationId": "b060c227-7002-4be8-8b3c-f7f5ecae85a0", "authorized_results_count": 5}
```

## Correlation ID

Every HTTP request is assigned a correlation ID:

- If the incoming request includes an `x-tracking-correlation` header, its value is used.
- Otherwise, a new UUID is generated.

The ID is added as `DGCorrelationId` to the log entries written while the request is processed, including its request log entry. It is returned to the caller in the `x-tracking-correlation` response header and, for errors, as `correlationId` in the response body (see [Status & Error Codes](./error-codes.md)). The service also sends it on to the DataGEMS Gateway, in the same header, when it looks up the caller's dataset grants. This makes it possible to trace a request through the service and across DataGEMS services.

## Request Logging

A middleware logs the end of every HTTP request, except the health checks (`GET /` and `GET /health`). The entry has the message `http_request_finished` and contains:

- `RequestMethod`: e.g. `GET`, `POST`.
- `RequestPath`: The full request URL, including the query string.
- `StatusCode`: The response status code.
- `ProcessTimeMS`: Processing time in milliseconds.
- `ResponseSize`: The response size in bytes.

The level is `error` for `5xx` responses, `warning` for `4xx`, and `info` otherwise. If the request fails with an unexpected exception, an `http_request_unhandled_exception` entry, with the exception, is logged instead, and the caller gets a `500` (`INTERNAL_ERROR`).

## Error Responses

Error responses never contain internal details such as exception text, hosts or file paths. These are only in the logs, under the request's `DGCorrelationId`.

When the service answers with one of its own errors, it logs a `Returning an error response.` entry with:

- `ErrorCode`: The error code, e.g. `GATEWAY_ERROR` (see [Status & Error Codes](./error-codes.md#error-codes)).
- `StatusCode`: The HTTP status of the response.
- `error`: The message sent to the caller.
- `exception`: The traceback of the exception behind the error, if there is one.

The level is `Error` when the service or a service it depends on failed (`5xx` and `424`), and `Warning` for other `4xx` errors, which are the caller's mistakes. An earlier entry, written where the failure happened, usually has more details, such as the response of the failed service.

Invalid requests (`VALIDATION_ERROR`), a missing `Authorization` header, unknown paths and wrong methods are not logged this way; they appear only in the request log entry. A failing `GET /health` is logged this way, although health checks have no request log entry.

Example:

```json
{"ErrorCode": "GATEWAY_ERROR", "StatusCode": 424, "error": "The caller's dataset permissions could not be retrieved.", "exception": "Traceback (most recent call last):\n  …\nhttpx.HTTPStatusError: Server error '500 Internal Server Error' for url '…'", "Application": "cross-dataset-discovery-api", "SourceContext": "darelabdb.api_datagems_cross_dataset_discovery.app.error_handlers", "Timestamp": "2026-12-18T10:15:02.123456Z", "Message": "Returning an error response.", "Level": "Error", "DGCorrelationId": "b060c227-7002-4be8-8b3c-f7f5ecae85a0"}
```

## Ingestion Jobs

Ingestion jobs run in the background, after `POST /ingest/` has answered. Their log entries carry the `job_id`, together with the `dataset_id` and the `profile_path`.

The `error` of a failed job, returned by `GET /ingest/{job_id}`, is only a short reason. To find out why a job failed, search the logs for its `job_id`: the `Dataset ingestion failed.` entry has the error and its `exception`.

## Accounting

Billable user actions are logged as accounting entries, with `SourceContext` set to `accounting`. Every accounting entry includes `UserId` (the token's `sub` claim), `Action`, `Resource` (always `CrossDatasetDiscovery`) and `Timestamp`.

| `Action` | Logged when | Additional fields |
| :--- | :--- | :--- |
| `Search` | A `POST /search/` or `POST /search-ap/` request passes the role check. | `Type` (`+`), `Value` (`1`), `Measure` (`Unit`) |
| `Corpus Search` | A `POST /corpus-analysis-search/` request passes the role check. | `Type` (`+`), `Value` (`1`), `Measure` (`Unit`) |
| `IngestDataset` | `POST /ingest/` schedules an ingestion job (not when it is skipped). | `DatasetId`, `Replace`, and `ClientId` when the token has a `clientid` claim |
| `UpdateDatasetMetadata` | `POST /update-metadata/` replaces a dataset's indexed metadata. | `DatasetId`, and `ClientId` when the token has a `clientid` claim |
| `DeleteDataset` | `DELETE /dataset/{dataset_id}` deletes a dataset. | `DatasetId`, `DeletedCount`, and `ClientId` when the token has a `clientid` claim |

`POST /dataset/status/`, the ingestion job endpoints and the benchmark endpoints (`/benchmarks/...`) write no accounting entries.

Example:

```json
{"UserId": "3f2c…", "Action": "Search", "Resource": "CrossDatasetDiscovery", "Type": "+", "Value": 1, "Measure": "Unit", "Timestamp": "2026-10-29T10:15:02.120001Z", "Application": "cross-dataset-discovery-api", "SourceContext": "accounting", "Message": "Search action performed", "Level": "Info", "DGCorrelationId": "b060c227-7002-4be8-8b3c-f7f5ecae85a0"}
```
