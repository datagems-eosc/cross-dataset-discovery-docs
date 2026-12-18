# Security

## Authentication

Authentication is handled via the **OAuth 2.0** and **OpenID Connect (OIDC)** protocols. Every request to a protected endpoint must include a valid JSON Web Token (JWT) in the `Authorization` header as a Bearer token.

The service validates incoming JWTs against the public keys (JWKS) of the OIDC provider configured in `OIDC_ISSUER_URL`. It verifies:

- the signature (`RS256`),
- the issuer (`OIDC_ISSUER_URL`),
- the audience (`OIDC_AUDIENCE`, `cross-dataset-discovery-api` by default),
- the expiry.

If the token is missing, invalid or expired, the API responds with `401 Unauthorized` (`UNAUTHENTICATED`). If the OIDC provider fails, so that its keys cannot be fetched, the API responds with `424 Failed Dependency` (`AUTH_PROVIDER_ERROR`): the token itself may be valid. See [Status & Error Codes](./error-codes.md).

The OIDC configuration and public keys are fetched on the first authenticated request and then cached for the lifetime of the service process. If fetching them fails, the next request tries again.

### Unauthenticated Endpoints

The following endpoints do not require a token:

- `GET /` (liveness check)
- `GET /health` (readiness check)
- `GET /swagger`, `GET /redoc`, `GET /openapi.json` (API documentation)

## Authorization

Authorization has two layers:

1. A **role check** on the token, which applies to every protected endpoint.
2. A **dataset-level check** against the DataGEMS Gateway, which depends on the endpoint.

### Roles

The service reads roles from the token's `realm_access.roles` claim. To call any protected endpoint, the token must contain at least one of:

- `dg_user`
- a privileged role (below)

Otherwise the API responds with `403 Forbidden` (`ROLE_REQUIRED`). The `/benchmarks/...` endpoints accept only the privileged roles.

### Privileged Roles

These realm roles skip some or all of the dataset-level checks:

| Role | Used by | Dataset-level checks skipped |
| :--- | :--- | :--- |
| `dg_admin` | Administrators | All. |
| `dg_system` | System pipelines, e.g. maintenance tasks run by service accounts | All. |
| `dg_dataset-curator` | Dataset curators | Only those of processing: ingesting a dataset, updating its metadata, reading and listing ingestion jobs, and checking dataset status. Searches are filtered by the curator's own grants, and deleting a dataset needs the `dg_ds-delete` grant. |

All three can list the ingestion jobs of all datasets and call the `/benchmarks/...` endpoints.

## Dataset-Level Permissions

For each dataset-level check that the caller's roles do not skip, the service asks the DataGEMS Gateway which datasets the caller holds a grant on.

It calls the Gateway's `POST {GATEWAY_API_URL}/api/principal/context-grants/query` endpoint with the caller's own token and a body listing the grants to look for, such as `{"roles": ["dg_ds-search", "dg_ds-power-search"]}`. The dataset grants returned give the IDs of the datasets on which the caller holds any of them. The request also carries the `x-tracking-correlation` header, so that it can be traced in the Gateway's logs (see [Logging](./logging.md#correlation-id)).

The grant required depends on the endpoint:

| Endpoint | Grant required | Check skipped for | Without the grant |
| :--- | :--- | :--- | :--- |
| `POST /search/`, `POST /search-ap/`, `POST /corpus-analysis-search/` | `dg_ds-search` or `dg_ds-power-search` | `dg_admin`, `dg_system` | The dataset is not searched. See [Search Filtering](#search-filtering). |
| `POST /dataset/status/` | `dg_ds-browse` on every requested dataset | all privileged roles | `403` (`DATASET_FORBIDDEN`) for the whole request. |
| `POST /ingest/` | `dg_ds-edit` on the profile's dataset | all privileged roles | `403` (`DATASET_FORBIDDEN`). |
| `POST /update-metadata/` | `dg_ds-edit` on the profile's dataset | all privileged roles | `403` (`DATASET_FORBIDDEN`). |
| `GET /ingest/{job_id}` | `dg_ds-edit` on the job's dataset | all privileged roles | `403` (`DATASET_FORBIDDEN`). |
| `GET /ingest/` | `dg_ds-edit` on the `dataset_id` filter | all privileged roles | `403` (`DATASET_FORBIDDEN`). Without a privileged role, `dataset_id` is required (`403`, `DATASET_ID_REQUIRED`). |
| `DELETE /dataset/{dataset_id}` | `dg_ds-delete` on the dataset | `dg_admin`, `dg_system` | `403` (`DATASET_FORBIDDEN`). |
| `/benchmarks/...` (dev only) | None: a privileged role is required | – | `403` (`ROLE_REQUIRED`). |

### Search Filtering

Unless the caller has `dg_admin` or `dg_system`, every search is limited to the datasets the caller may search:

- If the request includes `dataset_ids`, the service intersects this list with the caller's authorized datasets and searches only the datasets in both lists. If none are left, it returns an empty result list.
- Otherwise, it searches all of the caller's authorized datasets. A caller with no search grants gets an empty result list.

The datasets are passed to Qdrant as a filter, so content from other datasets is never retrieved. For `POST /corpus-analysis-search/`, it never reaches the LLM either. The results are also checked against the authorized datasets before they are returned.

### Gateway Failures

If the Gateway call fails (an error response or a network error), the request fails with `424 Failed Dependency` (`GATEWAY_ERROR`) and returns no data. The response's `causes` describes the Gateway's failure, including the Gateway's own error if it answered with one (see [Failed Dependencies](./error-codes.md#failed-dependencies)). A Gateway outage is therefore not reported as missing permissions.

Callers whose roles skip the check are not affected, because the Gateway is not called for them.

## Configuration

The authentication and authorization settings are `OIDC_ISSUER_URL`, `OIDC_AUDIENCE` and `GATEWAY_API_URL`. See [Configuration](./configuration.md).

`DEV_MODE` does **not** disable authentication. It only lets the service start without `OIDC_ISSUER_URL` and `GATEWAY_API_URL`, for local runs.
