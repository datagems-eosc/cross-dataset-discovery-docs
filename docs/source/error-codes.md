# Status & Error Codes

The HTTP status code is the primary signal of the outcome of a request. For every `4XX` and `5XX` response, the body explains the error in the format shared by all DataGEMS services. This includes errors such as unknown paths, failed authentication and unexpected failures.

## Error Response Body

```json
{
  "source": "cross-dataset-discovery",
  "code": "DATASET_NOT_INDEXED",
  "visibility": "user",
  "message": "The dataset is not in the search index.",
  "context": { "datasetId": "1b6d…" },
  "correlationId": "4f0c2a…",
  "error": "The dataset is not in the search index."
}
```

| Field | Present | Meaning |
| :--- | :--- | :--- |
| `source` | Always | The service that produced the error: `cross-dataset-discovery`. |
| `code` | Always | A stable error code, listed [below](#error-codes). Use this, not the message, to handle specific errors. |
| `visibility` | Always | `user`: the message is written for end users and can be shown as it is. `system`: the message is for integrators and operators; show end users a generic message instead. |
| `message` | Always | What went wrong. The wording may change. |
| `context` | Sometimes | Details that help to handle the error. Each code below lists its own. |
| `correlationId` | Always | Identifies the request in the logs. It is the `x-tracking-correlation` header of the request, or a new ID if the request has none, and is also returned in that header. Include it when you report a problem. |
| `causes` | When another service failed | The errors behind this one. See [Failed Dependencies](#failed-dependencies). |
| `error` | Always | Same as `message`. Deprecated: kept for clients of the earlier format. |

Error responses never contain exception text, hosts, file paths or credentials. Those details are in the logs, under the `correlationId` (see [Logging](./logging.md#error-responses)).

## Status Codes

| Status | Meaning |
| :--- | :--- |
| `200 OK` | The request was successful. For `POST /ingest/`, the dataset is already indexed and was skipped (`replace=false`). |
| `202 Accepted` | A job was scheduled: an ingestion job (`POST /ingest/`) or a benchmark job. |
| `400 Bad Request` | The request, the dataset profile or the analytical pattern is not valid. |
| `401 Unauthorized` | The access token is missing or not valid. |
| `403 Forbidden` | The caller may not perform this action. |
| `404 Not Found` | The dataset, the job or the endpoint does not exist. |
| `405 Method Not Allowed` | The endpoint exists, but not with this HTTP method. |
| `409 Conflict` | Another benchmark job is running. |
| `424 Failed Dependency` | Another DataGEMS service that the request needs failed: the Gateway or the identity provider. |
| `500 Internal Server Error` | An unexpected error occurred. |
| `503 Service Unavailable` | The search index, the embedding service, the job records or the benchmark data are unavailable, or the search component failed to start. |

Search requests never fail because of missing dataset permissions. Results the caller may not see are left out, so the response may contain fewer results, or none.

## Error Codes

### Any endpoint

| Code | Status | Visibility | Meaning | What the caller can do |
| :--- | :--- | :--- | :--- | :--- |
| `VALIDATION_ERROR` | 400 | user | The request body or parameters are not valid. `context.errors` lists each invalid field. See [Invalid Requests](#invalid-requests). | Correct the listed fields. |
| `UNAUTHENTICATED` | 401 | user | The access token is missing, expired or not valid. | Get a new token and send it as `Authorization: Bearer <token>`. |
| `ROLE_REQUIRED` | 403 | user | The caller has none of the roles that allow the action. `context.requiredRoles` lists them. | Ask an administrator for one of these roles. |
| `ROUTE_NOT_FOUND` | 404 | system | No endpoint has this path. This includes `/benchmarks/...` where benchmarking is not enabled. | Check the path. |
| `METHOD_NOT_ALLOWED` | 405 | system | The endpoint does not support this HTTP method. | Use a method listed in the [OpenAPI specification](./openapi.md). |
| `INTERNAL_ERROR` | 500 | system | An unexpected error occurred. | Retry later. If it persists, report it with the `correlationId`. |
| `HTTP_ERROR` | any | system | Any other error of the web framework. | See the HTTP status. |

### Datasets, profiles and ingestion jobs

| Code | Status | Visibility | Meaning | What the caller can do |
| :--- | :--- | :--- | :--- | :--- |
| `DATASET_FORBIDDEN` | 403 | user | The caller lacks the grant that the action needs on the dataset. `context.requiredGrant` names it. For `POST /dataset/status/`, the message lists the datasets the grant is missing on. | Ask for the grant on the dataset. |
| `DATASET_ID_REQUIRED` | 403 | system | Only privileged roles may list the ingestion jobs of all datasets. | Pass `dataset_id`. |
| `DATASET_NOT_INDEXED` | 404 | user | The dataset to update (`POST /update-metadata/`) or delete is not in the search index. `context.datasetId` names it. | Check the id. To index the dataset, use `POST /ingest/`. |
| `INGESTION_JOB_NOT_FOUND` | 404 | system | No ingestion job has the id in `context.jobId`. | Check the id returned by `POST /ingest/`. |
| `PROFILE_UNREADABLE` | 400 | system | The dataset profile does not exist or is not a JSON file. | Check `path_to_profile`, and that the dataset has been profiled. |
| `PROFILE_INVALID` | 400 | system | The dataset profile lacks a field that the request needs: its `@id`, or, for `POST /update-metadata/`, a non-empty `description`. The message names it. | Profile the dataset again. |
| `INVALID_ANALYTICAL_PATTERN` | 400 | system | The pattern sent to `POST /search-ap/` is malformed, has no `CDD_Operator` node, or that node's properties are not valid search arguments. In the last case, `context.errors` lists them, with field names such as `properties.k`. | Correct the pattern. |

### Failed dependencies

| Code | Status | Visibility | Meaning | What the caller can do |
| :--- | :--- | :--- | :--- | :--- |
| `GATEWAY_ERROR` | 424 | system | The caller's dataset permissions could not be retrieved from the Gateway. | See `causes`, and retry later. |
| `AUTH_PROVIDER_ERROR` | 424 | system | The access token could not be checked, because the identity provider failed. The token itself may be valid. | Retry later with the same token. |
| `INDEX_UNAVAILABLE` | 503 | system | The vector database failed. `GET /health` also returns it when the database cannot be reached. | Retry later. |
| `EMBEDDINGS_UNAVAILABLE` | 503 | system | The embedding service failed. `GET /health` also returns it when the service cannot be reached. | Retry later. Searches with `search_mode` `sparse` do not need it. |
| `JOB_STORE_UNAVAILABLE` | 503 | system | Ingestion job records could not be read or saved, by `POST /ingest/`, `GET /ingest/`, `GET /ingest/{job_id}` or `POST /dataset/status/`. If `POST /ingest/` returns it, no job has been started. | Retry later. |
| `SEARCH_NOT_INITIALIZED` | 503 | system | The search component failed when the service started. `GET /health` also returns it. | Report it: the service has to be restarted. |

### Benchmarks

| Code | Status | Visibility | Meaning | What the caller can do |
| :--- | :--- | :--- | :--- | :--- |
| `BENCHMARK_UNKNOWN_KEYS` | 400 | system | Some dataset or query set keys do not exist. `context` lists the `unknown` and the `known` ones. | Use known keys. |
| `BENCHMARK_JOB_NOT_FOUND` | 404 | system | No benchmark job has the id in `context.jobId`. | Check the id. |
| `BENCHMARK_JOB_RUNNING` | 409 | system | Another benchmark job, in `context.jobId`, is still running. Only one runs at a time. | Wait for it to finish. |
| `BENCHMARK_DATA_UNAVAILABLE` | 503 | system | The benchmark manifest cannot be read. | Report it: the benchmark data may not be installed. |
| `BENCHMARK_JOBS_UNAVAILABLE` | 503 | system | The benchmark job could not be recorded, so it has not started. | Retry later. |

## Invalid Requests

For `VALIDATION_ERROR`, `context.errors` has one entry per problem. `field` is the location of the field, starting with `body`, `query` or `path`. The submitted values are not repeated.

```json
{
  "source": "cross-dataset-discovery",
  "code": "VALIDATION_ERROR",
  "visibility": "user",
  "message": "The request is not valid.",
  "context": {
    "errors": [
      { "field": "body.k", "message": "Input should be greater than 0" }
    ]
  },
  "correlationId": "4f0c2a…",
  "error": "The request is not valid."
}
```

## Failed Dependencies

When a service that this one called has failed, `causes` lists the errors behind the failure. The closest service comes first, and **the last entry is the initial cause**.

```json
{
  "source": "cross-dataset-discovery",
  "code": "GATEWAY_ERROR",
  "visibility": "system",
  "message": "The caller's dataset permissions could not be retrieved.",
  "correlationId": "4f0c2a…",
  "causes": [
    {
      "statusCode": 500,
      "source": "dg-app-api",
      "code": 100,
      "visibility": "system",
      "message": "an unexpected system error occured",
      "correlationId": "4f0c2a…"
    }
  ],
  "error": "The caller's dataset permissions could not be retrieved."
}
```

If the failed service answered with an error in the common format, its `source`, `code`, `visibility`, `message`, `context` and `correlationId` are copied as they are, `statusCode` is set to the status of its response, and its own `causes` follow it. The `code` of another service may be a number. If the service did not answer, or its response is in another format, the entry has the code `UPSTREAM_ERROR` instead and the response is not copied:

```json
{
  "statusCode": 503,
  "source": "qdrant",
  "code": "UPSTREAM_ERROR",
  "visibility": "system",
  "message": "The qdrant service returned an error with status code 503."
}
```

`statusCode` is left out if the service did not answer. The sources are `dg-app-api` (the Gateway), `dg-aai` (the identity provider), `qdrant` (the vector database) and `tei` (the embedding service).

## Failed Ingestion Jobs

An ingestion that fails after `POST /ingest/` has answered does not produce an error response. Its job, returned by `GET /ingest/{job_id}`, has the status `failed` and a short reason in `error`. The full details are in the logs, under the `job_id` (see [Logging](./logging.md#ingestion-jobs)).
