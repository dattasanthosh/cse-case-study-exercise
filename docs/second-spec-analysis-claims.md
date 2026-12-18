# Second service: claims processing API

Spec: `specs/claims-processing-api-openapi.yaml`. It is an insurance claims service on a mix of Lambda and ECS, deployed with GitLab CI. I compared it with the payment refund API I actually ran.

Short version: the onboarding itself barely changes. What changes is where the automation runs, how it logs in, and what the platform team has to give me.

## What is the same

- Both specs are OpenAPI 3.0.3 and both have a `/health` endpoint and a list of servers.
- The workflow inputs are the same two: project name and spec URL.
- I get the same output: a workspace, a spec in Spec Hub, three collections (baseline, Smoke, Contract), an environment, and `.postman/resources.yaml`.
- The generated CI only does three things: log in with the Postman CLI, run Smoke, run Contract, both by ID. That works anywhere the CLI runs.

## What is different

| | Payment refund | Claims |
|---|---|---|
| Where it runs | Lambda behind API Gateway | Lambda and ECS mixed |
| CI | GitHub Actions | GitLab CI |
| Login | OAuth 2.0 and JWT | API key in a header, or OAuth client credentials |
| Environments | prod, UAT, QA, dev | prod, staging, dev |
| Shape | Separate requests | A sequence: file a claim, adjudicate it, then settle it |

Things that follow from that:

- **Response times.** Lambda and containers answer at different speeds, so the 2000 ms Smoke limit may be wrong for some endpoints. I change the environment value, not the collections.
- **GitLab.** The onboarding action is a GitHub Action, so it cannot run inside a GitLab pipeline. For the pilot I would run onboarding from one central GitHub repo that I control, and point it at the claims spec. Longer term, a GitLab CI job can run the same two Postman CLI commands as the generated `ci.yml`, using the IDs in `.postman/resources.yaml`. The action's README says linking a workspace to a GitLab repo is supported. I have not tried it.
- **Login.** The API key is easier to use in CI than the browser OAuth flow on the payments collection. It still has to be stored as a secret in the environment, not in the repo.
- **The claim sequence.** The generated tests call each endpoint on its own. They need a real claim ID and cannot test the order of the steps. Someone has to give me seeded test data, or write a short flow by hand.
- **Spec problem.** The spec text mentions a file upload limit of 20 requests a minute, but there is no upload endpoint in the paths. I would ask the service owner which one is right.

## What I need from the platform team

- A way for the runner to read the spec from GitLab (a read token, or a mirror).
- A GitLab runner that can reach `api.getpostman.com`, with the Postman CLI available.
- A project access token with write access, if the pipeline will commit generated files back.
- Base URLs and a non production API key for staging and dev.
- Which routes run on Lambda and which on ECS, so I can set sensible time limits.
- One named owner for the service who can answer questions about the spec.

## What this tells me

Only four things change per service: the two inputs, the environment values, the login secret and where CI runs. GitLab is the only structural difference, and it only affects one pipeline job.

The loan origination API is a third example. It uses mutual TLS between services, and the generated `ci.yml` already has optional steps for a client certificate and key stored as secrets. So that one is a secrets request to the platform team, not a change to the workflow.
