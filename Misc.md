## Dump database data for backup

```shell
docker exec -it k_backend_db pg_dumpall -U k-backend > k_db.sql
```
