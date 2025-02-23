## Release Flow

- Switch to `main` branch
- Merge `develop` into `main`
- Commit `🔖 release: {version}`
- Switch back to `develop` branch
- Merge `main` into `develop`
- Publish [new Release](https://github.com/tomy0000000/k-backend/releases/new)
- GitHub Action automatically build and release new image
- Proceed to deploy

## Start Docker Compose Dev

```shell
docker compose -f docker-compose.dev.yml up -d
```

## Create migration script

Dev stack must already be started

```shell
docker compose -f docker-compose.dev.yml exec k-backend alembic revision --autogenerate -m "Test"
```

## Dump database data for backup

```shell
docker exec -it k_backend_db pg_dumpall -U k-backend > k_db.sql
```
