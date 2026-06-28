# Railway Deployment

OpenClaw runs from a prebuilt container image and keeps its persistent state on the Railway volume. The parent repo documents the process; the template source remains in the submodule.

## Quick path

1. Build and push a new image tag from the template checkout
2. Redeploy the Railway service
3. Verify the volume still mounts and the health endpoint responds

## Deployment flow

| Step | Action |
|---|---|
| Build | Use the template checkout to build the image with the desired release tag |
| Publish | Push the image to your registry |
| Deploy | Trigger a Railway redeploy for the service |
| Verify | Confirm the gateway starts and the persistent volume is still mounted |

```bash
cd openclaw-template/
docker build \
  --build-arg OPENCLAW_RELEASE_TAG=<RELEASE_TAG> \
  -t <OPENCLAW_IMAGE>:<TAG> \
  .

docker push <OPENCLAW_IMAGE>:<TAG>
railway redeploy
```

## SSH and volume access

- Use `railway ssh` when you need the mounted volume.
- Do not use `railway run` for editing or reading persistent state; it does not mount the volume.
- After a redeploy, re-scan the Railway SSH host key if the environment warns about a mismatch.

## Local image test

```bash
docker run -it --rm \
  -p 8080:8080 \
  -v $(pwd)/data:/data \
  -e OPENCLAW_STATE_DIR=/data/.openclaw \
  -e OPENCLAW_WORKSPACE_DIR=/data/workspace \
  -e PORT=8080 \
  <OPENCLAW_IMAGE>:<TAG>
```

- Health check: `http://localhost:8080/setup/healthz`
- Use `--env-file .env` only with non-secret local test values.
