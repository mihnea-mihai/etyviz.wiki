Dump the whole schema

```sh
pg_dump etyviz --create --clean --format=c --no-owner --verbose --if-exists --no-unlogged-table-data > etyviz.dump
```