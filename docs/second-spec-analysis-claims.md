# Adaptation analysis: claims-processing-api

Second service: `specs/claims-processing-api-openapi.yaml` (insurance claims, mixed Lambda and ECS, deployed with GitLab CI).
Compared against the onboarded service: `payment-refund-api` (Lambda behind API Gateway, GitHub Actions).

Short answer: the onboarding inputs and the generated assets stay the same. What changes is where the automation runs, how it authenticates, and what the platform team must provide. No change to the pattern, three changes to the plumbing.

## What the two specs have in common

Both are OpenAPI 3.0.3, have a `/health` endpoint, list prod and lower environments under `servers`, use OAuth 2.0, and define error responses. So bootstrap treats them identically: one workspace, one Spec Hub entry, baseline, Smoke and Contract collections, one environment.

## What differs

| Area | payment-refund-api | claims-processing-api | Effect |
|---|---|---|---|
| Runtime | Lambda behind API Gateway | Mixed Lambda and ECS | Latency differs by endpoint (cold starts versus warm containers). The default `RESPONSE_TIME_THRESHOLD` of 2000 ms may be too tight or too loose per service. Tune the environment value, not the collections. |
| CI/CD | GitHub Actions | GitLab CI, no plan to move | The onboarding action and the generated `ci.yml` are GitHub only. This is the main change. |
| Auth | OAuth 2.0 and JWT bearer | `X-API-Key` header (internal) and OAuth 2.0 client credentials (external) | The API key variant is easier for CI. Needs a secret per environment. Client credentials is machine friendly, unlike the payments collection auth block, which uses authorization code. |
| Servers | prod, UAT, QA, dev | prod, staging, dev | Environment count differs. The generated environment is only `prod` with an empty base URL, so staging and dev environments have to be created and filled. |
| Workflow shape | Mostly independent requests | A lifecycle: file a claim, adjudicate, then settle, with `409` on duplicates and on already adjudicated claims | Generated Smoke and Contract hit each endpoint on its own. They need real claim IDs and cannot cover the sequence. Needs seeded test data or a hand written flow. |
| Spec quality | One invalid example (`amount: null`) | The description mentions a file upload rate limit of 20 requests per minute, but there is no upload endpoint in the paths | The spec text and the paths disagree. Treat as drift to confirm with the team that owns the service. |

## What stays the same

- `project-name` and `spec-url` are the only per service inputs to the orchestrator.
- The three collections, the environment, `.postman/resources.yaml`, and the generated assertions.
- The ID driven CI logic: read collection and environment IDs from `resources.yaml`, log in with the Postman CLI, run Smoke then Contract.
- The secrets contract: a Postman API key, a Postman access token, and a token that can write to the repo.

## What changes, step by step

1. Where onboarding runs. GitHub Actions cannot run in a GitLab pipeline. Two options:
   - Option A (recommended for the pilot): run the orchestrator from a central GitHub repo owned by the platform team, pointing `spec-url` at the claims spec. This needs a fetchable URL, so for a private GitLab repo the runner needs a read token, or the spec is mirrored.
   - Option B (the longer term fix): run the same steps from GitLab CI using the Postman CLI. The generated `ci.yml` does little beyond three Postman CLI commands (`postman login --with-api-key`, then `postman collection run <collection id> -e <environment id>` twice). A `.gitlab-ci.yml` job can do the same using the IDs in `.postman/resources.yaml`. The orchestrator action's README says workspace to repo linking supports GitLab (cloud and self hosted). I have not tested that here. Treat it as something to confirm in the first working session.
2. Environment values. Create `staging` and `dev` environments. Set `baseUrl` for each. Store the `X-API-Key` as a secret environment variable, not in the repo.
3. CI variables in GitLab. `POSTMAN_API_KEY` (masked, protected), the API key for the test environment, and a project access token if the pipeline commits generated files back.
4. Test data. A known claim ID in staging for `GET /claims/{claimId}`, and a decision on whether adjudicate and settlement are safe to call in a shared staging environment.

## What I need from the platform team

- A read only token or a mirror so the runner can fetch the spec from GitLab.
- A GitLab runner that can reach `api.getpostman.com` (outbound HTTPS), plus the Postman CLI available on the image or allowed to install.
- A GitLab project access token with repository write if the pipeline commits generated files.
- Network path from the runner to the claims staging endpoint, and a non production API key.
- Confirmation of which backend (Lambda or ECS) serves which routes, so response time thresholds can be set per environment.
- One named owner per service to answer spec drift questions.

## How little actually changes

About four things change per service: the two orchestrator inputs, the environment values, the auth secret, and the CI target. Everything the workflow generates, and everything the team reads afterwards, has the same shape for both services. The one structural exception is GitLab, and it is contained to one pipeline job.

## Third service, for contrast

`loan-origination-api` (ECS behind ALB) uses mutual TLS for service to service calls. The generated `ci.yml` already contains optional steps that read a client certificate, key and CA bundle from secrets (`POSTMAN_SSL_CLIENT_CERT_B64` and related). So mTLS is a secrets request to the platform team, not a workflow change.
