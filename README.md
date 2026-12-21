# Postman API onboarding exercise

I onboarded the payment refund API into Postman with a GitHub Actions workflow and ran it against my own Postman workspace. I wrote up the claims processing API as the second service in `docs/second-spec-analysis-claims.md`.

## What I ran

- Service: payment refund API (`specs/payment-refund-api-openapi.yaml`)
- Workflow: `.github/workflows/onboard-payments.yml`. One step that calls `postman-cs/postman-api-onboarding-action@v3`. I run it by hand from the Actions tab.
- Postman workspace ID: `745afd8c-fc6c-41bd-95fe-9030e5264681`
- Spec ID in Spec Hub: `a0f0b208-297d-4a4f-b053-1b4c12244c7a`
- Created: three collections (baseline, Smoke, Contract), one environment (`payment-refund-api - prod`), a mock server, and a monitor on the Smoke collection.
- The action committed back to the repo: the `postman/` folder, `.postman/resources.yaml`, and a generated `.github/workflows/ci.yml`.

The IDs come from `.postman/resources.yaml`. I did not edit any generated file.

## How I built it

I picked the payment refund API first because it is the simplest: Lambda behind API Gateway, and GitHub Actions for CI. I skipped the starter asset and called the upstream action directly. The starter adds inputs I did not need, and the upstream README is the one to trust. One step is also easier for a platform team to read and own.

The action does three things in order. It creates the workspace, uploads the spec and generates the collections. Then it exports everything into the repo and generates a CI workflow. Insights is optional and I left it off.

To run it yourself:
1. Make a Postman API key and save it as the secret `POSTMAN_API_KEY`.
2. Run `postman login`, get the access token from `~/.postman/postmanrc`, and save it as `POSTMAN_ACCESS_TOKEN`. This token expires.
3. Make a GitHub token with `repo` and `workflow` scopes and save it as `GH_PAT`.
4. In the Actions tab, run "Onboard payment refund API" on `main`. Do not use "Re-run jobs", because that replays the old commit's file.
5. Look at the result in Postman, not only the job colour.

## What stays the same and what changes per service

Same for every service: the workflow, the three collections, the environment, `.postman/resources.yaml`, and the generated CI that runs Smoke then Contract with the Postman CLI.

Changes per service: the project name and spec URL, the environment values (base URL, credentials), where CI runs (GitHub or GitLab), and who owns the service.

## What the generated tests prove

I read the generated files.

- Baseline: requests only, no assertions. A place to start.
- Smoke: three checks (status under 400, response time under a limit, body not empty). It tells you an endpoint answers. It does not tell you the service works.
- Contract: checks status, headers and body against the OpenAPI spec. It catches drift between the spec and the service. It cannot check business rules, like refunds older than 180 days being rejected. Someone who knows the service has to write those.

So the platform team can own Smoke and Contract for every service, and each service team owns its business checks. The action's own README says the built in runs only warn, so a green job does not mean the tests passed.

## What I found in the generated files

1. The environment `baseUrl` is empty, and there is only one environment, although the spec lists four servers. The generated CI cannot pass until real values are set.
2. The collection auth is a browser based OAuth flow. CI cannot do that, so it needs a machine credential.
3. The spec has a bad example. The create refund example sends `amount: null` but the schema says integer. The action logged a mismatch, skipped the repair, and the Smoke request carries the null.
4. The mock is public by default. A bank would want to decide that on purpose.
5. The generated CI failed on its first runs because of the empty base URL (the requests went to `http:///health`). The onboarding job was green and the tests behind it were not. That gap is the main thing I would warn the customer about.
6. After I set `baseUrl` from a repo variable (`BASE_URL`, pointing at the mock), the generated CI sent real requests: 17 of 18 checks passed. The one failure is `POST /refunds` returning 503. Most likely cause: the spec has an invalid `amount: null` example, and the mock answered with one of the spec's error examples. Contract tests did not run, because the Smoke step failed first and stopped the job.

## What went wrong while building

1. First attempt: the job failed with a 401 ("Personal API key detected, cannot mint a service-account access token"). I had not saved the access token secret, so the action tried to create one from my personal key. I fixed it with `postman login` and saved the token. A service account key is the better long term setup, since the token expires.
2. Second attempt: bootstrap worked, but the push failed because the default GitHub token cannot write workflow files. I fixed it with a token that has `repo` and `workflow` scopes. For a customer, a GitHub App owned by the platform team is the right answer.
3. My fix did not work at first because re-running jobs replays the old commit. A fresh run worked.
4. The generated CI took `baseUrl` from the Postman cloud environment, and the value I typed was not synced there. I changed one thing in the generated `ci.yml`: it now passes `baseUrl` from the repo variable `BASE_URL`. A later onboarding run may regenerate `ci.yml` and remove this change. For a real customer, the platform team would own that variable per environment.

## What I checked

- In Postman: the workspace has the three collections, the environment, and the spec. The mock and monitor were not listed in the sidebar, but the run log shows both exist.
- The mock: the log gives its URL. I opened `/health` and got the spec's example back. It proves the examples are wired up, not that the real service works.
- The monitor: found in the log only (`1f1faeaa-81ef-4b50-a872-95d246137046`). I could not find it in the Monitors view.
- Reruns: the second successful run logged "Discovered existing" for the mock and the monitor, so it reused them and did not create duplicates.
- Not checked: anything that needs the customer's AWS, GitLab, real endpoints or credentials.

## Trade offs

- Calling the orchestrator directly is simpler, but gives less control. If a service needs a step in between, split the two actions.
- A personal token is quick, but it ties the automation to a person.
- The action expects one repo per service. A shared workflow owned by the platform team keeps the copies in sync.

## How I used AI

I used Claude for debugging the errors!
