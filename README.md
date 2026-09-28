# Valystrum SBOM Action

Generates a **CycloneDX** SBOM with the official CycloneDX tooling and ingests it into your
Valystrum software inventory, where components are matched against CVE feeds and surfaced
under **SBOM & Licences**.

Same shape as [`valystrum/valystrum-pipeline`](https://github.com/valystrum/valystrum-pipeline):
one step, one repository secret, HMAC-signed.

SBOM ingest needs the Gold plan or higher. Below it, issuing a key and every upload are refused
with HTTP 403 `FeatureLocked`.

```yaml
- uses: valystrum/sbom-action@v1
  with:
    ingest-url: https://app.valystrum.io/api/v1/<org>/sbom/ingest
    ingest-secret: ${{ secrets.CS_WEBHOOK_SECRET }}
```

## Setup

**1. Get the CI secret** (once per repository — if you already run the pipeline action for
this repo, you have it and can skip to step 2). An organisation admin issues it from
**Settings → CI pipeline keys** in the dashboard, entering the repository as `owner/repo`, or
with the same call over the API from a signed-in admin session (an API key is read-only and
cannot issue CI keys):

```bash
curl -X POST https://app.valystrum.io/api/v1/<org>/pipeline/config \
  -b "<your signed-in session cookie>" \
  -H "content-type: application/json" -d '{"repo": "acme/web-api"}'
```

Issue it for the repository name exactly as the action sends it as `source`: by default
`$GITHUB_REPOSITORY` (`owner/repo`). The ingest picks the key by that label. Each new
repository key takes one of the plan's repository slots (Gold: 100); rotating an existing key
does not.

The response contains `webhookSecret` (`cs_wh_…`), scoped to that one repository. It is shown
**once**. Re-running the call for the same `repo` does not rotate it unless you pass
`{"repo": "acme/web-api", "regenerateSecret": true}` — which would 401 that repo's pipeline until
it's updated with the new secret. Other repos' keys are unaffected either way.

Each repo's key can be revoked independently (`DELETE /api/v1/<org>/pipeline/config/<keyId>`)
without touching any other repo, and `GET /api/v1/<org>/pipeline/config` lists every active key
for the org. **Settings → CI pipeline keys** lists, issues and revokes them too.

Omitting `repo` manages the legacy org-wide key instead (one secret shared by every repo that
doesn't have its own) — kept only for pipelines configured before per-repo keys existed. New
setups should always pass `repo`.

**2. Add it as a repository secret** — `Settings → Secrets and variables → Actions` —
named `CS_WEBHOOK_SECRET`.

**3. Copy [`examples/sbom.yml`](examples/sbom.yml)** to `.github/workflows/sbom.yml` and replace
`acme` in the `ingest-url` with your org slug.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ingest-url` | yes | — | `https://app.valystrum.io/api/v1/<org>/sbom/ingest` |
| `ingest-secret` | yes | — | CI secret (`cs_wh_…`) from step 1 |
| `path` | no | `.` | Directory to scan for manifests |
| `ecosystem` | no | `auto` | `auto`, or a space-separated subset of `npm python go maven` |
| `source` | no | `owner/repo` (`GITHUB_REPOSITORY`) | Label the components are grouped under in the inventory. It also selects the CI key: it must equal the `repo` the key was issued for, or the legacy org-wide key is tried instead |
| `asset` | no | — | Valystrum Asset name/hostname these components belong to (see [Linking to an asset](#linking-to-an-asset)) |

## Outputs

| Output | Description |
|---|---|
| `sbom-path` | Path to the CycloneDX JSON document that was uploaded |
| `components` | Number of components Valystrum ingested |

## Ecosystems

Detection is by manifest, and every generator whose manifest is present runs. For Python, the
first of `poetry.lock`, `Pipfile.lock` and `requirements.txt` found picks the one mode that runs.

| Manifest | Generator |
|---|---|
| `package-lock.json` | `@cyclonedx/cyclonedx-npm` |
| `requirements.txt` / `poetry.lock` / `Pipfile.lock` | `cyclonedx-bom` (`cyclonedx-py`) |
| `go.mod` | `cyclonedx-gomod` |
| `pom.xml` | `cyclonedx-maven-plugin` |

**Known issue: the Python branch fails.** The action calls `cyclonedx-py` with `--outfile`,
which current `cyclonedx-bom` releases reject (checked on 7.4.0, whose flag is
`--output-file`), and in `requirements` mode it passes `.` where the requirements file path
belongs. Any repository with a Python manifest under `path` fails at the generate step, even
when it also has an npm, Go or Maven manifest. Until `action.yml` is fixed, set `ecosystem` to
the others (for example `npm go maven`) to skip Python.

Not yet covered: Yarn and pnpm (npm detection needs `package-lock.json`), Gradle, .NET, Cargo,
Composer, RubyGems. Each is one more branch in the `generate` step of
[`action.yml`](action.yml) — the shape is the same for all of them.

**For npm, install dependencies first.** `cyclonedx-npm` reads the installed `node_modules`
tree, not the lockfile alone, so `npm ci` has to run before this action. The Python generator
reads its lockfile or requirements file directly, and the Go and Maven generators resolve
modules themselves. An SBOM with 0 components fails the action loudly rather than reporting an empty
success.

When more than one ecosystem is detected, the per-tool documents are merged into a single
component list, deduplicated by `purl`.

## Linking to an asset

License and vulnerability findings are far more useful when they name the thing that
ships the dependency. Pass `asset` with the name (or hostname) of the Valystrum Asset:

```yaml
- uses: valystrum/sbom-action@v1
  with:
    ingest-url: https://app.valystrum.io/api/v1/acme/sbom/ingest
    ingest-secret: ${{ secrets.CS_WEBHOOK_SECRET }}
    asset: Checkout API
```

Without it, Valystrum tries a case-insensitive exact match of the `source` label against
your asset names and hostnames. Anything that matches nothing stays unlinked — the
components are still inventoried and still scored, they just are not attached to a guessed
asset.

When an asset resolves, its components are linked to that asset and to the service
the asset belongs to, and both links appear as edges on the security graph.

## What gets sent

```json
{ "source": "acme/web-api", "assetRef": "Checkout API", "sbom": { "bomFormat": "CycloneDX", "components": [ … ] } }
```

POSTed to `ingest-url` with `X-CS-Signature: t=<unix seconds>,v1=<hex>`: HMAC-SHA256 over
`"<t>.<raw request body>"` under your CI secret (ADR-0155), the form the pipeline action signs
too. The platform accepts a stamp within five minutes of its clock, and once, so every attempt,
retries included, is signed afresh. The earlier `sha256=<hex>` form (the body alone, no stamp)
has been refused with HTTP 401 since 2026-09-27. The secret authorizes SBOM ingest and the
pipeline action's scan upload for its repository (for every repository, in the case of the
legacy org-wide key), and nothing else: it cannot read tenant data.

Valystrum keeps `name`, `version`, `purl`-derived ecosystem and license per component. Ingest
upserts on `(org, name, version, source)`, so re-running a workflow is idempotent and retries
are safe.

Each declared license is resolved to an SPDX id and classified (public domain, permissive,
weak/strong/network copyleft, proprietary, or unknown). Licenses your organization's policy
flags raise a Finding — one per repository per license, not one per package — which flows
into the risk register and remediation like any other finding. The default policy scores an unrecognised license high
rather than waving it through, so it surfaces for a decision.

## Pinning

The generator versions float (`npx --yes`, `@latest`, latest Maven plugin release). For a
reproducible build, pin them in your fork of `action.yml`, and pin this action itself by commit
SHA rather than `@v1`.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `No supported manifest found` | No recognised manifest under `path` — check `path`, or that `actions/checkout` ran |
| `SBOM has 0 components` | Dependencies were not installed before the action |
| `npm-ls exited with errors` | `node_modules` has extraneous/invalid packages. The action passes `--ignore-npm-errors`; if you see this, you are on an older tag — re-pin to `@v1` |
| HTTP 401 `Pipeline not configured` | No key for the `source` label and no org-wide key: step 1 was never run for this repo, or `source` names something other than the repo the key was issued for |
| HTTP 401 `Invalid signature` | Wrong or rotated secret in `CS_WEBHOOK_SECRET`; `source` does not match the key's repo, so the org-wide key was checked instead; or a commit pinned from before the stamped signature, which sends the refused `sha256=` form (re-pin to `@v1`) |
| HTTP 401 `Signature timestamp outside the five-minute window` | The runner's clock is off by more than five minutes; the signature is stamped with `date +%s` |
| HTTP 401 `Signature already used` | The same signed request was sent twice; each attempt, retries included, signs afresh, so this only happens on a manual replay |
| HTTP 403 `FeatureLocked` | The organisation is below the Gold plan |
| HTTP 403 `Organization is suspended` | The organisation is suspended; machine ingest stops with the dashboard |
| HTTP 413 | SBOM over 8 MB — narrow `path`, or split the workflow per module |
| HTTP 429 | More than 30 uploads for the organisation in one minute; the action's retries back off, then the step fails |
