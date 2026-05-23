# register-artifact-action

Register CI/CD artifacts with BridgedAI using **digest-first metadata** (no default blob upload).

Backend contract: `POST /v1/artifacts/register` (alias of `POST /v1/artifacts`). See [REGISTER_ARTIFACT_ACTION.md](https://github.com/bridgedai-devsecops/bridgedai-github-actions/blob/main/docs/integrations/REGISTER_ARTIFACT_ACTION.md) in the ecosystem repo and `RegisterArtifactDto` in the BridgedAI backend.

## Purpose

- Record immutable artifact identity (digest) and workflow context for supply-chain trust.
- Correlate with `register-runner-action`, `sbom-action`, `attest-action`, `upload-evidence-action`, `release-gate-action`, and `register-deployment-action`.
- Never upload large binaries unless you add a separate upload flow; this action is metadata-only.

## Recommended workflow placement

```yaml
- uses: actions/checkout@v4
- run: # build / publish image
- uses: bridgedai/register-runner-action@v1
- uses: bridgedai/sbom-action@v1
- uses: bridgedai/attest-action@v1
- uses: bridgedai/register-artifact-action@v1
  with:
    organization-id: ${{ vars.BRIDGED_ORG_ID }}
    access-token: ${{ steps.auth.outputs.access-token }}
    artifact-name: my-service
    artifact-type: container_image
    image-name: ghcr.io/acme/my-service
    image-digest: ${{ steps.build.outputs.digest }}
    build-id: ${{ steps.context.outputs.build-id }}
- uses: bridgedai/upload-evidence-action@v1
- uses: bridgedai/evaluate-policy-action@v1
- uses: bridgedai/release-gate-action@v1
```

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `organization-id` | yes | BridgedAI org id (`org_<uuid>`) |
| `access-token` / `api-key` | production | From `auth-action` |
| `artifact-name` | * | Display name (or use `image-name` / `artifact-path`) |
| `artifact-type` | no | `container_image`, `workflow_artifact`, `release_asset`, `sbom`, `package`, `binary`, … |
| `artifact-path` | no | Local file; SHA-256 computed (max 64 MiB) |
| `artifact-digest` / `image-digest` | no | Preferred immutable reference |
| `image-name` / `image-tag` | no | Tag-only registers as **mutable** (warning) |
| `mode` | no | `production` (default), `observe`, `mock` |
| `dry-run` | no | Validate + local signals, no POST |
| `fail-on-error` | no | `false` = warn; `true` = fail step |

See `action.yml` for the full list.

## Outputs

| Output | Description |
|--------|-------------|
| `artifact-id` | BridgedAI artifact id after API registration |
| `artifact-digest` | Normalized `sha256:…` digest |
| `immutable-reference` | Digest-based reference |
| `mutable-reference` | Tag-based reference when applicable |
| `registration-status` | `created`, `deduplicated`, `observe`, `dry-run`, `mock`, `failed` |
| `newly-registered` | `true` on first create; `false` when backend returns `ARTIFACT_DUPLICATE_IGNORED` |
| `verification-status` | `registered`, `partial`, `unverified`, `unknown` |
| `warnings` | Non-fatal issues (e.g. tag-only) |

## Examples

### Container image (digest)

```yaml
- uses: bridgedai/register-artifact-action@v1
  with:
    organization-id: org_11111111-1111-1111-1111-111111111111
    access-token: ${{ steps.auth.outputs.access-token }}
    artifact-type: container_image
    image-name: ghcr.io/acme/api
    image-digest: sha256:abcdef…
    build-id: bld_abc
```

### Generic file (local digest)

```yaml
- uses: bridgedai/register-artifact-action@v1
  with:
    organization-id: org_11111111-1111-1111-1111-111111111111
    access-token: ${{ steps.auth.outputs.access-token }}
    artifact-name: dist/app.zip
    artifact-type: binary
    artifact-path: dist/app.zip
```

### SBOM / provenance / attestation hints

Paths are stored in registration `metadata` only. Use `sbom-action`, `attest-action`, and `upload-evidence-action` to ingest evidence.

```yaml
- uses: bridgedai/register-artifact-action@v1
  with:
    artifact-type: sbom
    artifact-name: sbom.cdx.json
    artifact-path: sbom.cdx.json
    sbom-path: sbom.cdx.json
```

### Tag-only (warning only — not recommended for production gates)

```yaml
# Avoid for release gates — use image-digest instead
- uses: bridgedai/register-artifact-action@v1
  with:
    artifact-type: container_image
    image-name: ghcr.io/acme/api
    image-tag: latest
```

The backend may treat this as partially verified / higher risk. **Do not use tag-only as your primary staging or production example.**

### Idempotency

BridgedAI deduplicates artifacts by stable digest identity. Re-running registration with the same digest returns `registration-status: deduplicated` and `newly-registered: false` without failing the step (unless `fail-on-error: true` and the API returns a hard error).

Metadata idempotency key format:

`github:{repository}:{workflowRunId}:{runAttempt}:{artifactType}:{digest}:artifact.registered`

## Modes

| Mode | API | Workflow failure |
|------|-----|------------------|
| `mock` | No | Never |
| `observe` | No (local `.bridgedai/signals.jsonl`) | Only if `fail-on-error` and setup error |
| `dry-run` | No | Never |
| `production` | `POST /v1/artifacts/register` | When `fail-on-error: true` and API error |

## Security

- API keys and tokens are masked via `core.setSecret`.
- Logs use `safeLogMessage` redaction; secrets and auth headers are not printed.
- `artifact-path` must resolve inside `GITHUB_WORKSPACE`.
- File reads for digest are capped at 64 MiB.

## Development

```bash
npm install
npm run lint
npm run typecheck
npm test
npm run build
npm run e2e
```
