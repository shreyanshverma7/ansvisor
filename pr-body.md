## Summary

Adds a Helm chart in `deploy/helm/ansvisor`, a guide in `docs/self-host/kubernetes.mdx`, and a CI check that installs the chart on a kind cluster.

**The chart**

- A Deployment and a Service each for `web` and `server`, an optional Ingress with one address per app, a ConfigMap for each app's settings, and a CronJob for the daily tracking run.
- Keys never go in the values. The chart reads two Secrets that the user creates, `ansvisor-web` and `ansvisor-server`, so each app gets only its own keys. A missing Secret, or a missing key that an app can't run without, shows at install and by name.
- Image tags default to the chart's `appVersion`. `scripts/version-bump.js` now sets the chart's versions too, and `version:check` compares them.
- The pods run as non-root and fit a namespace that enforces the `restricted` Pod Security Standard.
- Works with Helm 3 and 4, on Kubernetes 1.25 and newer.

**Where it differs from the issue**

1. The server's probes ask `GET /`, not `/api/health`. That one answers 401 without a signed-in user, so the pod would never become ready. #3803 uses `GET /` for Compose too.
2. The guide starts with building your own images. The ones on ghcr.io can't be pulled without signing in, and the web image has its addresses and Supabase's public key built in. The chart's defaults still point to ghcr.io. I can add a workflow that publishes the images later, if you want one.
3. With the CronJob on, the chart sets `SELF_HOSTED_CRON=false`, or the server would start the daily run a second time. With `cronJob.enabled: false` the server keeps its own schedule.
4. The server is always one pod, and an upgrade stops the old one first: on start the server takes over every job in the database, also those another pod is still running.

**CI**

`.github/workflows/helm.yml` lints the chart with Helm 3 and 4, builds both images, installs the chart on kind, opens the sign-in page and runs the tracking job. It runs only when the chart, a Dockerfile or a `.dockerignore` changes. No other job builds the images today.

## Related issue

Closes #3484

## How to test

Follow **Try it on your computer** in the guide: kind or minikube, no domain or registry needed.

I ran it on kind with Kubernetes 1.34.3 and 1.37.0, in a namespace that enforces `restricted`, with a local Supabase and the demo data:

- With an Ingress (Traefik) and HTTPS, and without a domain through `kubectl port-forward`: signed in with the demo account, and Prompts shows its data.
- The CronJob by hand and on its schedule: one run each time. When the server is away, the job waits for it.
- An upgrade to a new image tag (the API was away for about 4 seconds, with the image already on the node), a rollback, and a changed key in a Secret.
- A missing Secret, a missing key and a missing `SUPABASE_URL`: each shows what is wrong.
- `helm lint --strict` with Helm 3.22.2 and 4.3.3, and the output against the schemas of Kubernetes 1.25 to 1.38.
- The new workflow's steps by hand; its first real run is this PR's.
- `npm run version:check`, the link check, and lint, format and tests in `web/` and `server/`, plus the type check in `web/`.

Not tried: minikube, a cloud cluster and cert-manager.

![The sign-in page, served by the chart on kind](https://raw.githubusercontent.com/shreyanshverma7/ansvisor/01ff540a9894536992803e3428ba29656b94dbfd/sign-in.png)

## Found on the way, not changed here

- `docker build web` with only the build args that the Dockerfile declares stops with "supabaseKey is required", because `web/src/lib/supabase/admin.ts` makes its client as soon as it is loaded. The guide puts a placeholder for `SUPABASE_SERVICE_ROLE_KEY` in `web/.env`.
- In Docker, `/auth/callback` and `/auth/confirm` redirect to the container's own address: `https://0.0.0.0:3000/…` with this chart, `http://<container id>:3000/…` with plain Docker. So Google, GitHub and SSO sign-in, password reset and invite links end on a page that doesn't open. Signing in with email and password works. I can send a fix as its own PR.

## Type of change

- [x] `feat` — New feature
- [ ] `fix` — Bug fix
- [ ] `chore` — Maintenance / dependencies
- [ ] `docs` — Documentation only
- [ ] `refactor` — Code change that neither fixes a bug nor adds a feature
- [ ] `test` — Adding or updating tests

## Checklist

- [x] Branch follows the naming convention (`feature/`, `fix/`, `chore/`, `docs/`) — see [CONTRIBUTING.md](https://github.com/ansvisor/ansvisor/blob/main/CONTRIBUTING.md)
- [x] Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
- [x] `yarn lint` passes (run from `web/`)
- [x] `yarn typecheck` passes (run from `web/`)
- [x] `yarn format:check` passes (run from `web/`)
- [x] Changes are focused — one concern per PR
- [x] Help article updated under `help/` (or no user-visible change): nothing changes in the app
