# 🐳 Docker

## Images

- `shlomi10/bitcoin-tracker:latest` – CLI + automation
- API (FastAPI) uses `Dockerfile.api`

## Docker Compose

```yaml
services:
  bitcoin-tracker:
    build:
      context: .
      dockerfile: Dockerfile

  api:
    build:
      context: .
      dockerfile: Dockerfile.api
    ports:
      - "8000:8000"

## Running Locally
docker compose up

## Manual Run
docker run --rm \
  -e SMTP_HOST=... \
  -v $PWD/output:/app/output \
  shlomi10/bitcoin-tracker:latest


