# Valystrum SBOM Action

Generates a **CycloneDX** SBOM with the official CycloneDX tooling and ingests it into your
Valystrum software inventory, where components are matched against CVE feeds and surfaced
under **Vulnerability → Software Components**.

Same shape as [`valystrum/pipeline-action`](https://github.com/valystrum/pipeline-action):
one step, one repository secret, HMAC-signed.

```yaml
- uses: valystrum/sbom-action@v1
  with:
    ingest-url: https://app.valystrum.io/api/v1/<org>/sbom/ingest
    ingest-secret: ${{ secrets.CS_WEBHOOK_SECRET }}
```

## Setup

**1. Get the CI secret** (once per organization — if you already run the IaC pipeline action,
you have it and can skip to step 2):

```bash
curl -X POST https://app.valystrum.io/api/v1/<org>/pipeline/config \
  -H "content-type: application/json" -d '{}'
```

The response contains `webhookSecret` (`cs_wh_…`). It is shown **once**. Re-running the call
does not rotate it unless you pass `{"regenerateSecret": true}` — which would 401 every
pipeline still signing with the old key.

**2. Add it as a repository secret** — `Settings → Secrets and variables → Actions` —
named `CS_WEBHOOK_SECRET`.

**3. Copy [`examples/sbom.yml`](examples/sbom.yml)** to `.github/workflows/sbom.yml` and replace
`acme` in the `ingest-url` with your org slug.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ingest-url` | yes | — | `https://app.valystrum.io/api/v1/<org>/sbom/ingest` |
| `ingest-secret` | yes | — | Org CI secret (`cs_wh_…`) |
| `path` | no | `.` | Directory to scan for manifests |
| `ecosystem` | no | `auto` | `auto`, or a space-separated subset of `npm python go maven` |
| `source` | no | repo name | Label the components are grouped under in the inventory |
| `asset` | no | — | Valystrum Asset name/hostname these components belong to (see [Linking to an asset](#linking-to-an-asset)) |

## Outputs

| Output | Description |
|---|---|
| `sbom-path` | Path to the CycloneDX JSON document that was uploaded |
| `components` | Number of components Valystrum ingested |

## Ecosystems

Detection is by manifest, and every generator whose manifest is present runs.

| Manifest | Generator |
|---|---|
| `package-lock.json` | `@cyclonedx/cyclonedx-npm` |
| `requirements.txt` / `poetry.lock` / `Pipfile.lock` | `cyclonedx-bom` (`cyclonedx-py`) |
| `go.mod` | `cyclonedx-gomod` |
| `pom.xml` | `cyclonedx-maven-plugin` |

Not yet covered: Gradle, .NET, Cargo, Composer, RubyGems. Each is one more branch in the
`generate` step of [`action.yml`](action.yml) — the shape is the same for all of them.

**Dependencies must be installed first.** The CycloneDX generators resolve the real installed
tree, not the lockfile alone, so `npm ci` (or `pip install -r`, `go mod download`, …) has to run
before this action. Without it the SBOM comes out with 0 components and the action fails loudly
rather than reporting an empty success.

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

Without it, Valystrum tries an exact match of the `source` label against your asset
names. Anything that matches nothing stays unlinked — the components are still
inventoried and still scored, they just are not attached to a guessed asset.

When an asset resolves, its components are linked to that asset and to the service
the asset belongs to, and both links appear as edges on the security graph.

## What gets sent

```json
{ "source": "acme/web-api", "assetRef": "Checkout API", "sbom": { "bomFormat": "CycloneDX", "components": [ … ] } }
```

POSTed to `ingest-url` with `X-CS-Signature: sha256=<hex>` — HMAC-SHA256 of the raw request
body under your CI secret, the same scheme the IaC pipeline action uses. The secret authorizes
SBOM ingest and nothing else: it cannot read tenant data.

Valystrum keeps `name`, `version`, `purl`-derived ecosystem and license per component. Ingest
upserts on `(org, name, version, source)`, so re-running a workflow is idempotent and retries
are safe.

Each declared license is resolved to an SPDX id and classified (permissive, weak/strong/network
copyleft, proprietary, or unknown). Licenses your organization's policy flags raise a Finding —
one per repository per license, not one per package — which flows into the risk register and
remediation like any other finding. An unrecognised license is treated as high risk rather than
waved through, so it surfaces for a decision.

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
| HTTP 401 `Pipeline not configured` | Step 1 was never run for this org |
| HTTP 401 `Invalid signature` | Wrong or rotated secret in `CS_WEBHOOK_SECRET` |
| HTTP 413 | SBOM over 8 MB — narrow `path`, or split the workflow per module |
